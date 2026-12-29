# NemoChonk sm_75 Speed Patch — Built for RTX 2080 Ti / GeForce 20-series (Turing)

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.96%20%2F%20v0.2.44-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

[简体中文](README.md) · **English** · [Bilingual technical guide (Chinese first)](docs/NEMOCHONK_SM75_OPT.md) · [Power sweep CSV](docs/power_sweep_100_300W.csv) · [Code branch](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-prefill-opt)

> Speed optimizations for Strata's native `nemochonk` engine on **NVIDIA RTX 2080 Ti and GeForce 20-series (Turing, sm_75)**. Only 11 CUDA source files changed — **no model conversion, no VBIOS flash, no fuse writes, numerically identical output**. Works on stock 68 SM / stock Tensor clocks out of the box; UEFI SM unlock and Tensor-rate unlock are optional extra gains.

---

## 📌 Quick Track Routing

- 🟢 **Just want the optimization**: grab [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch) and `git am` it onto Strata `3cc82e5a4` (v0.2.44 / engine 0.1.96).
- 🔵 **Want the full code**: [`yd19911106/Strata` branch `nemochonk-sm75-prefill-opt`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-prefill-opt), two clean commits (engine optimization + bilingual guide).
- 📖 **Why it is faster**: [`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) — bottleneck analysis, five changes, tunable variables.
- ⚡ **Power / stability data**: [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv) — 21 steps from 100 W to 300 W per GPU; **200 W keeps ~90% of 300 W throughput**.

---

## 🏁 Measured results

Platform: 2× RTX 2080 Ti 22G (sm_75, dual 72 SM + Tensor-rate unlock, 300 W), `NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf`, ctx 262144, MTP speculative decoding enabled.

| Configuration | Prefill (tok/s) | Decode (tok/s) | Prefill vs stock |
|---|---:|---:|---:|
| Stock 0.1.96 + 140 W, no unlock | 828.5 | 105.2 | 1.00× |
| Stock 0.1.96 + 300 W, no unlock | ~1062 | — | ~1.28× |
| **This patch + 68 SM + stock Tensor, 300 W** | **~2958** | **~141** | **3.57×** |
| **This patch + 72 SM + Tensor unlock, 300 W** | **~3010–3075** | **~140–146** | **3.65×** |

Controlled-variable breakdown:

| Item | Low-level effect | End-to-end prefill gain |
|---|---|---|
| Source kernels in this patch | sm_75 INT8 IMMA with fused on-the-fly IQ decode, plus 4 more | Main gain (828 -> ~2958) |
| Tensor-rate unlock | cuBLAS FP16 GEMM 40.2 -> 65.0 TFLOPS (+62%) | **+7.7%** |
| Physical SM unlock 68 -> 72 | 4 more SMs per GPU | **+2.6%** |

> Accuracy and stability: full 4096×4096 SGEMM check max relative error `3.78e-6`, 0 NaN; 30 s dual-GPU concurrent stress passed; 0 Xid errors on the test boot.

---

## ⚙️ Hardware and power tiers

| Scenario | Recommended setting | Result |
|---|---|---|
| **Stock hardware** | 68 SM, stock Tensor clocks, 300 W | No UEFI changes needed; ~2958 tok/s prefill |
| **Best value** | **200 W** per card | ~**90%** of 300 W throughput (2731 vs 3035 tok/s), one-third less combined power headroom |
| **Peak performance** | 72 SM + Tensor unlock + 300 W | ~3035 prefill, ~143.9 decode tok/s |

| Per-GPU limit | Prefill tok/s | Decode tok/s | Prefill eff. tok/s/W |
|---:|---:|---:|---:|
| 100 W | 1131.4 | 54.60 | 5.66 |
| 140 W | 2052.8 | 110.20 | 7.33 |
| **150 W** | 2271.2 | 114.90 | **7.57** |
| **160 W** | 2426.6 | 115.75 | **7.58 ← peak efficiency** |
| 200 W | 2731.2 | 132.50 | 6.83 |
| 240 W | 2891.9 | 142.60 | 6.02 |
| 300 W | 3035.1 | 143.85 | 5.06 |

Full 21-step table: [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv).

---

## 🚀 Quick start

### Option A: Clone the optimized branch and build (recommended)

```bash
git clone --branch nemochonk-sm75-prefill-opt https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

Binary: `build/ncx`. If Strata loads the engine via its component directory, copy it as `strata-nemochonk` and update `sha256` / `bytes` in `engine-component.json` before restarting the service.

### Option B: Apply only the patch

```bash
git checkout 3cc82e5a4   # v0.2.44 / engine 0.1.96
git am /path/to/x99_ncx_opt_build37.patch
# or without committing: git apply x99_ncx_opt_build37.patch
```

### Defaults are already optimal

All `NCX_*` switches default to the tuned values; `NCX_MQA_SPLIT=2` measured best on both 68 and 72 SM, so no retuning is needed after unlocking. See the [bilingual technical guide](docs/NEMOCHONK_SM75_OPT.md) for the full variable table.

---

## 📁 Repository contents

| File | Description |
|---|---|
| `x99_ncx_opt_build37.patch` | Full patch (11 files, +1135 / -42 lines, with commit message) |
| `docs/NEMOCHONK_SM75_OPT.md` | Chinese-first bilingual guide: design, build/patch usage, variables, benchmarks |
| `docs/power_sweep_100_300W.csv` | Dual-GPU 100–300 W sweep in 10 W steps (throughput, efficiency, clocks, temps, power) |
| `README.md` | 简体中文主页 |

---

## 🙏 Credits and license

Built on the open-source **[Niko1221/Strata](https://github.com/Niko1221/Strata)** engine (MIT License, Copyright © 2026 Niko1221 and the Strata contributors); optimizations touch only 11 source files under `engine/src/nemochonk/`. Upstream license text is in [`LICENSE`](LICENSE) and third-party notices in [`NOTICE.md`](NOTICE.md).

The patch and documentation in this repository are likewise provided under MIT; please retain the upstream copyright and permission notice when redistributing.
