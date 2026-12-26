# 你好，我是李承鸿 (Chenghong Li)

<p align="left">
  <b>简体中文</b> | <a href="./README_en.md">English</a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/SYSU-智能科学与技术-005826?style=flat-square" alt="SYSU" />
  <img src="https://img.shields.io/badge/Location-深圳%20Shenzhen-2563EB?style=flat-square" alt="Shenzhen" />
  <a href="mailto:chenghongli132@gmail.com"><img src="https://img.shields.io/badge/Email-chenghongli132%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Python%20%7C%20PyTorch-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B17%20%7C%20ROS-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Go%20%7C%20Raft-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
</p>

**中山大学智能工程学院 · 智能科学与技术专业 2024 级本科生**（2024.09 – 2028.06 预计），坐标深圳。

我专注于**智能系统与核心工程实践**，主要围绕 **开放词汇计算机视觉（Python / PyTorch）**、**自主机器人三维规划与几何控制（C++17 / ROS / Eigen3）** 与 **高可用分布式存储系统（Go / Raft）** 开展项目研发。注重严谨的实验对照与数据边界、零竞态并发安全以及可复现的工程交付——三大核心项目均已完整开源并通过 **GitHub Actions 自动化 CI** 验证。

> 📌 **实习联系**：开放 2027 寒假 / 春季实习机会（AI 算法 / 机器人系统 / 软件与分布式研发，深圳可到岗，支持远程或混合办公），欢迎通过邮件 [chenghongli132@gmail.com](mailto:chenghongli132@gmail.com) 联系。

---

## 核心代表项目（Flagship Projects）

### 1. 🎯 [YOLOE-Open-Vocab-Opt：开放词汇目标检测、实例分割与自动标注无训练优化](https://github.com/lichh666/yoloe-open-vocab-opt)

