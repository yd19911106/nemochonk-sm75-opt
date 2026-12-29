# Notices / 版权与第三方声明

- Upstream project: **Strata** — https://github.com/Niko1221/Strata
  - MIT License, `Copyright (c) 2026 Niko1221 and the Strata contributors` (see `LICENSE`).
  - This repository distributes only a patch and documentation derived from `engine/src/nemochonk/` at base commit `3cc82e5a4` (v0.2.44 / engine 0.1.96); no upstream source tree is copied here.
- Upstream third-party notices (DFlash2 / TJM8874 MIT, Inkling-2-Mini-DFlash2 Apache-2.0, Qwen4-35B-A3B Apache-2.0) remain in the upstream repository under `notices/` and `terminal/engine/licenses/` and are retained when the patch is applied to Strata.
- Benchmarks and power-sweep measurements in this repository were collected on 2x RTX 2080 Ti 22GB (sm_75) with the NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_S.gguf model; hardware firmware unlocks (72 SM / Tensor-rate) are optional and are not part of the patch.
