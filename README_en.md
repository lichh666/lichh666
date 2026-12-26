# Hi, I'm Chenghong Li (李承鸿)

<p align="left">
  <a href="./README.md">简体中文</a> | <b>English</b>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/SYSU-Intelligent%20Science%20%26%20Tech-005826?style=flat-square" alt="SYSU" />
  <img src="https://img.shields.io/badge/Location-Shenzhen%2C%20China-2563EB?style=flat-square" alt="Shenzhen" />
  <a href="mailto:chenghongli132@gmail.com"><img src="https://img.shields.io/badge/Email-chenghongli132%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Python%20%7C%20PyTorch-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B17%20%7C%20ROS-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Go%20%7C%20Raft-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
</p>

Undergraduate in **Intelligent Science and Technology** at the **School of Intelligent Systems Engineering, Sun Yat-sen University** (B.Eng., 2024 – 2028 expected), based in Shenzhen, China.

My work focuses on **intelligent systems and core engineering** across **open-vocabulary computer vision (Python / PyTorch)**, **autonomous robotics 3D planning & geometric control (C++17 / ROS / Eigen3)**, and **fault-tolerant distributed storage systems (Go / Raft)**. I care deeply about leakage-free benchmarks, race-free concurrency, and reproducible engineering — all three flagship repositories are open-source and verified with **GitHub Actions CI**.

> 📌 **Open to Internships (Winter / Spring 2027)**: AI Algorithms, Robotics Systems, or Software / Distributed Systems Engineering (on-site in Shenzhen, hybrid, or remote). Feel free to reach out at [chenghongli132@gmail.com](mailto:chenghongli132@gmail.com).

---

## Flagship Projects

### 1. 🎯 [YOLOE-Open-Vocab-Opt: Training-Free Open-Vocabulary Detection, Segmentation & Auto-Labeling](https://github.com/lichh666/yoloe-open-vocab-opt)

