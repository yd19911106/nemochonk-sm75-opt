# RTX 2080 Ti / 20 系（Turing, sm_75）NemoChonk 速度优化说明

> 本文中文在前，English version follows below.

## 一、这份补丁做什么

针对 Strata 原生 `nemochonk` 引擎运行 **GSQ-RCO-IQ3_S** 系列 GGUF 模型（实测模型：`NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`）时，在 **NVIDIA RTX 2080 Ti 及 GeForce 20 系（Turing, sm_75）** 上的速度优化。

- 基线：`3cc82e5a4`（terminal v0.2.44 / engine 0.1.96）。
- 改动范围：仅 `engine/src/nemochonk/` 下 **11 个文件，+1135 / -42 行**；不引入第三方 Tensor 库，不改模型权重格式，不改变输出数值语义。
- 分支：`nemochonk-sm75-prefill-opt`；对应补丁：`x99_ncx_opt_build37.patch`。

## 二、优化思路

### 2.1 瓶颈判断

Turing（sm_75）没有 BF16 / FP8 / INT4 Tensor Core，但具备**原生 INT8 Tensor Core（IMMA，`mma.sync.aligned.m16n8k32.row.col.s32.s8.s8.s32`）与 `dp4a`**。原版 prefill 走的是「先把 IQ 量化权重反量化成 FP16 中间矩阵，再做 FP16 GEMM」的老路径：权重在显存和计算单元之间来回搬运，既吃带宽又吃指令发射，对 2080 Ti 这类带宽/算力都紧张的卡尤其不利。

核心思路因此是：**把「IQ 在线解码」和「INT8 矩阵乘」融合进同一个 kernel**——权重只在寄存器/共享内存里现场解码一次，直接喂给 sm_75 的 IMMA；同时在 prefill 的注意力路径与 decode 的跨卡派发路径上分别削减重复计算和 CPU 同步点。

### 2.2 五项主要改动

| # | 改动 | 文件 | 思路 |
|---|---|---|---|
| 1 | **TC75 IMMA 专家 prefill kernel** | `ncx/ncx_iq_experts.cuh`（+425 行） | 用 sm_75 原生 INT8 Tensor Core 做专家 GEMM，融合 IQ1_S / IQ2 / IQ3_S / IQ4_XS 等量化码本在线解码，替代「反量化 + FP16 GEMM」；覆盖 w1/w2 两级 |
| 2 | **DSA MQA split-KV prefill** | `ncx/ncx_dsa_prefill.cuh`（+145 行） | 把 DSA 的 MQA 注意力按 KV 维度切分并行（默认 2 份，16-slot 共享暂存），提高长上下文 prefill 的 SM 利用率；`NCX_MQA_SPLIT` 可调 |
| 3 | **GDP 递推代数展开** | `nc_kernels.cu`（+127 行） | 将 GDP 状态递推中的小核与循环做代数等价展开，减少每 token 的 kernel 数与同步开销 |
| 4 | **decode GEMV 快路径** | `ncx/ncx_iq_trunk.cuh` | 主干投影在 decode 的低 token 数场景走专用 GEMV 路径，避免矩阵乘 kernel 的空转开销 |
| 5 | **peer_pool 设备端 early 专家直发** | `ncx/ncx_main.cu`、`ncx/ncx_peer.cu/.hpp` | 双卡 peer 模式下复用常驻专家表（`pp.early` / `d_tab_all`），让 GPU 侧提前启动常驻专家计算，主机只负责 mixer/共享专家与后续缺失专家，减少 `sync_wait` 等待；输出按同一 top-k 权重合并，数值完全一致 |

另外 `ncx/ncx_iq_codec.cuh`、`ncx/ncx_kernels.cu/.hpp` 为 IQ 解码与主机端专家码表支撑改动；`ncx/ncx_serve.inc` 增加由 `NCX_DHOST` 控制的剖析输出（默认关闭，不影响运行）。

### 2.3 为什么输出数值不变

所有改动只是用 sm_75 原生指令重新组织**同一份量化权重与激活**的乘加与累加顺序，保持 FP32 累加和路由/top-k 语义；peer early 直发仅改变任务发射时机，不改变合并公式。4096×4096 SGEMM 全矩阵校验最大相对误差 `3.78e-6`、0 NaN，实测 0 条 Xid 报错。

## 三、补丁用法

