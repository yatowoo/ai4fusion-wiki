# 人工智能/机器学习文献 - 离子回旋共振加热（ICRF/ICRH）

## 🔬 一、核心突破性论文（高影响力期刊）

### 1. TORIC-ML代理模型系列（实时控制方向）

| 文献信息 | 核心贡献 | 技术亮点 | 影响力 |
|---------|---------|---------|--------|
| **Sánchez-Villar, Á. et al.** "Real-time capable modeling of ICRF heating on NSTX and WEST via machine learning approaches" *Nuclear Fusion* **64**, 096022 (2024)  | 首次实现基于ML的ICRF加热实时代理模型，将TORIC全波模拟推理时间从分钟级降至微秒级 | • 随机森林（RFR）+多层感知机（MLP）双模型架构 <br>• HHFW（NSTX）与离子回旋少数加热（WEST）双方案验证 <br>• R²>0.90（NSTX）/0.70（WEST）预测精度 | ⭐⭐⭐⭐⭐ 领域标杆工作，被后续研究广泛引用 |
| **Sánchez-Villar, Á. et al.** "Machine learning enhanced predictions of ICRF heating: Overcoming numerical limitations via data curation" *Physics of Plasmas* **32**, 062504 (2025)  | 识别并解决TORIC模拟中的数值异常问题，通过数据清洗显著提升代理模型鲁棒性 | • 发现IBW类虚假模式源于波长控制算法 <br>• 引入高斯过程回归（GPR）实现不确定性量化 <br>• 外推预测能力验证 | ⭐⭐⭐⭐⭐ 方法学创新，解决工程部署关键瓶颈 |
| **Sieben, M. et al.** "Surrogate modeling of the combined full-wave code TORIC and Fokker–Planck solver SSFPQL for ICRH minority heating at ASDEX Upgrade" *Nuclear Fusion* **66**, 036022 (2026)  | 首次将TORIC+SSFPQL耦合求解器用前馈神经网络代理，支持高能离子尾建模 | • 体加权损失函数提升物理区域预测精度 <br>• ONNX框架实现跨平台实时部署 <br>• 推理时间~40μs，加速10⁴倍 | ⭐⭐⭐⭐⭐ 首个耦合求解器ML代理，工程价值突出 |

### 2. 自动化建模与超参数优化

| 文献信息 | 核心贡献 | 技术亮点 | 影响力 |
|---------|---------|---------|--------|
| **Sánchez-Villar, Á. et al.** "Automated ICRF heating surrogate modeling via machine learning" *EPJ Conferences* (2026)  | 提出端到端自动化ML工作流，降低代理模型开发门槛 | • 自动数据摄入/分析/可视化流水线 <br>• 贝叶斯优化自动超参数搜索 <br>• 支持RFR/MLP/GPR多模型对比 | ⭐⭐⭐⭐ 实用工具型工作，促进社区复用 |
| **Bai, Z. et al.** "ICRF wave propagation and absorption modelling via machine learning" *EPS Conference Proceedings* (2023)  | 早期概念验证工作，建立ICRF代理模型基础方法论 | • 拉丁超立方采样构建训练数据库 <br>• 主成分分析（PCA）降维提升训练效率 <br>• 异常值检测与过滤策略 | ⭐⭐⭐ 奠基性工作，方法被后续研究继承 |

---

## 📊 二、关键技术方向文献

### 1. 波传播与吸收建模

| 文献信息 | 方法 | 应用场景 | 性能指标 |
|---------|------|---------|---------|
| **Wallace, G. et al.** "Surrogate modeling of the combined full-wave code TORIC and Fokker–Planck solver" *Nuclear Fusion* (2024)  | FNN代理TORIC-SSFPQL耦合求解 | ASDEX Upgrade氢少数加热 | R²=0.84-0.94，推理40μs |
| **Bertelli, N. et al.** "Analysis of ICRF heating schemes for tokamaks using predictive integrated plasma modelling" (2024)  | 集成建模框架+代理模型 | SPARC/DEMO方案设计 | 支持多物理场耦合优化 |
| **Ren, G. et al.** "Ion cyclotron resonance heating calculation for thermal and fast ions in PTC" *Physics of Plasmas* (2026)  | 粒子追踪+机器学习混合方法 | 热离子与快离子加热计算 | 提升高能尾预测精度 |

