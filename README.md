# NemoChonk sm_75 加速补丁 — 为 RTX 2080 Ti / 20 系（Turing）而生

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.101%20%2F%20v0.2.49-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

**简体中文** · [English](README_EN.md) · [优化思路与补丁用法（中英双语）](docs/NEMOCHONK_SM75_OPT.md) · [代码分支](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-followups)

> 面向 **NVIDIA RTX 2080 Ti 与 GeForce 20 系（Turing, sm_75）** 的 Strata `nemochonk` 引擎速度优化。核心优化（TC75 IMMA / dense MQA / split-KV / GDP rec2 / peer early / TP=2 TC75）已在上游 **v0.2.49（engine 0.1.101）** 按作者身份合入主线，**v0.2.49 用户无需再打主补丁**；本仓库同时保留 v0.2.48 完整补丁 `sm75-v248.patch`，并提供 **v0.2.49 follow-up 补丁** `sm75-v249-followups.patch`（TP=2 + vision、TP=2 融合 dual bulk allreduce），对应上游 PR [#13109](https://github.com/Niko1221/Strata/pull/13109)。不换模型、不刷 VBIOS、不写熔丝、输出数值一致。

---

## 📌 快速导航（下载前先看）

- 🟢 **已升级 v0.2.49 / engine 0.1.101**：主优化已在官方主线里，**不需要打补丁**。想要 TP=2 下用 vision、以及 TP=2 prefill 额外 +2–3%：下载 [`sm75-v249-followups.patch`](sm75-v249-followups.patch)，在 `v0.2.49` 上 `git am`（或 `git apply`），见「快速开始」方式 C。
- 🔵 **仍在 v0.2.48 / engine 0.1.100**：下载 [`sm75-v248.patch`](sm75-v248.patch)，在 Strata `0ad1f3d24` 上 `git am`，prefill 987 → 2011 tok/s（2.04×），见方式 B。
- 🟣 **想直接看完整代码**：[`yd19911106/Strata` 分支 `nemochonk-sm75-v248`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248)（v0.2.48 最新 3 个提交）或 [`nemochonk-sm75-followups`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-followups)（v0.2.49 + follow-up 3 个提交）。
- 📖 **想知道为什么快**：[`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) —— 中文在前的双语技术说明，包含瓶颈分析、各项改动、环境变量表、移植与 follow-up 备注。
- 🧭 **上游状态**：PR [#12816](https://github.com/Niko1221/Strata/pull/12816) 已合入 **v0.2.49**（保留原作者）；follow-up PR [#13109](https://github.com/Niko1221/Strata/pull/13109)（`02db7c16` + `6311ad5a` + HIP 修复 `096ad256`）等待维护者审核。

---

## 🏁 实测成绩

平台：2× RTX 2080 Ti 22G（sm_75，72 SM 开核 + Tensor 速率解锁，**160 W 功耗墙**，3 通道 DDR4-1600），`NemoChonk-Nano-95B-A7B-Heretic-GSQ-RCO-3.25.gguf`（GSQ-RCO-IQ3_S 系列），ctx 262144，MTP 投机解码开启。

### v0.2.49 / engine 0.1.101（官方主线，含本补丁核心优化）

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对官方 0.1.100 |
|---|---:|---:|---:|
| 官方 0.1.100（v0.2.48，无补丁） | 987 | ≈102 | 1.00× |
| 官方 0.1.101（v0.2.49，已含补丁核心） | **2027–2077**（3.4K 探针）/ **2172**（9.4K 探针） | **146**（短上下文）/ **114**（8K） | **≈2.1×** |
| v0.2.48 补丁版（`sm75-v248.patch`） | 2011 | ≈128 | 2.04× |

- v0.2.49 实测为本机升级后的 2918 / 8192 token 探针；输出正确性（沸点 / 9.11 vs 9.9 / 翻译 / ASR 转写与音频对话）全部通过。
- 本机 P2P 关闭，v0.2.49 走 `PEER-POOL (host-staged)`，不触发自动 TP=2；v0.2.49 本身已包含 TC75 / dense MQA / split-KV / GDP rec2 / peer early，无需额外补丁。

### v0.2.48 / engine 0.1.100 补丁版

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对原版 Prefill |
|---|---:|---:|---:|
| 官方 0.1.100（无补丁） | 987 | ≈102 | 1.00× |
| **本补丁 v0.2.48（默认开关）** | **2011**（2023 / 2001 / 2008） | **≈128**（400-token 请求 3.13 s） | **2.04×** |
| 本补丁但 `NCX_IQ_TC75=0`（对照） | 938 | — | 0.95× |

- Prefill 为 2918-token 探针 3 次均值；decode 为 400-token 请求（engine `spec: 400 tokens in 3131 ms`，`MTP_STATS used=279 accepted=102`）。
- 数值一致性：TC75 vs dp4a 同输入对比（3 次 np=230 的层调用）最大绝对差 `8.5e-6 ~ 1.9e-5`（fp32 舍入级），230/230 pairs 一致、0 NaN；聊天抽检（水的沸点 / 9.11 vs 9.9 / 753-token 文档找隐藏数字 48213）全部正确。

### v0.2.49 follow-up 补丁（`sm75-v249-followups.patch`）

在 2× RTX 2080 Ti 22G、TP=2 + 256K POOL + vision + dmtp5、**P2P-direct**、160 W、开草稿环境实测（host-staged 下差异在 run-to-run 噪声内）：

| 测试 | 修改前 | 修改后 | 提升 |
|---|---:|---:|---:|
| 融合 dual bulk allreduce，2918 探针 | 1488 tok/s | 1520 tok/s | +2.2% |
| 融合 dual bulk allreduce，9.4K prompt | 1341 tok/s | 1367 tok/s | +2.0% |
| 融合 dual bulk allreduce，75K prompt | 1021 tok/s | 1056 tok/s | +3.4% |
| 融合 dual bulk allreduce，150K prompt | 803 tok/s | 827 tok/s | +3.0% |

- TP=2 + vision：图像问答（白底红圆蓝方块）、65K token 长文检索 48213 正确；prefill ~1.4–1.7k tok/s、decode ~120–125 tok/s。
- 每 MoE 层同步 bulk allreduce 从 3 次降到 2 次（mixer + routed 合并到同一对 barrier）；`T <= 32` 快路径不变。

> 旧版（v0.2.44 / engine 0.1.96，`build37`）的 3.5× 数据见下方「历史版本」与 [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch)。

---

## 🚀 快速开始

### 方式 A：直接克隆优化分支并编译

```bash
# v0.2.49 + follow-ups（推荐，新版本）
git clone --branch nemochonk-sm75-followups https://github.com/yd19911106/Strata.git
# 或 v0.2.48 完整补丁（3 个提交）
# git clone --branch nemochonk-sm75-v248 https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

产物 `build/ncx`。若通过 Strata 组件目录加载，将其复制为 `strata-nemochonk` 并同步更新 `engine-component.json` 的 `sha256` 与 `bytes`（`local:true`，去掉 `signature`）后重启服务。

### 方式 B：v0.2.48 只打补丁

```bash
git checkout 0ad1f3d24   # upstream v0.2.48 / engine 0.1.100
git am /path/to/sm75-v248.patch
# 或仅应用改动：git apply sm75-v248.patch
```

### 方式 C：v0.2.49 只打 follow-up 补丁（可选）

```bash
git checkout v0.2.49     # upstream v0.2.49 / engine 0.1.101（核心优化已在主线）
git am /path/to/sm75-v249-followups.patch
# 或仅应用改动：git apply sm75-v249-followups.patch
```

只有需要 **`--tp 2 --vision`** 或 TP=2 P2P-direct prefill 额外 +2–3% 时才需要打这个补丁；peer-pool / 单卡用户不用打。

### 默认即最优，无需额外调参

补丁引入的 `NCX_*` 开关默认即快路径（`NCX_IQ_TC75` / `NCX_MQA_DENSE` / `NCX_MQA_SPLIT` / `NCX_GDP_REC2` / `NCX_PEER_EARLY` 等均默认开启，置 `0` 可回退做对照），不需要额外配置。完整变量表见 [双语技术说明](docs/NEMOCHONK_SM75_OPT.md#四可调环境变量)。

---

## 📁 仓库内容

| 文件 | 说明 |
|---|---|
| `sm75-v249-followups.patch` | **v0.2.49 / engine 0.1.101 follow-up 补丁**（3 个提交：TP=2 + vision、TP=2 融合 dual bulk allreduce、HIP 路由修复；仅 `ncx_main.cu`、`ncx_tp2.cuh`、文档 3 个文件，+85 / −5 行；`git am` 可直接用） |
| `sm75-v248.patch` | **v0.2.48 / engine 0.1.100 完整补丁**（3 个提交：核心优化、TP=2 路径 TC75、TP=2 + vision 与融合 allreduce；13 个源码文件 + 文档，+2072 / −68 行，`git am` 可直接用） |
| `x99_ncx_opt_build37.patch` | 历史版本补丁（v0.2.44 / engine 0.1.96，保留供参考） |
| `docs/NEMOCHONK_SM75_OPT.md` | 中文在前的双语技术说明：优化思路、移植备注、follow-up 说明、构建/补丁用法、环境变量、实测数据 |
| `docs/power_sweep_100_300W.csv` | 历史功耗扫描数据（v0.2.44 时期，双卡 100–300 W 每 10 W 一档 21 档；仅作参考） |
| `README_EN.md` | 英文版主页 |

---

## 🕰 历史版本（v0.2.44 / engine 0.1.96，`build37`）

以下数据来自旧版本，与当前表格不可直接对比，仅作参考：

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对原版 Prefill |
|---|---:|---:|---:|
| 原版 0.1.96 + 140 W，未解锁 | 828.5 | 105.2 | 1.00× |
| 本补丁 + 68 SM + 原厂 Tensor，300 W | ~2958 | ~141 | 3.57× |
| 本补丁 + 72 SM + Tensor 解锁，300 W | ~3010–3075 | ~140–146 | 3.65× |

100–300 W 21 档完整数据见 [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv)；旧版精度校验：4096×4096 全矩阵 SGEMM 最大相对误差 `3.78e-6`、0 NaN，0 条 Xid。

---

## 🙏 致谢与许可

基于开源项目 **[Niko1221/Strata](https://github.com/Niko1221/Strata)**（MIT License，Copyright © 2026 Niko1221 and the Strata contributors）的 `nemochonk` 引擎开发，优化仅涉及 `engine/src/nemochonk/` 下源码文件。上游许可证全文见 [`LICENSE`](LICENSE)，第三方声明见 [`NOTICE.md`](NOTICE.md)。

本仓库中的补丁与文档同样按 MIT 许可提供；分发时请保留上游版权声明与许可文本。