### 方式 A：直接使用本分支（推荐）

```bash
git clone --branch nemochonk-sm75-prefill-opt https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
ls -lh build/ncx
```

产物为 `build/ncx`。如果通过 Strata 的组件式引擎目录加载（本机为 `~/.local/share/strata/components/shapes/nemochonk/engine/0.1.96-linux-x86_64-cuda-cuda13/`），将其复制为 `strata-nemochonk`，并同步更新同目录 `engine-component.json` 中该文件条目的 `sha256` 与 `bytes`，然后重启服务：

```bash
systemctl restart strata-nemochonk-iq3s
```

### 方式 B：只打补丁，不切分支

```bash
# 在基线提交上（必须是 3cc82e5a4 或与该版本 nemochonk 目录一致）
git checkout 3cc82e5a4
git am /path/to/x99_ncx_opt_build37.patch      # 保留完整提交说明
# 若只想应用改动、不生成提交：
git apply --check /path/to/x99_ncx_opt_build37.patch
git apply /path/to/x99_ncx_opt_build37.patch
```

> 补丁文件带 `From <sha> Mon Sep 17 ...` 邮件头与提交信息，因此 `git am` 可直接用；若你从 GitHub 网页下载的是纯 diff，请用 `git apply`。

### 方式 C：从本分支重新导出补丁

```bash
git format-patch -1 HEAD --stdout > x99_ncx_opt_build37.patch
```

### 硬件与环境建议（非必需前提）

- **原厂状态即可运行**：68 SM、原厂 Tensor 速率下本补丁仍有约 2958 tok/s prefill。
- 建议功耗墙 **200–300 W**：200 W 档可拿到 300 W 约 90% 的吞吐而双卡总功耗上限降低 1/3；追求峰值性能用 300 W。
- 如额外在 UEFI 做 Tensor 速率解锁与 72 SM 开核，可在补丁基础上再叠加约 +7.7% / +2.6%，但**这两项硬件解锁不是补丁的前提**。

## 四、可调环境变量

以下均为可选，留空即为推荐默认值，无需为使用本补丁额外配置。

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `NCX_MQA_SPLIT` | `2` | DSA MQA prefill 的 split-KV 份数；`0` 退回旧版可移植 kernel，`2` / `4` 为并行切分。68/72 SM 实测 `2` 最优 |
| `NCX_IQ_TC75` | `1` | 启用 sm_75 INT8 IMMA 专家 prefill kernel；置 `0` 关闭以做对照 |
| `NCX_IQ_TC75_DEC` | `0` | 实验项：在 decode 端尝试 TC75 路径 |
| `NCX_IQ_FULL` | `1` | 启用完整在线 IQ 解码路径；置 `0` 退回轻量路径 |
| `NCX_IQ_FUSE` | `0` | 实验项：额外融合开关 |
| `NCX_GDP_EXP` | `1` | 启用 GDP 递推代数展开；置 `0` 关闭 |
| `NCX_PEER_EARLY` | `1` | 启用 peer_pool 设备端 early 专家直发；置 `0` 关闭 |
| `NCX_PEER_EARLY_SPLIT` | `1` | 短序列（T≤8）也拆分常驻专家提前发射 |
| `NCX_PEER_YBF16` | `1` | peer 回传使用 bf16 |
| `NCX_PEER_DIRECT` | 跟随模式 | 在 pool 模式下强制走直发 mailbox 路径 |
| `NCX_DHOST` | 未设置 | 设置后输出每层主机侧耗时剖析（µs），用于性能诊断 |

## 五、实测数据

平台：2× RTX 2080 Ti 22G（改装 22G，sm_75，双卡 72 SM + Tensor 速率解锁，300 W），`NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`，ctx 262144，MTP 投机解码开启。

| 配置 | Prefill (tok/s) | Decode (tok/s) |
|---|---:|---:|
| 原版 0.1.96 + 140 W，未解锁 | 828.5 | 105.2 |
| 本补丁 + 68 SM + 原厂 Tensor，300 W | ~2958 | ~141 |
| 本补丁 + 72 SM + Tensor 解锁，300 W | ~3010–3075 | ~140–146 |

