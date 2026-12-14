# Hi, I'm lichh666

I'm an undergraduate developer at Sun Yat-sen University building **lightweight AI tools, LLM systems experiments, and reproducible ML benchmarks** in Python and PyTorch.

My focus sits at the intersection of **practical AI developer tooling** (shipping low-footprint automated pipelines powered by modern LLM APIs like **xAI Grok**) and **rigorous model/system evaluation** (transparent baselines, reproducible artifacts, and explicit boundaries).

## Featured Projects

| Project | Highlights |
| --- | --- |
| ⚡ **[Daily Tech Brief](https://github.com/lichh666/daily-tech-brief)** | Lightweight daily open-source & tech intelligence pipeline (< 50 MB RAM). Native **xAI Grok `/v1/responses` + optional `x_search`** integration, Gemini auto-failover, bilingual (`en`/`zh`) output, SMTP/Bark alerts, and automated GitHub Pages publishing. |
| 🔬 **[Helix Artifact Reproduction](https://github.com/lichh666/helix-reproduction)** | Reproduction of *Helix (ASPLOS 2025)* heterogeneous-GPU LLM-serving simulation; debugging logs, solver-trace analysis, and clear separation between local runs and upstream precomputed results. |
| 🖼️ **[PyTorch Image Classification Benchmark](https://github.com/lichh666/pytorch-image-classification-benchmark)** | Controlled comparison of MyNet, ResNet18, and VGG16 on Imagewoof (11 configs, 76.10% selected-model test accuracy, saved predictions, and auditable metric checks). |
| 📊 **[NumPy BP Churn Prediction](https://github.com/lichh666/numpy-bp-churn-prediction)** | Vectorized NumPy backpropagation and 5 optimizers from scratch with validation-based selection (94.00% accuracy, 76.47% F1, explicit confusion matrix). |

## Notes & Infrastructure Guides

- 🖥️ **[Self-Hosted Low-Latency Remote Desktop Guide (ZH)](./docs/self-hosted-remote-desktop-guide.md)** — Zero-subscription tablet-to-PC remote control built on an 800 MiB Debian 12 VPS without Docker: **Apollo (NVENC 10-bit HEVC + SudoVDA virtual display) + Artemis + EasyTier** (28 ms P2P, native 7:5 borderless 2800×1968, auto display restore on disconnect) with **self-hosted RustDesk** as failover, plus full troubleshooting logs.

## Engineering Principles

- **Ship practical tools with minimal overhead**: Prefer clean standard-library / lightweight REST designs that run reliably on 1 GiB VPS instances or serverless GitHub Actions.
- **Evaluate honestly and reproducibly**: Keep train/val/test splits explicit, log failure cases, and document exact experimental boundaries.
- **Build in the open**: Maintain clear bilingual documentation, automated tests, and reproducible setups.
