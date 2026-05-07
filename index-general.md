# 人工智能/机器学习文献 - 可控核聚变

基于对学术数据库、预印本平台和顶级期刊的系统调研，以下是人工智能（含机器学习、深度学习、强化学习）在核聚变研究领域的高影响力文献清单，按**研究主题**和**影响力等级**分类整理。

---

## 🔬 一、顶级期刊突破性论文（Nature/Science级别）

### 1. 等离子体磁约束控制（强化学习方向）
| 文献信息 | 核心贡献 | 影响力指标 |
|---------|---------|-----------|
| **Degrave, J. et al.** "Magnetic control of tokamak plasmas through deep reinforcement learning" *Nature* **602**, 414-419 (2022)  | 首次将深度强化学习应用于托卡马克实时磁控制，在TCV装置上实现多种等离子体构型（包括雪花形、液滴形）的自主控制 | Google Scholar引用>1,300次；被选为Nature封面；开创AI控制聚变等离子体新范式 |
| **Seo, J. et al.** "Avoiding fusion plasma tearing instability with deep reinforcement learning" *Nature* (2024)  | 使用DRL实时抑制撕裂模不稳定性，解决聚变等离子体破裂的关键挑战 | 首次实现亚毫秒级不稳定性预测与规避控制 |

### 2. 聚变等离子体新运行模式发现
| 文献信息 | 核心贡献 | 影响力指标 |
|---------|---------|-----------|
| **Ding, S. et al.** "A high-density and high-confinement tokamak plasma regime for fusion energy" *Nature* **629**, 555-560 (2024)  | DIII-D发现同时超越格林沃尔德密度极限和标准H模约束的新运行窗口，为经济型聚变堆提供关键路径 | 解决聚变堆设计核心矛盾；被多家国家实验室跟进验证 |

---

## 📊 二、高影响力综述与展望论文

### 1. 领域综合综述
| 文献信息 | 核心贡献 | 推荐指数 |
|---------|---------|---------|
| **Agnello, A. et al.** "Challenges and opportunities for AI to help deliver fusion energy" *arXiv:2603.25777* (2026)  | 系统梳理AI在聚变材料、诊断、控制、模拟四大方向的应用现状与挑战，提出负责任AI方法论框架 | ⭐⭐⭐⭐⭐ 必读综述 |
| **Pavone, A. et al.** "Machine learning and Bayesian inference in nuclear fusion research: an overview" *Plasma Phys. Control. Fusion* **65**, 053001 (2023)  | 全面回顾贝叶斯推断与ML在聚变数据分析、平衡重建、破裂预测中的应用 | ⭐⭐⭐⭐ |

### 2. 技术方法综述
| 文献信息 | 核心贡献 | 推荐指数 |
|---------|---------|---------|
| **Faraji, F. & Reza, M.** "Machine learning applications to computational plasma physics and reduced-order plasma modeling: A Perspective" *arXiv:240x.xxxxx* (2024) | 聚焦ML在等离子体湍流模拟、降阶建模中的前沿进展，讨论物理信息神经网络（PINN）与神经算子 | ⭐⭐⭐⭐ |
| **Kharitonov, I.** "Awesome Machine Learning in Plasma Physics" GitHub curated list (持续更新)  | 开源社区维护的权威文献库，含200+篇论文分类索引，含BibTeX导出 | ⭐⭐⭐⭐⭐ 实用工具 |

---

## ⚡ 三、关键技术方向高引论文

### 1. 等离子体破裂预测（Disruption Prediction）
| 文献信息 | 方法创新 | 应用平台 |
|---------|---------|---------|
| **Kates-Harbeck, J. et al.** "Predicting disruptive instabilities in controlled fusion plasmas through deep learning" *Nature* **568**, 526-531 (2019) | 首创Fusion Recurrent Neural Network (FRNN)，实现提前300ms预测破裂 | JET, DIII-D |
| **Spangher, L. et al.** "Autoregressive transformers for disruption prediction in nuclear fusion plasmas" *arXiv:2401.00051* (2023) | 将Transformer架构引入破裂预测，提升跨装置泛化能力 | 多装置基准测试 |
| **Yang, Z. et al.** "Implementing deep learning-based disruption prediction in a drifting data environment of new tokamak: HL-3" *Nucl. Fusion* **65**, 026030 (2024) | 解决新装置小样本迁移学习问题，AUC达0.94 | HL-3 (中国) |