收益拆解：绝大部分 prefill 提升来自本补丁的源码内核优化；Tensor 速率解锁（底层 FP16 GEMM 40.2 → 65.0 TFLOPS，+62%）额外贡献端到端 prefill **+7.7%**；68 → 72 SM 开核额外贡献 **+2.6%**。已实测 `NCX_MQA_SPLIT=2/3/4`，在 72 SM 下默认 `2` 仍最优，无需因开核重新调参。

## 六、适用边界与许可

- 针对 **Turing sm_75 + GSQ-RCO-IQ3_S + 双卡 peer 路径** 调优；其他 GPU 架构或量化格式可编译但增益未验证。
- 补丁基于 `3cc82e5a4`（v0.2.44 / engine 0.1.96）。上游 `main` 若已大幅演进，请按补丁方式适配并重新测试，不要直接把本分支当作新版基线合并。
- 许可为 MIT，分发时请保留 `LICENSE` 及 `notices/`、`terminal/engine/licenses/` 中的版权与第三方许可声明。

---

# English: RTX 2080 Ti / 20-series (Turing, sm_75) NemoChonk speed optimization

## 1. What this patch does

Speed optimizations for Strata's native `nemochonk` engine running **GSQ-RCO-IQ3_S** GGUF models (validated with `NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`) on **NVIDIA RTX 2080 Ti and GeForce 20-series (Turing, sm_75)** GPUs.

- Base commit: `3cc82e5a4` (terminal v0.2.44 / engine 0.1.96).
- Scope: **11 files under `engine/src/nemochonk/`, +1135 / -42 lines**. No third-party tensor library, no model format change, numerically identical outputs.
- Branch: `nemochonk-sm75-prefill-opt`; patch: `x99_ncx_opt_build37.patch`.

## 2. Design and rationale

### 2.1 Bottleneck

Turing (sm_75) has no BF16/FP8/INT4 Tensor Cores, but it does have **native INT8 Tensor Cores (IMMA, `mma.sync.aligned.m16n8k32.row.col.s32.s8.s8.s32`) and `dp4a`**. The stock prefill path dequantizes packed IQ weights into an FP16 intermediate matrix and then runs an FP16 GEMM, shuttling weights between VRAM and compute repeatedly — expensive in both bandwidth and issue slots.

The central idea is to **fuse on-the-fly IQ decoding with INT8 matrix multiply in a single kernel**: each weight is decoded once in registers/shared memory and fed straight into sm_75 IMMA. Additional changes remove redundant work in the attention path and CPU synchronization points in the dual-GPU decode path.

### 2.2 Main changes

| # | Change | Files | Idea |
|---|---|---|---|
| 1 | **TC75 IMMA expert prefill kernel** | `ncx/ncx_iq_experts.cuh` (+425 lines) | Native sm_75 INT8 Tensor Core expert GEMM with on-the-fly IQ codec decoding (IQ1_S / IQ2 / IQ3_S / IQ4_XS), replacing dequantize + FP16 GEMM for both w1 and w2 |
| 2 | **DSA MQA split-KV prefill** | `ncx/ncx_dsa_prefill.cuh` (+145 lines) | Split-KV parallelism (default 2 splits, 16-slot shared staging) for higher SM utilization on long-context prefill; tunable via `NCX_MQA_SPLIT` |
| 3 | **GDP recurrence unrolling** | `nc_kernels.cu` (+127 lines) | Algebraically equivalent unrolling of the GDP recurrence to cut per-token kernel launches and syncs |
| 4 | **Decode GEMV fast path** | `ncx/ncx_iq_trunk.cuh` | Dedicated GEMV path for low-token decode trunk projection |
| 5 | **Device-side early expert dispatch for peer_pool** | `ncx/ncx_main.cu`, `ncx/ncx_peer.cu/.hpp` | Reuse the resident-expert table (`pp.early` / `d_tab_all`) so resident experts start on the GPU while the host queues mixer/shared experts and handles missing experts later; fewer `sync_wait` stalls, identical reduction |

Supporting edits live in `ncx/ncx_iq_codec.cuh`, `ncx/ncx_kernels.cu/.hpp`, and optional `NCX_DHOST`-gated profiling in `ncx/ncx_serve.inc`.

### 2.3 Numerical equivalence

Every kernel simply reorganizes the multiply-accumulate of the **same quantized weights and activations** using sm_75 native instructions, preserving FP32 accumulation and routing/top-k semantics. Early peer dispatch changes only launch timing, not the merge formula. A full 4096×4096 SGEMM check gives max relative error `3.78e-6`, 0 NaN, and 0 Xid errors in testing.