[![CI](https://github.com/lichh666/yoloe-open-vocab-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/yoloe-open-vocab-opt/actions/workflows/ci.yml)
`Python` · `PyTorch` · `YOLOE` · `MobileCLIP2` · `OpenCV` · `LVIS`

- **结构化文本原型增强（SETPE）**：针对 LVIS 1,203 类长尾词表的下划线与括号消歧格式失配，设计无需重训练的词形清洗、多上下文模板集成与 `post-RepRTA` 流形质心融合，在**零推理耗时增量**下实现 `YOLOE-26n / 26s` Box AP 提升 **+2.14 / +2.75**。
- **三视图框-掩码联合融合（3-View MS-WBMF）**：融合互补尺度与翻转视图，实现同类 IoU 聚类、ROI 局部像素级加权掩码融合与高分辨率小目标保护，克服经典 WBF 对高分辨新检出小目标的置信度衰减。
- **防泄漏评测与官方 Bug 修复**：严格划分 809 张开发集（消融与 P80 阈值锁定）与 4,000 张独立测试集；定位修复 `lvis==0.5.3` 分割评测误用检测框面积的 Bug，实现 4 线程无损批量 RLE 编码与 RTX 4050 测速基准。
- **量化成果**：4,000 张独立测试集上，`YOLOE-26s` Box AP **16.16 → 23.43（+7.27）**、Mask AP **+6.32**，开发集锁定 P80 约束下高质量自动标注量由 5.48 万增至 **9.45 万（+72.4%，实测精度 79.29%）**；`YOLOE-26n` Box AP **+5.81**（罕见类 APr **+6.54**）。

### 2. 🚁 [Quadrotor-3D-PnC：四旋翼无人机三维路径规划、轨迹优化与延迟补偿 SO(3) 控制](https://github.com/lichh666/quadrotor-3d-pnc)

[![CI](https://github.com/lichh666/quadrotor-3d-pnc/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/quadrotor-3d-pnc/actions/workflows/ci.yml)
`C++17` · `ROS` · `Eigen3` · `PCL` · `Python` · `CMake`

- **前端三维规划与平滑**：在 26 邻域膨胀三维栅格实现精确 3D Octile A\* 搜索，结合带转折惩罚的动态规划可视性路径抽稀与 6 轮逐轴折角平滑，压缩冗余航点并保持安全净空。
- **后端轨迹优化与安全状态机**：构建带速度/加速度约束的五阶多项式 QP 与 B-Spline 轨迹优化，结合 Bernstein 凸包连续安全校验与 ROS 任务状态机，支持碰撞触发自动重规划。
- **延迟补偿 SO(3) 几何控制**：建立 6-DoF 刚体动力学与串级 SO(3) 几何控制器，针对电机一阶惯性（`τ = 1/30 s`）设计 **5 帧历史指令预测延迟补偿**与转速限幅回写，封装为独立 C++17 Header-only 库与纯 Python 闭环仿真套件。
- **量化成果**：M1–M5 五张三维障碍地图 100 Hz ROS 闭环仿真 **100% 无碰撞通过**，到达用时 **6.10–7.79 s（均值 6.982 s）**，全图位置跟踪 RMSE 达 **0.169–0.223 mm（均值 0.192 mm）**，速度 RMSE `0.0032 m/s`。

### 3. 🧱 [Raft-Sharded-KV：基于 Raft 的高可用分片式分布式键值存储系统](https://github.com/lichh666/raft-sharded-kv)

[![CI](https://github.com/lichh666/raft-sharded-kv/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/raft-sharded-kv/actions/workflows/ci.yml)
`Go` · `Raft` · `RPC` · `Sharding` · `Porcupine`

- **四层分布式存储架构**：基于 Go 从零实现容错 MapReduce、Raft 共识层（选主、冲突任期快速回退、持久化与 `InstallSnapshot` 日志压缩）、单组线性一致 KV，以及由 `ShardCtrler` 与多副本组 `ShardKV` 组成的分片存储集群。
- **在线动态迁片与强一致性**：`ShardCtrler` 实现确定性最小迁移均衡算法；`ShardKV` 通过配置版本号与分片级状态机支持**部分交接并发服务（Partial Handoff）**、去重表随分片原子迁移和旧分片异步 GC，抵御网络分区与重复写。
- **高并发写入优化**：改造 `Raft.Start()` 持久化后立即触发事件驱动异步复制，结合锁外按源组并行拉片与客户端 Leader 缓存，消除周期等待延迟并严格维持 Raft 多数派提交语义。
- **量化验证**：10 并发客户端写吞吐由 **7,310 提升至 13,617 ops/s（+86.3%）**；13 项 ShardKV 严苛测试连续 3 轮 **39/39 通过**（含 GC ≤ 117 KB 与部分迁移挑战）、25 项 Raft 回归测试全绿，`go test -race` **0 数据竞态**。

---

## 其他开源项目与工程实践

| 项目 / 方向 | 简介与成果 |
| :--- | :--- |
| ⚡ **[Daily Tech Brief](https://github.com/lichh666/daily-tech-brief)** · [在线演示](https://lichh666.github.io/daily-tech-brief/) [![CI](https://github.com/lichh666/daily-tech-brief/actions/workflows/ci.yml/badge.svg)](https://github.com/lichh666/daily-tech-brief/actions/workflows/ci.yml) | `< 50 MB` 内存轻量级每日科技早报管线：聚合 GitHub Trending 与 Hacker News，接入 xAI Grok Responses API 与 Gemini 自动容灾，支持中英双语摘要、GitHub Actions 定时构建与 GitHub Pages 自动发布。 |
| 🔬 **[Helix Artifact Reproduction](https://github.com/lichh666/helix-reproduction)** | *Helix (ASPLOS 2025)* 异构 GPU 大模型推理仿真复现，记录完整调试排障日志、求解器轨迹分析及本地运行与上游数据的严格边界。 |
| 🖼️ **[PyTorch Image Classification Benchmark](https://github.com/lichh666/pytorch-image-classification-benchmark)** | Imagewoof2-160 11 组受控对比（MyNet / ResNet18 / VGG16），分层划分、验证集选型与 43,219 条预测记录独立复算（测试准确率 76.10%）。 |
| 📊 **[NumPy BP Churn Prediction](https://github.com/lichh666/numpy-bp-churn-prediction)** | 纯 NumPy 向量化手写反向传播与 5 种优化器，带验证集选型与混淆矩阵分析（测试准确率 94.00%，F1 76.47%）。 |
| 🤖 **机器人仿真与嵌入式实机** | 完成 KUKA youBot 移动机械臂 9-DoF 旋量建模与 CoppeliaSim ODE 闭环抓取（落点误差 0.35 mm）；具备 Turtlebot2 ROS 导航、树莓派麦轮视觉追踪及 TI F28335 DSP 电机实验箱调试经验。 |

---

## 教育背景与竞赛荣誉

- **中山大学（Sun Yat-sen University）** · 智能工程学院 · 智能科学与技术（本科） · *2024.09 – 2028.06（预计）*
  - **核心课程**：分布式系统、计算机视觉、深度学习、移动机器人规划与控制、数据结构与算法、现代控制理论、自动控制原理
- **竞赛荣誉**：
  - 🏆 **第十五届中国机器人及人工智能大赛（百度 Apollo 自动驾驶赛项）全国三等奖、广东赛区二等奖** — 担任队长，统筹项目进度与分工，主导核心模块开发、联调与问题定位。
  - 📐 参与全国大学生数学建模竞赛、亚太杯（APMCM）数学建模竞赛。

---

## 专业技能

| 领域 | 常用技术与工具 |
| :--- | :--- |
| **编程语言** | `Python` · `Go` · `C++17` · `MATLAB / Simulink` · `Bash / PowerShell` |
| **AI 与计算机视觉** | `PyTorch` · `Ultralytics YOLOE` · `OpenCV` · `NumPy` · `Pandas` · `Matplotlib` · `LVIS / COCO 评测与消融分析` |
| **机器人规划与控制** | `ROS` · `Eigen3` · `CMake` · `3D A*` · `多项式 QP` · `SO(3) 几何控制` · `CoppeliaSim` |
| **后端与工程工具** | `Raft 共识与分片存储` · `Go 并发与 -race 排查` · `Linux / WSL` · `Git / GitHub` · `GitHub Actions CI` |

---

## 技术笔记与基础设施指南

- 🖥️ **[基于低配 VPS 自建零月费、超低延迟平板远程控制方案](./docs/self-hosted-remote-desktop-guide.md)** — 在 800 MB 内存 Debian 12 VPS 上无 Docker 搭建 `Apollo (NVENC 10-bit HEVC + SudoVDA 虚拟显示器) + Artemis + EasyTier`（实测 28 ms P2P 直连、原生 7:5 无黑边、断开自动恢复物理屏）与 `RustDesk` 双通道容灾完整排查记录。
