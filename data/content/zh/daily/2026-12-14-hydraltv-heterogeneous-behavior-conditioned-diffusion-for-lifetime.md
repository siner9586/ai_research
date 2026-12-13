---
title: "让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性"
date: "2026-12-14"
target_date: "2026-12-12"
actual_date: "2026-12-10"
fallback_from: "2026-12-12"
lang: "zh"
slug: "2026-12-14-hydraltv-heterogeneous-behavior-conditioned-diffusion-for-lifetime"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-14-hydraltv-heterogeneous-behavior-conditioned-diffusion-for-lifetime-sources/"
generated_at: "2026-12-13T17:24:29.515556+00:00"
page_type: "brief"
candidate_count: 587
featured_count: 6
mentions_count: 20
featured_paper_titles: ["HydraLTV: Heterogeneous Behavior-Conditioned Diffusion for Lifetime Value Prediction in Ride-Hailing Platforms", "Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning", "VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising", "Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models", "From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation", "DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering"]
featured_paper_urls: ["https://arxiv.org/abs/2612.16191", "https://arxiv.org/abs/2612.16144", "https://arxiv.org/abs/2612.16073", "https://arxiv.org/abs/2612.15996", "https://arxiv.org/abs/2612.15929", "https://arxiv.org/abs/2612.17331"]
featured_paper_titles_zh: ["HydraLTV：Heterogeneous Behavior-Conditioned Diffusion 面向 Lifetime Value Prediction in Ride-Hailing 平台s", "Film2World：Reconstructing Worlds 来自 Edited Films through Semantic 与 Geometric Reasoning", "VISTA：Variance-Stabilized Test-Time Adaptation 面向 Real-World Raw Image Denoising", "Edge-Expert VLA：Efficient Multi-View Integration 面向 视觉-语言-动作模型", "从稳定语义到精细信号：用于可扩展、稳健和可预测推荐的分层语义残差学习", "DexReach：采用GPU加速、任务驱动的全手抓握和接触感知运动生成，并具备在线安全过滤功能"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>HydraLTV: Heterogeneous Behavior-Conditioned Diffusion for Lifetime Value Prediction in Ride-Hailing Platforms (Chenyu Lu, Zhihui Li, Song Zhang, Liqiang Dong, Yingbing Wu, Ningning Ding)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.16191">2612.16191</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.16191">PDF</a></p>

中文标题：HydraLTV：Heterogeneous Behavior-Conditioned Diffusion 面向 Lifetime Value Prediction in Ride-Hailing 平台s

信号显示：在多个时间范围内预测客户终身价值 (LTV) 对于优化长期用户参与度和营销策略至关重要。关键词：rag、alignment、evaluation、code。代码/数据可用性需查看原文确认。

### 2. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning (Yijiang Liu, Jie Fan, Takehiko Nagakura)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.16144">2612.16144</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.16144">PDF</a></p>

中文标题：Film2World：Reconstructing Worlds 来自 Edited Films through Semantic 与 Geometric Reasoning

信号显示：电影剪辑会打断连续的摄像机运动、视觉重叠和完整的场景覆盖，从而使传统的 3D 重建变得困难。关键词：rag、inference、serving、alignment。代码/数据可用性需查看原文确认。

### 3. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising (Mila Xu, Xiaotong Luo, Yuan Gao, Xin Jin, Wenjun Zeng)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.16073">2612.16073</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.16073">PDF</a></p>

中文标题：VISTA：Variance-Stabilized Test-Time Adaptation 面向 Real-World Raw Image Denoising

信号显示：由于存在与相机相关的和空间上变化的传感器噪声，现实世界中的原始图像去噪具有挑战性。关键词：rag、inference、benchmark、code。代码/数据可用性需查看原文确认。

### 4. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models (Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh, Gianmarco Ottavi, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15996">2612.15996</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15996">PDF</a></p>

中文标题：Edge-Expert VLA：Efficient Multi-View Integration 面向 视觉-语言-动作模型

信号显示：视觉-语言-动作（VLA）模型受益于互补的摄像头视图，这些视图可以减少遮挡和有限的视野，从而改善机器人的操作。关键词：rag、inference、latency、benchmark。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation (Yue Zhang, Jingyi Guan, Fei Jia, Hangjun Xu, Yucheng Liu, Vinodh Kumar Sunkara, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15929">2612.15929</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15929">PDF</a></p>

中文标题：从稳定语义到精细信号：用于可扩展、稳健和可预测推荐的分层语义残差学习

信号显示：工业规模的推荐系统通常采用多阶段排序架构，从粗略检索逐步发展到精细评分。关键词：rag、retrieval、latency、corpus。代码/数据可用性需查看原文确认。

### 6. 评测视频生成的时间一致性和运动真实感

<p class="paper-meta-line"><span>DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering (Clinton Enwerem, John S. Baras, Calin Belta)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17331">2612.17331</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17331">PDF</a></p>

中文标题：DexReach：采用GPU加速、任务驱动的全手抓握和接触感知运动生成，并具备在线安全过滤功能

信号显示：任务驱动的多指操纵要求在达到姿态时，接触点在摩擦锥和用力范围内保持规定的任务力矩，同时实现无碰撞抓取、途经点运送、放置于容器、释放和撤回。关键词：safety、robot、manipulation、robotics。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse](https://arxiv.org/abs/2612.17322)
中文标题：自动化仓库中多机器人协作的多目标布局优化
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](https://arxiv.org/abs/2612.17284)
中文标题：视频和世界模型应该理解时间箭头，但却可以偷偷地用压缩伪影作弊
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [FACT: Curating Learned Dynamics for MPPI When Most Logs Are Wrong](https://arxiv.org/abs/2612.17272)
中文标题：FACT：Curating Learned Dynamics 面向 MPPI When Most Logs Are Wrong
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241)
中文标题：FM-Pochi-32B：超越开放权重，借助完全开放的 IMO 获奖者大语言模型研究涌现的数学推理能力
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Weight Space Misfolding](https://arxiv.org/abs/2612.17230)
中文标题：重量空间折叠不当
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [The Vase Test: When Honest Work Fails the Check in Robot-Use Agents](https://arxiv.org/abs/2612.17223)
中文标题：花瓶测试：当诚实工作在机器人使用代理中通不过检查时
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate](https://arxiv.org/abs/2612.17122)
中文标题：当客服代表的回复决定后续走向时：部署 AI 团队成员的安全问题
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework](https://arxiv.org/abs/2612.17114)
中文标题：解耦型深度伪造源头验证：统一建模与双曲嵌入框架
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Exact Quadratic Functional Boosting for IQP Circuit Born Machines](https://arxiv.org/abs/2612.17060)
中文标题：Exact Quadratic Functional Boosting 面向 IQP Circuit Born Machines
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11](https://arxiv.org/abs/2612.17029)
中文标题：LLM-Human Agreement in AES：A Meta-Analysis of Studies 使用 TOEFL11
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024)
中文标题：DoS-VLA：Distilling Optimized Safety Policies into 视觉-语言-动作模型
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance](https://arxiv.org/abs/2612.17010)
中文标题：CoACT：基于接触的人-场景交互合成，带代理引导
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Budgeted Memory Updates and Selective High-Resolution Refinement for Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.16943)
中文标题：用于小样本工业异常检测的预算内存更新和有选择的高分辨率细化
关注理由：涉及视觉与图像生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913)
中文标题：SculptGS：将高斯场景编辑塑造成精细网格
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [The Optimal $T^{-4}$ Rate for Linear-Oracle Optimization over Strongly Convex Sets](https://arxiv.org/abs/2612.16902)
中文标题：Optimal $T^{-4}$ Rate 面向 Linear-Oracle Optimization over Strongly Convex Sets
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors](https://arxiv.org/abs/2612.16873)
中文标题：在二元头单阶段检测器中保留开放词汇语义
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires](https://arxiv.org/abs/2612.16773)
中文标题：CogScheduler：Agentic LLM-in-the-Loop Multi-UAV Scheduling 面向 Critical Infrastructure Protection in Wildfires
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model](https://arxiv.org/abs/2612.16740)
中文标题：MEDA：Medical-Oriented Activation Editing 面向 Hallucination Mitigation in Medical Large Vision-Language Model
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction](https://arxiv.org/abs/2612.16728)
中文标题：Mitigating Feature Suppression in JEPA through Temporal Discrimination 与 Difficulty Prediction
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Adaptive Fusion of Fuzzy and Crisp Regimes for Renewable-Energy Forecasting: A Neutrosophic Random Forest Framework](https://arxiv.org/abs/2612.16700)
中文标题：用于可再生能源预测的模糊与确定性机制的自适应融合：中性随机森林框架
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