## 3. How to use the patch

### Option A: Use this branch directly (recommended)

```bash
git clone --branch nemochonk-sm75-prefill-opt https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

The binary is `build/ncx`. If Strata loads the engine via its component directory (on the test machine: `~/.local/share/strata/components/shapes/nemochonk/engine/0.1.96-linux-x86_64-cuda-cuda13/`), copy it as `strata-nemochonk`, update `sha256` and `bytes` for that entry in `engine-component.json`, and restart the service.

### Option B: Apply only the patch

```bash
git checkout 3cc82e5a4
git am /path/to/x99_ncx_opt_build37.patch      # keeps the commit message
# or apply without committing:
git apply --check /path/to/x99_ncx_opt_build37.patch
git apply /path/to/x99_ncx_opt_build37.patch
```

### Option C: Regenerate the patch from this branch

```bash
git format-patch -1 HEAD --stdout > x99_ncx_opt_build37.patch
```

### Hardware notes (optional, not prerequisites)

- Runs on stock hardware (68 SM, stock Tensor clocks): ~2958 tok/s prefill with this patch.
- Recommended power limit: **200–300 W** per card (200 W keeps ~90% of 300 W throughput at one-third less combined headroom).
- Optional UEFI Tensor-rate unlock and 72 SM unlock add ~+7.7% / +2.6% on top; neither is required by the patch.

## 4. Tunable environment variables

All optional; leaving them unset uses the recommended defaults.

| Variable | Default | Purpose |
|---|---|---|
| `NCX_MQA_SPLIT` | `2` | DSA MQA split-KV count; `0` = legacy portable kernel, `2` / `4` = split factors. `2` measured best on 68/72 SM |
| `NCX_IQ_TC75` | `1` | Enable sm_75 INT8 IMMA expert prefill kernel; `0` disables for A/B testing |
| `NCX_IQ_TC75_DEC` | `0` | Experimental: TC75 path on the decode side |
| `NCX_IQ_FULL` | `1` | Full on-the-fly IQ decode path; `0` = lightweight path |
| `NCX_IQ_FUSE` | `0` | Experimental extra fusion toggle |
| `NCX_GDP_EXP` | `1` | GDP recurrence algebraic unrolling; `0` disables |
| `NCX_PEER_EARLY` | `1` | Device-side early expert dispatch in peer_pool; `0` disables |
| `NCX_PEER_EARLY_SPLIT` | `1` | Also split resident experts for short sequences (T<=8) |
| `NCX_PEER_YBF16` | `1` | bf16 peer writeback |
| `NCX_PEER_DIRECT` | mode default | Force direct mailbox path in pool mode |
| `NCX_DHOST` | unset | Print per-layer host-side timing breakdown (us) for profiling |

## 5. Measured results

Platform: 2× RTX 2080 Ti 22G (sm_75, 72 SM + Tensor-rate unlock, 300 W), `NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`, ctx 262144, MTP speculative decoding enabled.

| Configuration | Prefill (tok/s) | Decode (tok/s) |
|---|---:|---:|
| Stock 0.1.96 + 140 W, no unlock | 828.5 | 105.2 |
| This patch + 68 SM + stock Tensor, 300 W | ~2958 | ~141 |
| This patch + 72 SM + Tensor unlock, 300 W | ~3010–3075 | ~140–146 |

Most of the prefill gain comes from the source kernels themselves. Tensor-rate unlock (cuBLAS FP16 GEMM 40.2 -> 65.0 TFLOPS, +62%) adds **+7.7%** end-to-end prefill; 68 -> 72 SM adds **+2.6%**. `NCX_MQA_SPLIT` 2/3/4 was re-tested on 72 SM and the default `2` remains best — no retuning is needed after unlocking.

## 6. Scope and license

- Tuned for **Turing sm_75 + GSQ-RCO-IQ3_S + dual-GPU peer path**; other architectures or quant formats compile but are unverified.
- Based on `3cc82e5a4` (v0.2.44 / engine 0.1.96). If upstream `main` has moved on, adapt the patch and re-test rather than treating this branch as a current baseline.
- MIT licensed; keep `LICENSE` and the copyright/third-party notices in `notices/` and `terminal/engine/licenses/` when redistributing.