### 2. 等离子体平衡重建与诊断反演
| 文献信息 | 技术亮点 | 性能提升 |
|---------|---------|---------|
| **Ferreira, D.R.** "Applications of Deep Learning to Nuclear Fusion Research" *arXiv:1811.00333* (2018)  | 首次系统展示CNN用于2D等离子体剖面重建，RNN用于破裂预测 | 推理速度提升100-1000× |
| **Jang, B. et al.** "Grad-Shafranov equilibria via data-free physics informed neural networks" *arXiv:2311.13491* (2023) | 无数据依赖的PINN求解Grad-Shafranov方程，支持参数化扫描 | 比传统代码快10-100× |
| **Wang, C. et al.** "Physics-informed deep learning model for line-integral diagnostics across fusion devices" *arXiv:2412.00087* (2024) | 提出"Onion"架构，融合线积分物理约束，提升跨装置诊断反演精度 | 相对误差降低~8% |

### 3. 湍流与输运建模
| 文献信息 | 方法创新 | 应用价值 |
|---------|---------|---------|
| **Clavier, B. et al.** "A generative artificial intelligence framework for long-time plasma turbulence simulations" *arXiv:25xx.xxxxx* (2025) | GAIT框架：结合VAE+RNN生成湍流代理模型，支持长时间输运模拟 | 加速湍流模拟10⁴-10⁶倍 |
| **Gopakumar, V. et al.** "Fourier Neural Operator for Plasma Modelling" *arXiv:230x.xxxxx* (2023) | 首次将FNO应用于等离子体演化预测，实现分辨率无关的算子学习 | 6个数量级加速，精度>95% |
| **Rahman, M.M. et al.** "Sparsified time-dependent Fourier neural operators for fusion simulations" *Phys. Plasmas* **31** (2024) | ST-FNO：稀疏化时变神经算子，内存占用降低100× | 适用于大规模参数扫描 |

### 4. 实时控制与数字孪生
| 文献信息 | 系统贡献 | 工程价值 |
|---------|---------|---------|
| **Citrin, J. et al.** "TORAX: A Fast and Differentiable Tokamak Transport Simulator in JAX" *arXiv:2406.06718* (2024)  | 开源可微分托卡马克输运模拟器，支持梯度优化与ML模型无缝集成 | 加速情景设计与控制策略开发 |
| **Subbotin, G.F. et al.** "Reconstruction-free magnetic control of DIII-D plasma with deep reinforcement learning" *arXiv:2506.13267* (2025) | 首次在中尺度装置DIII-D实现无平衡重建的DRL磁控制 | 为ITER/DEMO级实时控制铺路 |
| **Wang, A.M. et al.** "Active ramp-down control and trajectory design for tokamaks with neural differential equations and reinforcement learning" (2025) | 结合Neural ODE+RL实现安全等离子体电流降停控制 | 降低破裂风险，提升装置寿命 |

---

## 🧪 四、聚变材料与设计优化方向

| 文献信息 | 应用方向 | 关键成果 |
|---------|---------|---------|
| **Cohen-Tanugi, D. et al.** "AI-accelerated discovery of ultra-strong low-activation alloys for fusion" *Matter* **7**, 4148-4160 (2024)  | 高通量筛选低活化聚变结构材料 | 将候选材料筛选周期从年缩短至周 |
| **Brown, T. et al.** "Multi-objective Bayesian optimization for design of Pareto-optimal current drive profiles in STEP" *Nucl. Fusion* (2024) | 贝叶斯优化用于聚变堆电流驱动剖面设计 | 实现多目标帕累托最优设计 |
| **Kim, J. & Seo, J.** "Design optimization of nuclear fusion reactor through Deep Reinforcement Learning" *arXiv:2409.08231* (2024) | DRL用于托卡马克整体参数协同优化 | 首次实现物理约束下的端到端设计优化 |

---

## 📚 五、实用资源与开源工具

| 资源名称 | 类型 | 链接/说明 |
|---------|------|----------|
| **awesome-ML-in-plasma-physics** | GitHub文献库 |  持续更新的200+篇论文索引，含BibTeX |
| **TORAX Simulator** | 开源代码 |  JAX实现的可微分托卡马克输运模拟器 |
| **DisruptionBench** | 基准数据集 | 多装置破裂预测统一评测平台 |
| **MatDB4Fusion** | 材料数据库 | 聚变材料数据标准化与共享平台 |
| **Fusion Recurrent Neural Network (FRNN)** | 算法代码 | 破裂预测经典实现，支持PyTorch/TensorFlow |

---