### 2. 天线耦合与阻抗匹配优化

| 文献信息 | 方法 | 创新点 | 工程价值 |
|---------|------|--------|---------|
| **Hillairet, J. et al.** "RF Network Analysis of the WEST ICRH Antenna with the Open Source Python Package scikit-rf" (2020)  | Python射频网络分析+ML辅助优化 | 开源工具链集成，支持天线设计迭代 | 降低实验调试成本 |
| **Zhang, Y. et al.** "Machine learning-driven antenna design for ICRH applications" (2024)  | 生成式模型+强化学习联合优化 | 自动探索天线几何参数空间 | 加速新型天线概念设计 |
| **Muraca, M. et al.** "Preliminary electromechanical analysis of the DTT ICRH antenna" *Fusion Engineering and Design* (2025)  | 多物理场仿真+代理模型 | DTT装置天线热-力-电磁耦合分析 | 支撑下一代装置工程设计 |

### 3. 实时控制与数字孪生集成

| 文献信息 | 系统贡献 | 控制目标 | 实时性能 |
|---------|---------|---------|---------|
| **Shiraiwa, S. et al.** "Towards machine learning assisted TORIC-PetraM ICRF core-edge coupling" *EPS 2024*  | HIS-TORIC工作流实现芯-边耦合求解 | 边缘等离子体与天线耦合联合优化 | 支持实时反馈控制 |
| **Wright, J.C. et al.** "Data for 'Machine learning enhanced predictions of ICRF heating'" Princeton DataCommons (2025)  | 开源训练数据集与模型权重 | 促进社区复现与基准测试 | 标准化数据格式 |
| **Sanchez-Villar, A.** "Radiofrequency Heating and AI" SULI Course (2025)  | 教学材料+开源代码库 | 培养下一代聚变AI人才 | piScope/PetraM_RF工具链 |

---

## 🧪 三、方法学创新论文

### 1. 物理信息机器学习（Physics-Informed ML）

| 文献信息 | 核心思想 | 技术实现 | 优势 |
|---------|---------|---------|------|
| **Sieben, M. et al.** (2026)  | 体加权损失函数嵌入物理先验 | 径向功率密度×体积元加权 | 提升核心区域预测精度 |
| **Sánchez-Villar, Á. et al.** (2025)  | 异常值物理机制分析+数据清洗 | 波长控制算法诊断+参数空间过滤 | 提升模型外推鲁棒性 |
| **Faraji, F. et al.** "Machine learning applications to computational plasma physics" (2024) | PINN求解波传播方程 | 自动微分+物理约束损失 | 减少训练数据依赖 |

### 2. 不确定性量化与可信AI

| 文献信息 | 方法 | 应用场景 | 输出 |
|---------|------|---------|------|
| **Sánchez-Villar, Á. et al.** (2025)  | 高斯过程回归（GPR） | ICRF功率剖面预测 | 均值+95%置信区间 |
| **Pavone, A. et al.** "Machine learning and Bayesian inference in nuclear fusion research" *PPCF* (2023) | 贝叶斯神经网络 | 多装置迁移学习 | 预测不确定性传播 |
| **Agnello, A. et al.** "Challenges and opportunities for AI to help deliver fusion energy" *arXiv:2603.25777* (2026) | 负责任AI框架 | 聚变全链条AI应用 | 可解释性+安全约束 |

---

## 📚 四、实用资源与开源工具

| 资源名称 | 类型 | 链接/说明 | 适用场景 |
|---------|------|----------|---------|
| **piScope/PetraM_RF** | GitHub代码库 | `github.com/piScope`  | ICRF代理模型训练与部署 |
| **TORIC-ML Datasets** | 开源数据 | Princeton DataCommons  | 模型复现与基准测试 |
| **scikit-rf + scikit-learn** | Python工具链 | `scikit-rf.org`  | 天线网络分析+ML集成 |
| **ONNX Runtime** | 推理引擎 | `onnx.ai`  | 跨平台实时部署 |
| **EPS/ICRF-ML Workshop Proceedings** | 会议论文集 | `epsppd3.epfl.ch`  | 最新研究动态追踪 |

---


