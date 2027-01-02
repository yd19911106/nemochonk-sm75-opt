# NemoChonk sm_75 Speed Patch — Built for RTX 2080 Ti / GeForce 20-series (Turing)

![Turing](https://img.shields.io/badge/GPU-Turing%20sm__75-76b900?style=flat-square)
![2080 Ti](https://img.shields.io/badge/RTX-2080%20Ti%2022GB-green?style=flat-square)
![Strata](https://img.shields.io/badge/Strata-0.1.101%20%2F%20v0.2.49-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

[简体中文](README.md) · **English** · [Bilingual technical guide (Chinese first)](docs/NEMOCHONK_SM75_OPT.md) · [Code branch](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-followups)

> Speed optimizations for Strata's native `nemochonk` engine on **NVIDIA RTX 2080 Ti and GeForce 20-series (Turing, sm_75)**. The core optimizations (TC75 IMMA / dense MQA / split-KV / GDP rec2 / peer early / TP=2 TC75) were merged upstream in **v0.2.49 (engine 0.1.101)** with Git authorship preserved, so **v0.2.49 users do not need the main patch**. This repo keeps the full v0.2.48 patch `sm75-v248.patch` and adds the **v0.2.49 follow-up patch** `sm75-v249-followups.patch` (TP=2 + vision, fused TP=2 dual bulk allreduce), submitted as upstream PR [#13109](https://github.com/Niko1221/Strata/pull/13109). No model conversion, no VBIOS flash, no fuse writes, numerically identical output.

---

## 📌 Quick Track Routing

- 🟢 **Already on v0.2.49 / engine 0.1.101**: the main optimization is in stock Strata — **no patch needed**. For vision under TP=2 plus an extra +2–3% TP=2 prefill, grab [`sm75-v249-followups.patch`](sm75-v249-followups.patch) and `git am` (or `git apply`) it on `v0.2.49` — see Quick start Option C.
- 🔵 **Still on v0.2.48 / engine 0.1.100**: grab [`sm75-v248.patch`](sm75-v248.patch) and `git am` it on Strata `0ad1f3d24` — prefill 987 → 2011 tok/s (2.04×) — see Option B.
- 🟣 **Want the full code**: [`yd19911106/Strata` branch `nemochonk-sm75-v248`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-v248) (latest 3 commits on v0.2.48) or [`nemochonk-sm75-followups`](https://github.com/yd19911106/Strata/tree/nemochonk-sm75-followups) (v0.2.49 + 3 follow-up commits).
- 📖 **Why it is faster**: [`docs/NEMOCHONK_SM75_OPT.md`](docs/NEMOCHONK_SM75_OPT.md) — bottleneck analysis, changes, porting notes, follow-up notes, tunable variables.
- 🧭 **Upstream status**: PR [#12816](https://github.com/Niko1221/Strata/pull/12816) shipped in **v0.2.49**; follow-up PR [#13109](https://github.com/Niko1221/Strata/pull/13109) (`02db7c16` + `6311ad5a` + HIP fix `096ad256`) is open for maintainer review.

---

## 🏁 Measured results

Platform: 2× RTX 2080 Ti 22G (sm_75, 72 SM + Tensor-rate unlock, **160 W power limit**, 3-channel DDR4-1600), `NemoChonk-Nano-95B-A7B-Heretic-GSQ-RCO-3.25.gguf` (GSQ-RCO-IQ3_S family), ctx 262144, MTP speculative decoding on.

### v0.2.49 / engine 0.1.101 (stock, includes the merged core optimizations)

| Configuration | Prefill (tok/s) | Decode (tok/s) | vs stock 0.1.100 |
|---|---:|---:|---:|
| Stock 0.1.100 (v0.2.48, no patch) | 987 | ≈102 | 1.00× |
| Stock 0.1.101 (v0.2.49, merged core) | **2027–2077** (3.4K probe) / **2172** (9.4K probe) | **146** (short ctx) / **114** (8K) | **≈2.1×** |
| Patched v0.2.48 (`sm75-v248.patch`) | 2011 | ≈128 | 2.04× |

- v0.2.49 numbers measured on this rig after upgrading (2918 / 8192-token probes); correctness checks (boiling point / 9.11 vs 9.9 / translation / ASR transcription and audio chat) all passed.
- P2P is disabled on this rig, so v0.2.49 runs `PEER-POOL (host-staged)` and does not trigger automatic TP=2; v0.2.49 already includes TC75 / dense MQA / split-KV / GDP rec2 / peer early.

### v0.2.48 / engine 0.1.100 patched

| Configuration | Prefill (tok/s) | Decode (tok/s) | Prefill vs stock |
|---|---:|---:|---:|
| Stock 0.1.100 (no patch) | 987 | ≈102 | 1.00× |
| **This patch, v0.2.48 (defaults)** | **2011** (2023 / 2001 / 2008) | **≈128** (400-token request in 3.13 s) | **2.04×** |
| This patch with `NCX_IQ_TC75=0` (A/B) | 938 | — | 0.95× |

- Prefill = 2918-token probe, mean of 3 runs; decode = 400-token request (engine `spec: 400 tokens in 3131 ms`, `MTP_STATS used=279 accepted=102`).
- Numerical parity: TC75 vs dp4a on identical inputs (3 layer calls with np=230 pairs) max abs diff `8.5e-6 .. 1.9e-5` (fp32 rounding), 230/230 pairs match, 0 NaN; chat spot checks (boiling point / 9.11 vs 9.9 / 753-token hidden-number 48213 lookup) all correct.

### v0.2.49 follow-up patch (`sm75-v249-followups.patch`)

Measured on 2× RTX 2080 Ti 22G, TP=2 + 256K POOL + vision + dmtp5, **P2P-direct**, 160 W, draft on (on host-staged the delta is within run-to-run noise):

| Test | Before | After | Gain |
|---|---:|---:|---:|
| Fused dual bulk allreduce, 2918-token probe | 1488 tok/s | 1520 tok/s | +2.2% |
| Fused dual bulk allreduce, 9.4K prompt | 1341 tok/s | 1367 tok/s | +2.0% |
| Fused dual bulk allreduce, 75K prompt | 1021 tok/s | 1056 tok/s | +3.4% |
| Fused dual bulk allreduce, 150K prompt | 803 tok/s | 827 tok/s | +3.0% |

- TP=2 + vision: image Q&A (white background, red circle, blue square) and 65K-token needle retrieval (48213) correct; prefill ~1.4–1.7k tok/s, decode ~120–125 tok/s.
- Synchronous bulk allreduces per MoE layer drop from 3 to 2 (mixer + routed share one barrier pair); `T <= 32` fast path unchanged.

> Old v0.2.44 / engine 0.1.96 (`build37`) ~3.5× numbers are kept in "Historical version" below and in [`x99_ncx_opt_build37.patch`](x99_ncx_opt_build37.patch).

---

## 🚀 Quick start

### Option A: Clone the optimized branch and build

```bash
# v0.2.49 + follow-ups (recommended, current release)
git clone --branch nemochonk-sm75-followups https://github.com/yd19911106/Strata.git
# or v0.2.48 full patch (3 commits)
# git clone --branch nemochonk-sm75-v248 https://github.com/yd19911106/Strata.git
cd Strata/engine/src/nemochonk
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=75
cmake --build build --target ncx -j8
```

Binary: `build/ncx`. If Strata loads the engine via its component directory, copy it as `strata-nemochonk`, update `sha256` / `bytes` in `engine-component.json` (`local:true`, drop `signature`) and restart the service.

### Option B: v0.2.48 patch only

```bash
git checkout 0ad1f3d24   # upstream v0.2.48 / engine 0.1.100
git am /path/to/sm75-v248.patch
# or without committing: git apply sm75-v248.patch
```

### Option C: v0.2.49 follow-up patch only (optional)

```bash
git checkout v0.2.49     # upstream v0.2.49 / engine 0.1.101 (core already merged)
git am /path/to/sm75-v249-followups.patch
# or without committing: git apply sm75-v249-followups.patch
```

Only needed for **`--tp 2 --vision`** or an extra +2–3% on TP=2 P2P-direct prefill; peer-pool / single-GPU users can skip it.

### Defaults are already optimal

All `NCX_*` switches introduced by the patch default to the fast path (`NCX_IQ_TC75` / `NCX_MQA_DENSE` / `NCX_MQA_SPLIT` / `NCX_GDP_REC2` / `NCX_PEER_EARLY` … are on by default; set `0` to fall back for A/B). See the [bilingual technical guide](docs/NEMOCHONK_SM75_OPT.md) for the full variable table.

---

## 📁 Repository contents

| File | Description |
|---|---|
| `sm75-v249-followups.patch` | **v0.2.49 / engine 0.1.101 follow-up patch** (3 commits: TP=2 + vision, fused TP=2 dual bulk allreduce, HIP routing fix; only `ncx_main.cu`, `ncx_tp2.cuh`, docs — +85 / −5 lines; `git am` ready) |
| `sm75-v248.patch` | **v0.2.48 / engine 0.1.100 full patch** (3 commits: core optimization, TC75 in the TP=2 path, TP=2 + vision and fused allreduce; 13 source files + docs, +2072 / −68 lines; `git am` ready) |
| `x99_ncx_opt_build37.patch` | Historical patch (v0.2.44 / engine 0.1.96, kept for reference) |
| `docs/NEMOCHONK_SM75_OPT.md` | Chinese-first bilingual guide: design, porting notes, follow-up notes, build/patch usage, variables, benchmarks |
| `docs/power_sweep_100_300W.csv` | Historical power sweep (v0.2.44 era, 21 steps 100–300 W per GPU; reference only) |
| `README.md` | 简体中文主页 |

---

## 🕰 Historical version (v0.2.44 / engine 0.1.96, `build37`)

From the old version, not directly comparable with the tables above:

| Configuration | Prefill (tok/s) | Decode (tok/s) | Prefill vs stock |
|---|---:|---:|---:|
| Stock 0.1.96 + 140 W, no unlock | 828.5 | 105.2 | 1.00× |
| This patch + 68 SM + stock Tensor, 300 W | ~2958 | ~141 | 3.57× |
| This patch + 72 SM + Tensor unlock, 300 W | ~3010–3075 | ~140–146 | 3.65× |

Full 21-step sweep: [`docs/power_sweep_100_300W.csv`](docs/power_sweep_100_300W.csv); old accuracy check: full 4096×4096 SGEMM max relative error `3.78e-6`, 0 NaN, 0 Xid.

---

## 🙏 Credits and license

Built on the open-source **[Niko1221/Strata](https://github.com/Niko1221/Strata)** engine (MIT License, Copyright © 2026 Niko1221 and the Strata contributors); optimizations touch only source files under `engine/src/nemochonk/`. Upstream license text is in [`LICENSE`](LICENSE) and third-party notices in [`NOTICE.md`](NOTICE.md).

The patch and documentation in this repository are likewise provided under MIT; please retain the upstream copyright and permission notice when redistributing.
