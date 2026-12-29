# NemoChonk sm_75 加速补丁 — 为 RTX 2080 Ti / 20 系（Turing）而生

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.96%20%2F%20v0.2.44-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

**简体中文** · [English](README_EN.md) · [优化思路与补丁用法（中英双语）](docs/NEMOCHONK_SM75_OPT.md) · [完整功耗扫描 CSV](docs/power_sweep_100_300W.csv) · [代码分支](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-prefill-opt)

> 面向 **NVIDIA RTX 2080 Ti 与 GeForce 20 系（Turing, sm_75）** 的 Strata `nemochonk` 引擎速度优化。只改 11 个 CUDA 源码文件，**不换模型、不刷 VBIOS、不写熔丝、输出数值一致**；原厂 68 SM / 原厂 Tensor 速率即可直接使用，UEFI 开核与 Tensor 解锁只是额外叠加增益。

---

## 📌 快速导航（下载前先看）

- 🟢 **只想应用优化**：下载 [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch)，在 Strata `3cc82e5a4`（v0.2.44 / engine 0.1.96）上 `git am` 即可，见下方「快速开始」。
- 🔵 **想直接看完整代码**：[`yd19911106/Strata` 分支 `nemochonk-sm75-prefill-opt`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-prefill-opt)，只有 2 个干净提交（引擎优化 + 双语说明）。
- 📖 **想知道为什么快**：[`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) —— 中文在前的双语技术说明，包含瓶颈分析、五项改动、环境变量表。
- ⚡ **关心功耗/稳定性**：[`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv) —— 双卡 100–300 W 每 10 W 一档共 21 档实测；**200 W 档即可拿到 300 W 约 90% 的吞吐**。

---

## 🏁 实测成绩

平台：2× RTX 2080 Ti 22G（sm_75，双 72 SM + Tensor 速率解锁，300 W），`NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`，ctx 262144，MTP 投机解码开启。

| 配置 | Prefill (tok/s) | Decode (tok/s) | 相对原版 Prefill |
|---|---:|---:|---:|
| 原版 0.1.96 + 140 W，未解锁 | 828.5 | 105.2 | 1.00× |
| 原版 0.1.96 + 300 W，未解锁 | ~1062 | — | ~1.28× |
| **本补丁 + 68 SM + 原厂 Tensor，300 W** | **~2958** | **~141** | **3.57×** |
| **本补丁 + 72 SM + Tensor 解锁，300 W** | **~3010–3075** | **~140–146** | **3.65×** |

**收益拆解**（严格控制变量实测）：

| 项目 | 底层变化 | 端到端 Prefill 增益 |
|---|---|---|
| 本补丁源码内核 | sm_75 INT8 IMMA 融合 IQ 在线解码等 5 项 | 主体增益（828 → ~2958） |
| Tensor 速率解锁 | cuBLAS FP16 GEMM 40.2 → 65.0 TFLOPS（+62%） | **+7.7%** |
| 物理开核 68 → 72 SM | 每卡多 4 个 SM | **+2.6%** |

> 精度与稳定性：4096×4096 全矩阵 SGEMM 校验最大相对误差 `3.78e-6`、0 NaN；30 秒双卡满载并发压测通过；本次开机 0 条 Xid。

---

## ⚙️ 硬件与功耗档位

| 场景 | 建议设置 | 效果 |
|---|---|---|
| **原厂即可用** | 68 SM、原厂 Tensor、300 W | 无需任何 UEFI 修改，prefill ~2958 tok/s |
| **性价比推荐** | 单卡 **200 W** 功耗墙 | 拿到 300 W 约 **90%** 吞吐（2731 vs 3035 tok/s），双卡总功耗上限低 1/3 |
| **峰值性能** | 72 SM + Tensor 解锁 + 300 W | prefill ~3035、decode ~143.9 tok/s |

100–300 W 全 21 档趋势（节选）：

| 单卡功耗墙 | Prefill tok/s | Decode tok/s | Prefill 能效 tok/s/W |
|---:|---:|---:|---:|
| 100 W | 1131.4 | 54.60 | 5.66 |
| 140 W | 2052.8 | 110.20 | 7.33 |
| **150 W** | 2271.2 | 114.90 | **7.57** |
| **160 W** | 2426.6 | 115.75 | **7.58 ← 能效峰** |
| 200 W | 2731.2 | 132.50 | 6.83 |
| 240 W | 2891.9 | 142.60 | 6.02 |
| 300 W | 3035.1 | 143.85 | 5.06 |

完整 21 档见 [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv)。

---

## 🚀 快速开始

### 方式 A：直接克隆优化分支并编译（推荐）

```bash
git clone --branch nemochonk-sm75-prefill-opt https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

产物 `build/ncx`。若通过 Strata 组件目录加载，将其复制为 `strata-nemochonk` 并同步更新 `engine-component.json` 的 `sha256` 与 `bytes` 后重启服务。

### 方式 B：只打补丁

```bash
git checkout 3cc82e5a4   # v0.2.44 / engine 0.1.96
git am /path/to/x99_ncx_opt_build37.patch
# 或仅应用改动：git apply x99_ncx_opt_build37.patch
```

### 默认即最优，无需额外调参

补丁引入的全部 `NCX_*` 开关默认已设为推荐值；68/72 SM 下均实测 `NCX_MQA_SPLIT=2` 最优，开核后不需要重新调参。完整变量表见 [双语技术说明](docs/NEMOCHONK_SM75_OPT.md#四可调环境变量)。

---

## 📁 仓库内容

| 文件 | 说明 |
|---|---|
| `x99_ncx_opt_build37.patch` | 完整优化补丁（11 个文件，+1135 / -42 行，含提交说明） |
| `docs/NEMOCHONK_SM75_OPT.md` | 中文在前的双语说明：优化思路、构建/补丁用法、环境变量、实测数据 |
| `docs/power_sweep_100_300W.csv` | 双卡 100–300 W 每 10 W 档实测数据（吞吐、能效、频率、温度、功耗） |
| `README_EN.md` | 英文版主页 |

---

## 🙏 致谢与许可

基于开源项目 **[Niko1221/Strata](https://github.com/Niko1221/Strata)**（MIT License，Copyright © 2026 Niko1221 and the Strata contributors）的 `nemochonk` 引擎开发，优化仅涉及 `engine/src/nemochonk/` 下 11 个源码文件。上游许可证全文见 [`LICENSE`](LICENSE)，第三方声明见 [`NOTICE.md`](NOTICE.md)。

本仓库中的补丁与文档同样按 MIT 许可提供；分发时请保留上游版权声明与许可文本。
