# Hi, I'm lichh666

I'm an undergraduate developer at Sun Yat-sen University building **open-vocabulary computer vision toolkits, distributed storage systems, autonomous quadrotor planning & control, and lightweight LLM developer tools** in **Python / PyTorch, Go, and C++17 / ROS**.

My focus sits at the intersection of **rigorous systems & algorithm engineering** (reproducible benchmarks, zero-race concurrency, sub-millimeter closed-loop control) and **practical AI developer tooling** (shipping low-footprint automated pipelines with explicit evaluation boundaries).

## Featured Projects

| Project | Highlights |
| --- | --- |
| 🎯 **[YOLOE Open-Vocabulary Optimization](https://github.com/lichh666/yoloe-open-vocab-opt)** | Training-free inference optimization (**SETPE** + **3-View MS-WBMF**) & federated auto-labeling evaluation for YOLOE on 1,203-class LVIS. On 4,000 held-out test images: **+5.81 / +7.27 Box AP**, **+4.63 / +6.32 Mask AP**, +72.4% auto-labeled instances at Dev-locked P80, plus `lvis==0.5.3` segm-area bug fix. |
| 🧱 **[Raft-Sharded-KV](https://github.com/lichh666/raft-sharded-kv)** | Linearizable sharded distributed key-value store in **Go** built on **Raft** (snapshots, `ShardCtrler` min-migration rebalancer, partial-handoff shard migration, async GC, MapReduce). Zero data races under `go test -race`; immediate log replication lifts 10-client write throughput by **+86.3%** (7.3k → 13.6k ops/s). |
| 🚁 **[Quadrotor-3D-PnC](https://github.com/lichh666/quadrotor-3d-pnc)** | Autonomous quadrotor 3D Octile A\* + DP shortcutting planner, safe polynomial QP trajectory optimization, and **delay-compensated SO(3) geometric control** in **C++17 / Eigen3** + ROS + standalone Python 6-DoF simulator. **100% collision-free** across 5 obstacle maps with **0.32–0.83 mm position RMSE**. |
| ⚡ **[Daily Tech Brief](https://github.com/lichh666/daily-tech-brief)** | Lightweight daily open-source & tech intelligence pipeline (< 50 MB RAM). Native **xAI Grok `/v1/responses` + optional `x_search`** integration, Gemini auto-failover, bilingual (`en`/`zh`) output, SMTP/Bark alerts, and automated GitHub Pages publishing. |
| 🔬 **[Helix Artifact Reproduction](https://github.com/lichh666/helix-reproduction)** | Reproduction of *Helix (ASPLOS 2025)* heterogeneous-GPU LLM-serving simulation; debugging logs, solver-trace analysis, and clear separation between local runs and upstream precomputed results. |
| 🖼️ **[PyTorch Image Classification Benchmark](https://github.com/lichh666/pytorch-image-classification-benchmark)** | Controlled comparison of MyNet, ResNet18, and VGG16 on Imagewoof (11 configs, 76.10% selected-model test accuracy, saved predictions, and auditable metric checks). |
| 📊 **[NumPy BP Churn Prediction](https://github.com/lichh666/numpy-bp-churn-prediction)** | Vectorized NumPy backpropagation and 5 optimizers from scratch with validation-based selection (94.00% accuracy, 76.47% F1, explicit confusion matrix). |

## Notes & Infrastructure Guides

- 🖥️ **[Self-Hosted Low-Latency Remote Desktop Guide (ZH)](./docs/self-hosted-remote-desktop-guide.md)** — Zero-subscription tablet-to-PC remote control built on an 800 MiB Debian 12 VPS without Docker: **Apollo (NVENC 10-bit HEVC + SudoVDA virtual display) + Artemis + EasyTier** (28 ms P2P, native 7:5 borderless 2800×1968, auto display restore on disconnect) with **self-hosted RustDesk** as failover, plus full troubleshooting logs.

## Engineering Principles

- **Ship practical tools with minimal overhead**: Prefer clean standard-library / lightweight designs that run reliably on edge hardware, 1 GiB VPS instances, or serverless GitHub Actions.
- **Evaluate honestly and reproducibly**: Keep train/val/test splits explicit, log failure cases, verify concurrency with `-race`, and document exact experimental boundaries.
- **Build in the open**: Maintain clear bilingual documentation, automated CI tests, and reproducible setups.
