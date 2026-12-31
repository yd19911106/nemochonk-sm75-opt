# Notices / 版权与第三方声明

- Upstream project: **Strata** — https://github.com/Niko1221/Strata
  - MIT License, `Copyright (c) 2026 Niko1221 and the Strata contributors` (see `LICENSE`).
  - This repository distributes only patches and documentation derived from `engine/src/nemochonk/`: `sm75-v248.patch` is based on upstream `0ad1f3d24` (v0.2.48 / engine 0.1.100); the older `x99_ncx_opt_build37.patch` is based on `3cc82e5a4` (v0.2.44 / engine 0.1.96). No upstream source tree is copied here.
- Upstream third-party notices (DFlash2 / TJM8874 MIT, Inkling-2-Mini-DFlash2 Apache-2.0, Qwen4-35B-A3B Apache-2.0) remain in the upstream repository under `notices/` and `terminal/engine/licenses/` and are retained when the patch is applied to Strata.
- Benchmarks in this repository were collected on 2x RTX 2080 Ti 22GB (sm_75): the v0.2.48 table with NemoChonk-Nano-95B-A7B-Heretic-GSQ-RCO-3.25.gguf (160 W, 72 SM + Tensor-rate unlock), the historical v0.2.44 table and the power sweep with NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf. Hardware firmware unlocks (72 SM / Tensor-rate) are optional and are not part of the patch.
