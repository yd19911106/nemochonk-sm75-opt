# NemoChonk sm_75 Speed Patch — Built for RTX 2080 Ti / GeForce 20-series (Turing)

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.100%20%2F%20v0.2.48-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

[简体中文](README.md) · **English** · [Bilingual technical guide (Chinese first)](docs/NEMOCHONK_SM75_OPT.md) · [Code branch](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248)

> Speed optimizations for Strata's native `nemochonk` engine on **NVIDIA RTX 2080 Ti and GeForce 20-series (Turing, sm_75)**. Current version targets upstream **v0.2.48 (engine 0.1.100, commit `0ad1f3d24`)** and touches only **12 source files under `engine/src/nemochonk/` (+1734 / −63 lines)** — **no model conversion, no VBIOS flash, no fuse writes, numerically identical output**. Works on stock 68 SM / stock Tensor clocks out of the box.

---

## 📌 Quick Track Routing

- 🟢 **Just want the optimization**: grab [`sm75-v248.patch`](sm75-v248.patch) and `git am` it onto Strata `0ad1f3d24` (v0.2.48 / engine 0.1.100).
- 🔵 **Want the full code**: [`yd19911106/Strata` branch `nemochonk-sm75-v248`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248), two clean commits (`900e7360d` engine optimization + updated bilingual guide; `f3d9003b` TC75 in the TP=2 path).
- 📖 **Why it is faster**: [`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) — bottleneck analysis, changes, porting notes, tunable variables.
- 🧭 **Upstream status**: PR [#12816](https://github.com/Niko1221/Strata/pull/12816) (head retargeted to the v0.2.48 commit `900e7360d`) and scope approval issue [#12881](https://github.com/Niko1221/Strata/issues/12881) are open for maintainer review.

---

## 🏁 Measured results (v0.2.48 / engine 0.1.100)

Platform: 2× RTX 2080 Ti 22G (sm_75, 72 SM + Tensor-rate unlock, **160 W power limit**, 3-channel DDR4-1600), `NemoChonk-Nano-95B-A7B-Heretic-GSQ-RCO-3.25.gguf` (GSQ-RCO-IQ3_S family), ctx 262144, MTP speculative decoding on.

| Configuration | Prefill (tok/s) | Decode (tok/s) | Prefill vs stock |
|---|---:|---:|---:|
| Stock 0.1.100 (no patch) | 987 | ≈102 | 1.00× |
| **This patch, v0.2.48 (defaults)** | **2011** (2023 / 2001 / 2008) | **≈128** (400-token request in 3.13 s) | **2.04×** |
| This patch with `NCX_IQ_TC75=0` (A/B) | 938 | — | 0.95× |

- Prefill = 2918-token probe, mean of 3 runs; decode = 400-token request (engine `spec: 400 tokens in 3131 ms`, `MTP_STATS used=279 accepted=102`).
- The bulk of the gain is **TC75**: sm_75 native INT8 Tensor Core (IMMA) expert prefill kernel with fused on-the-fly IQ decoding (turning it off drops 2011 → 938); the rest comes from dense MQA prefill, split-KV, GDP rec2 and the peer early pipeline.
- Numerical parity: TC75 vs dp4a on identical inputs (3 layer calls with np=230 pairs) max abs diff `8.5e-6 .. 1.9e-5` (fp32 rounding), 230/230 pairs match, 0 NaN; chat spot checks (boiling point / 9.11 vs 9.9 / 753-token document lookup for hidden number 48213) all correct.
- The old v0.2.44 / engine 0.1.96 (`build37`) ~3.5× numbers are kept in "Historical version" below and in [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch). Stock 0.1.100 prefill is already much faster than 0.1.99, so the relative gain is now ~2.0× instead of ~3.5×.

---

## 🚀 Quick start

### Option A: Clone the optimized branch and build (recommended)

```bash
git clone --branch nemochonk-sm75-v248 https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

Binary: `build/ncx`. If Strata loads the engine via its component directory, copy it as `strata-nemochonk`, update `sha256` / `bytes` in `engine-component.json` (`local:true`, drop `signature`) and restart the service.

### Option B: Apply only the patch

```bash
git checkout 0ad1f3d24   # upstream v0.2.48 / engine 0.1.100
git am /path/to/sm75-v248.patch
# or without committing: git apply sm75-v248.patch
```

### Defaults are already optimal

All `NCX_*` switches introduced by the patch default to the fast path (`NCX_IQ_TC75` / `NCX_MQA_DENSE` / `NCX_MQA_SPLIT` / `NCX_GDP_REC2` / `NCX_PEER_EARLY` … are on by default; set `0` to fall back for A/B). See the [bilingual technical guide](docs/NEMOCHONK_SM75_OPT.md) for the full variable table.

---

## 📁 Repository contents

| File | Description |
|---|---|
| `sm75-v248.patch` | **Current v0.2.48 patch** (12 source files, +1734 / −63 lines, plus the updated guide; 2 commits with full messages, `git am` ready) |
| `x99_ncx_opt_build37.patch` | Historical patch (v0.2.44 / engine 0.1.96, kept for reference) |
| `docs/NEMOCHONK_SM75_OPT.md` | Chinese-first bilingual guide (v0.2.48 edition): design, porting notes, build/patch usage, variables, benchmarks |
| `docs/power_sweep_100_300W.csv` | Historical power sweep (v0.2.44 era, 21 steps 100–300 W per GPU; reference only, not re-run on v0.2.48) |
| `README.md` | 简体中文主页 |

---

## 🕰 Historical version (v0.2.44 / engine 0.1.96, `build37`)

From the old version, not directly comparable with the v0.2.48 table above:

| Configuration | Prefill (tok/s) | Decode (tok/s) | Prefill vs stock |
|---|---:|---:|---:|
| Stock 0.1.96 + 140 W, no unlock | 828.5 | 105.2 | 1.00× |
| This patch + 68 SM + stock Tensor, 300 W | ~2958 | ~141 | 3.57× |
| This patch + 72 SM + Tensor unlock, 300 W | ~3010–3075 | ~140–146 | 3.65× |

Full 21-step sweep: [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv); old accuracy check: full 4096×4096 SGEMM max relative error `3.78e-6`, 0 NaN, 0 Xid.

---

## 🙏 Credits and license

Built on the open-source **[Niko1221/Strata](https://github.com/Niko1221/Strata)** engine (MIT License, Copyright © 2026 Niko1221 and the Strata contributors); optimizations touch only 12 source files under `engine/src/nemochonk/`. Upstream license text is in [`LICENSE`](LICENSE) and third-party notices in [`NOTICE.md`](NOTICE.md).

The patch and documentation in this repository are likewise provided under MIT; please retain the upstream copyright and permission notice when redistributing.
