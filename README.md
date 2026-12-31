# NemoChonk sm_75 加速补丁 — 为 RTX 2080 Ti / 20 系（Turing）而生

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.100%20%2F%20v0.2.48-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

**简体中文** · [English](README_EN.md) · [优化思路与补丁用法（中英双语）](docs/NEMOCHONK_SM75_OPT.md) · [代码分支](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248)

> 面向 **NVIDIA RTX 2080 Ti 与 GeForce 20 系（Turing, sm_75）** 的 Strata `nemochonk` 引擎速度优化。当前版本基于上游 **v0.2.48（engine 0.1.100，commit `0ad1f3d24`）**，只改 `engine/src/nemochonk/` 下 **12 个源码文件（+1734 / −63 行）**，**不换模型、不刷 VBIOS、不写熔丝、输出数值一致**；原厂 68 SM / 原厂 Tensor 速率即可直接使用。

---

## 📌 快速导航（下载前先看）

- 🟢 **只想应用优化**：下载 [`sm75-v248.patch`](sm75-v248.patch)，在 Strata `0ad1f3d24`（v0.2.48 / engine 0.1.100）上 `git am` 即可，见下方「快速开始」。
- 🔵 **想直接看完整代码**：[`yd19911106/Strata` 分支 `nemochonk-sm75-v248`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248)，两个干净提交（`900e7360d` 引擎优化 + 新版双语说明；`f3d9003b` TP=2 路径的 TC75 支持）。
- 📖 **想知道为什么快**：[`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) —— 中文在前的双语技术说明，包含瓶颈分析、各项改动、环境变量表、v0.2.48 移植备注。
- 🧭 **上游状态**：已向 `Niko1221/Strata` 提交 PR [#12816](https://github.com/Niko1221/Strata/pull/12816)（head 分支已切到 v0.2.48 提交 `900e7360d`）与 scope 审批 issue [#12881](https://github.com/Niko1221/Strata/issues/12881)，等待维护者审核。

---

## 🏁 实测成绩（v0.2.48 / engine 0.1.100）

平台：2× RTX 2080 Ti 22G（sm_75，72 SM 开核 + Tensor 速率解锁，**160 W 功耗墙**，3 通道 DDR4-1600），`NemoChonk-Nano-95B-A7B-Heretic-GSQ-RCO-3.25.gguf`（GSQ-RCO-IQ3_S 系列），ctx 262144，MTP 投机解码开启。

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对原版 Prefill |
|---|---:|---:|---:|
| 官方 0.1.100（无补丁） | 987 | ≈102 | 1.00× |
| **本补丁 v0.2.48（默认开关）** | **2011**（2023 / 2001 / 2008） | **≈128**（400-token 请求 3.13 s） | **2.04×** |
| 本补丁但 `NCX_IQ_TC75=0`（对照） | 938 | — | 0.95× |

- Prefill 为 2918-token 探针 3 次均值；decode 为 400-token 请求（engine `spec: 400 tokens in 3131 ms`，`MTP_STATS used=279 accepted=102`）。
- 收益大头是 **TC75**：sm_75 原生 INT8 Tensor Core（IMMA）融合 IQ 在线解码的专家 prefill kernel（关掉后 2011 → 938）；其余来自 dense MQA prefill、split-KV、GDP rec2 与 peer early 流水线。
- 数值一致性：TC75 vs dp4a 同输入对比（3 次 np=230 的层调用）最大绝对差 `8.5e-6 ~ 1.9e-5`（fp32 舍入级），230/230 pairs 一致、0 NaN；聊天抽检（水的沸点 / 9.11 vs 9.9 / 753-token 文档找隐藏数字 48213）全部正确。
- 旧版（v0.2.44 / engine 0.1.96，`build37`）的 3.5× 数据见下方「历史版本」与 [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch)。0.1.100 官方 prefill 本身已大幅提速，所以相对增益从 ~3.5× 变为 ~2.0×。

---

## 🚀 快速开始

### 方式 A：直接克隆优化分支并编译（推荐）

```bash
git clone --branch nemochonk-sm75-v248 https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

产物 `build/ncx`。若通过 Strata 组件目录加载，将其复制为 `strata-nemochonk` 并同步更新 `engine-component.json` 的 `sha256` 与 `bytes`（`local:true`，去掉 `signature`）后重启服务。

### 方式 B：只打补丁

```bash
git checkout 0ad1f3d24   # upstream v0.2.48 / engine 0.1.100
git am /path/to/sm75-v248.patch
# 或仅应用改动：git apply sm75-v248.patch
```

### 默认即最优，无需额外调参

补丁引入的 `NCX_*` 开关默认即快路径（`NCX_IQ_TC75` / `NCX_MQA_DENSE` / `NCX_MQA_SPLIT` / `NCX_GDP_REC2` / `NCX_PEER_EARLY` 等均默认开启，置 `0` 可回退做对照），不需要额外配置。完整变量表见 [双语技术说明](docs/NEMOCHONK_SM75_OPT.md#四可调环境变量)。

---

## 📁 仓库内容

| 文件 | 说明 |
|---|---|
| `sm75-v248.patch` | **v0.2.48 当前版补丁**（12 个源码文件，+1734 / −63 行，另含新版文档；2 个提交的完整说明，`git am` 可直接用） |
| `x99_ncx_opt_build37.patch` | 历史版本补丁（v0.2.44 / engine 0.1.96，保留供参考） |
| `docs/NEMOCHONK_SM75_OPT.md` | 中文在前的双语技术说明（v0.2.48 版）：优化思路、移植备注、构建/补丁用法、环境变量、实测数据 |
| `docs/power_sweep_100_300W.csv` | 历史功耗扫描数据（v0.2.44 时期，双卡 100–300 W 每 10 W 一档 21 档；仅作参考，v0.2.48 未重测） |
| `README_EN.md` | 英文版主页 |

---

## 🕰 历史版本（v0.2.44 / engine 0.1.96，`build37`）

以下数据来自旧版本，与当前 v0.2.48 表不可直接对比，仅作参考：

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对原版 Prefill |
|---|---:|---:|---:|
| 原版 0.1.96 + 140 W，未解锁 | 828.5 | 105.2 | 1.00× |
| 本补丁 + 68 SM + 原厂 Tensor，300 W | ~2958 | ~141 | 3.57× |
| 本补丁 + 72 SM + Tensor 解锁，300 W | ~3010–3075 | ~140–146 | 3.65× |

100–300 W 21 档完整数据见 [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv)；旧版精度校验：4096×4096 全矩阵 SGEMM 最大相对误差 `3.78e-6`、0 NaN，0 条 Xid。

---

## 🙏 致谢与许可

基于开源项目 **[Niko1221/Strata](https://github.com/Niko1221/Strata)**（MIT License，Copyright © 2026 Niko1221 and the Strata contributors）的 `nemochonk` 引擎开发，优化仅涉及 `engine/src/nemochonk/` 下 12 个源码文件。上游许可证全文见 [`LICENSE`](LICENSE)，第三方声明见 [`NOTICE.md`](NOTICE.md)。

本仓库中的补丁与文档同样按 MIT 许可提供；分发时请保留上游版权声明与许可文本。
