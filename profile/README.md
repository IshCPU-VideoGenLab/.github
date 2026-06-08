<p align="center">
  <img src="https://raw.githubusercontent.com/IshCPU-VideoGenLab/.github/main/logo-banner.svg" alt="IshCPU-VideoGenLab — CPU-Native Video Generation" width="800">
</p>

<p align="center">
  <strong>Video generation that trains and runs entirely on commodity CPUs — no CUDA, no cloud, no GPU.</strong>
</p>

---

## What is IshCPU-VideoGenLab?

**IshCPU-VideoGenLab** is a research lab building the first video generation model that trains and runs entirely on commodity CPUs. The original proof-of-concept target was an HP Laptop 17 (Intel Pentium Gold 7505, 2 cores, 16 GB RAM) — the guiding thesis being *"if it runs on a Pentium Gold, it runs anywhere."* The work deliberately rejects the assumption that generative video requires expensive accelerators. By combining SSM architecture surgery, codec-inspired temporal modelling, 1-bit quantization, and portable SIMD kernels, the lab targets a **64–192× combined theoretical speedup** that makes CPU-native inference and training viable on hardware anyone can afford. The kernels run natively on both **x86 (AVX2)** and **ARM/Apple Silicon (NEON)**, so the CPU-native claim holds across architectures — not just on one machine.

## Repositories

| Repo | Phase | Description | Status |
|------|:-----:|-------------|:------:|
| [wan-profiler](https://github.com/IshCPU-VideoGenLab/wan-profiler) | 1 | Precise compute profiling of Wan 1.3B to find where the FLOPs go | 🟢 Ready |
| [mamba-video](https://github.com/IshCPU-VideoGenLab/mamba-video) | 2 | Replace transformer attention with Mamba SSM blocks (O(n) sequence cost) | 🟢 Ready |
| [codec-video-gen](https://github.com/IshCPU-VideoGenLab/codec-video-gen) | 3 | Codec-inspired temporal design — generate keyframes, predict deltas | 🟢 Ready |
| [bitnet-video](https://github.com/IshCPU-VideoGenLab/bitnet-video) | 4 | 1-bit weight quantization — matrix multiply becomes XNOR + popcount | 🟢 Ready |
| [simd-kernels](https://github.com/IshCPU-VideoGenLab/simd-kernels) | 5 | Portable SIMD kernels — one API, runs on x86 (AVX2) and ARM (NEON) | 🟢 Ready |
| [cpu-distributed](https://github.com/IshCPU-VideoGenLab/cpu-distributed) | 6 | Distributed evolution-strategies training across laptops on WiFi | 🟢 Ready |
| [cpu-video-gen](https://github.com/IshCPU-VideoGenLab/cpu-video-gen) | 7 | Flagship repo — the integrated model and the paper | 🟢 Ready |

## The Four Technical Pillars

1. **SSM architecture surgery** — swap quadratic transformer attention for linear-time Mamba state-space blocks.
2. **Codec-inspired temporal modelling** — treat video like a codec: synthesize keyframes, predict inter-frame deltas.
3. **1-bit quantization** — collapse dense matrix multiplies into XNOR + popcount over binary weights.
4. **Portable SIMD kernels** — hand-tuned AVX2 / NEON / scalar backends selected at compile time.

> **Combined theoretical speedup: 64–192×**

## Paper

**CPU-Native Video Generation: A Codec-Inspired SSM Architecture for Commodity Hardware**
An 11-page NeurIPS-format draft with methodology written and benchmark placeholders awaiting Phase 1+ results. *In progress.*

## Contributing

We use an issue-first, PR-only workflow. Before opening a pull request, please read:

- [Contributing Guide](https://github.com/IshCPU-VideoGenLab/.github/blob/main/CONTRIBUTING.md)
- [Version Control Guide](https://github.com/IshCPU-VideoGenLab/.github/blob/main/VERSION_CONTROL_GUIDE.md)

## Author

**Ishmael Affum Kwakye**
University of Ghana, Legon · [@calyxish](https://github.com/calyxish)

## License

MIT across all repositories.