[![CI](https://github.com/lichh666/yoloe-open-vocab-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/yoloe-open-vocab-opt/actions/workflows/ci.yml)
`Python` · `PyTorch` · `YOLOE` · `MobileCLIP2` · `OpenCV` · `LVIS`

- **SETPE (Structured Semantic Text Prototype Enhancement)**: Resolves LVIS 1,203-class vocabulary formatting mismatches via training-free lexical cleaning, disambiguation rewriting, multi-context prompt ensembling, and `post-RepRTA` centroid fusion — yielding **+2.14 / +2.75 Box AP** on `YOLOE-26n / 26s` with **zero inference latency overhead**.
- **3-View MS-WBMF**: Combines complementary scale/flip views using class-wise IoU clustering, ROI-local weighted mask fusion, and high-resolution small-object protection to avoid classic WBF confidence decay on small detections.
- **Leakage-Free Evaluation & Official Bug Fix**: Enforces strict separation between Dev (809 images, ablation & P80 threshold locking) and Independent Test (4,000 images); diagnosed and fixed the `lvis==0.5.3` segmentation area overwrite bug, plus 4-thread lossless RLE encoding and RTX 4050 latency profiling.
- **Key Results**: On 4,000 held-out test images, `YOLOE-26s` improves Box AP from **16.16 → 23.43 (+7.27)** and Mask AP by **+6.32**, expanding high-confidence auto-labeled instances at Dev-locked P80 from 54.8k to **94.5k (+72.4%, 79.29% verified precision)**; `YOLOE-26n` gains **+5.81 Box AP** (**+6.54 Rare APr**).

### 2. 🚁 [Quadrotor-3D-PnC: Autonomous 3D Path Planning, Trajectory Optimization & Delay-Compensated SO(3) Control](https://github.com/lichh666/quadrotor-3d-pnc)

[![CI](https://github.com/lichh666/quadrotor-3d-pnc/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/quadrotor-3d-pnc/actions/workflows/ci.yml)
`C++17` · `ROS` · `Eigen3` · `PCL` · `Python` · `CMake`

- **3D Frontend Planning & Smoothing**: Exact 3D Octile A\* on 26-connected inflated occupancy grids, paired with turn-penalized DP visibility shortcutting and 6-pass coordinate-wise corner smoothing preserving obstacle clearance.
- **Trajectory Optimization & Safety State Machine**: Quintic polynomial QP and B-spline trajectory optimization with velocity/acceleration bounds, continuous Bernstein control-hull clearance verification, and a ROS mission state machine with collision-triggered replanning.
- **Delay-Compensated SO(3) Geometric Control**: 6-DoF rigid-body dynamics and cascaded SO(3) controller featuring **5-frame queued-command predictive delay compensation** for first-order motor lag (`τ = 1/30 s`) and RPM saturation feedback, packaged as a standalone C++17 header-only library and Python closed-loop simulator.
- **Key Results**: **100% collision-free** across five 3D obstacle courses (M1–M5) in 100 Hz ROS simulations with **6.10–7.79 s arrival (6.982 s mean)**, **0.169–0.223 mm position RMSE (0.192 mm mean)**, and `0.0032 m/s` velocity RMSE.

### 3. 🧱 [Raft-Sharded-KV: Linearizable Sharded Distributed Key-Value Store in Go](https://github.com/lichh666/raft-sharded-kv)

[![CI](https://github.com/lichh666/raft-sharded-kv/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/raft-sharded-kv/actions/workflows/ci.yml)
`Go` · `Raft` · `RPC` · `Sharding` · `Porcupine`

- **Four-Layer Distributed Storage Stack**: Built from scratch in Go covering fault-tolerant MapReduce, Raft consensus (leader election, fast log conflict backtracking, persistence, `InstallSnapshot` compaction), linearizable single-group KV, and a sharded cluster (`ShardCtrler` + multi-replica `ShardKV`).
- **Online Shard Migration & Linearizability**: Deterministic minimum-migration rebalancing in `ShardCtrler`; shard-level state machine in `ShardKV` supporting **partial-handoff concurrent serving**, atomic deduplication table migration across shards, and asynchronous garbage collection of obsolete shards.
- **High-Concurrency Write Optimization**: Event-driven immediate asynchronous replication after `Raft.Start()` persistence, lock-free parallel per-source shard pulling, and client-side leader caching while strictly preserving Raft majority commit semantics.
- **Verification & Benchmarks**: Lifts 10-client write throughput from **7,310 to 13,617 ops/s (+86.3%)**; **39/39 PASS** across 3 rounds of the 13-test ShardKV suite (including GC cap ≤ 117 KB and partial handoff challenges), **25/25** Raft regression tests passing, and **0 data races** under `go test -race`.

---

## Other Projects & Engineering Practice

| Project / Area | Highlights |
| :--- | :--- |
| ⚡ **[Daily Tech Brief](https://github.com/lichh666/daily-tech-brief)** · [Live Demo](https://lichh666.github.io/daily-tech-brief/) [![CI](https://github.com/lichh666/daily-tech-brief/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/daily-tech-brief/actions/workflows/ci.yml) | Low-footprint (`< 50 MB` RAM) daily tech intelligence pipeline aggregating GitHub Trending & Hacker News with xAI Grok Responses API, Gemini auto-failover, bilingual (`en`/`zh`) summaries, and automated GitHub Pages deployment. |
| 🔬 **[Helix Artifact Reproduction](https://github.com/lichh666/helix-reproduction)** | Reproduction of *Helix (ASPLOS 2025)* heterogeneous-GPU LLM-serving simulation with detailed debugging logs, solver-trace analysis, and explicit local vs. upstream data boundaries. |
| 🖼️ **[PyTorch Image Classification Benchmark](https://github.com/lichh666/pytorch-image-classification-benchmark)** | Controlled comparison of MyNet, ResNet18, and VGG16 on Imagewoof2-160 (11 configs, stratified splits, auditable metric recomputation over 43,219 predictions, 76.10% test accuracy). |
| 📊 **[NumPy BP Churn Prediction](https://github.com/lichh666/numpy-bp-churn-prediction)** | Vectorized NumPy backpropagation and 5 optimizers implemented from scratch with validation-based selection (94.00% test accuracy, 76.47% F1). |
| 🤖 **Robotics Simulation & Hardware** | KUKA youBot 9-DoF screw-theory modeling and CoppeliaSim ODE closed-loop grasping (0.35 mm placement error); Turtlebot2 ROS navigation, Raspberry Pi mecanum OpenCV tracking, and TI F28335 DSP motor control bench debugging. |

---

## Education & Honors

- **Sun Yat-sen University (SYSU)** · School of Intelligent Systems Engineering · B.Eng. in Intelligent Science and Technology · *2024.09 – 2028.06 (Expected)*
  - **Core Coursework**: Distributed Systems, Computer Vision, Deep Learning, Mobile Robot Planning & Control, Data Structures & Algorithms, Modern Control Theory, Automatic Control Principles.
- **Competitions**:
  - 🏆 **15th China Robotics & AI Competition (Baidu Apollo Autonomous Driving Track)** — **National 3rd Prize & Guangdong 2nd Prize** (Team Leader; led core module development, integration, and debugging).
  - 📐 Participant in CUMCM (China Undergraduate Mathematical Contest in Modeling) and APMCM.

---

## Technical Skills

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `Python` · `Go` · `C++17` · `MATLAB / Simulink` · `Bash / PowerShell` |
| **AI & Vision** | `PyTorch` · `Ultralytics YOLOE` · `OpenCV` · `NumPy` · `Pandas` · `Matplotlib` · `LVIS / COCO Evaluation` |
| **Robotics & Control** | `ROS` · `Eigen3` · `CMake` · `3D A*` · `Polynomial QP` · `SO(3) Geometric Control` · `CoppeliaSim` |
| **Systems & Tooling** | `Raft & Sharded Storage` · `Go Concurrency & -race` · `Linux / WSL` · `Git / GitHub` · `GitHub Actions CI` |

---

## Notes & Infrastructure Guides

- 🖥️ **[Self-Hosted Low-Latency Remote Desktop Guide (ZH)](./docs/self-hosted-remote-desktop-guide.md)** — Zero-subscription tablet-to-PC remote control built on an 800 MiB Debian 12 VPS without Docker: `Apollo (NVENC 10-bit HEVC + SudoVDA virtual display) + Artemis + EasyTier` (28 ms P2P, native 7:5 borderless display, auto display restore) with self-hosted `RustDesk` failover and full troubleshooting notes.
