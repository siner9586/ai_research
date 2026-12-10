---
title: "提升 RAG 检索和知识库问答可靠性、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能"
date: "2026-12-11"
target_date: "2026-12-09"
actual_date: "2026-12-09"
fallback_from: ""
lang: "zh"
slug: "2026-12-11-aligning-denoising-generative-models-with-reinforcement-learning"
summary: "今天主要跟进：提升 RAG 检索和知识库问答可靠性、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "data-engineering", "evaluation", "rag", "robotics", "safety", "speech-audio", "systems", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "rag", "robotics", "safety", "speech-audio", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-11-aligning-denoising-generative-models-with-reinforcement-learning-sources/"
generated_at: "2026-12-10T16:27:52.898090+00:00"
page_type: "brief"
candidate_count: 617
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design", "ClinStab: Stability-Oriented Learning for Medical Time Series via Dual-Stream Alignment", "OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs", "SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment", "PRESAGE: Predictive RErouting for Safe Action GEneration", "AI agents write the fastest GPU molecular dynamics engine"]
featured_paper_urls: ["https://arxiv.org/abs/2612.15018", "https://arxiv.org/abs/2612.14919", "https://arxiv.org/abs/2612.15217", "https://arxiv.org/abs/2612.15066", "https://arxiv.org/abs/2612.14886", "https://arxiv.org/abs/2612.15283"]
featured_paper_titles_zh: ["将去噪生成模型与强化学习相结合，用于基于结构的药物设计", "ClinStab：通过双流对齐实现面向稳定性的医学时间序列学习", "OTKnow：使用大语言模型（LLM）对操作技术设备的闭卷式事实知识进行测评", "SafeGuide：来自 Refusal to Positive Guidance，A Large-Scale Bilingual Dataset 面向 LLM Safety Alignment", "PRESAGE：Predictive RErouting 面向 Safe Action GEneration", "AI 代理编写最快的 GPU 分子动力学引擎"]
---

# 提升 RAG 检索和知识库问答可靠性、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能

## 今天最值得跟进的方向

今天的高分论文主要指向：提升 RAG 检索和知识库问答可靠性、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Aligning Denoising Generative Models with Reinforcement Learning for Structure-based Drug Design (Yizhen Luo, Jiashuo Wang, Suyuan Zhao, Zaiqing Nie)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15018">2612.15018</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15018">PDF</a></p>

中文标题：将去噪生成模型与强化学习相结合，用于基于结构的药物设计

信号显示：去噪生成模型已被证明在基于结构的药物设计（SBDD）中行之有效，但通过梯度引导或直接偏好优化将其与分子性质对齐，通常会受到有偏置的值估计、数据利用效率低下、。关键词：rag、alignment、evaluation、benchmark。代码/数据可用性需查看原文确认。

### 2. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>ClinStab: Stability-Oriented Learning for Medical Time Series via Dual-Stream Alignment (Wenshuo Chen, Haoxuan Xu, Yi Liu, Songning Lai, Ninghui Feng, Jiayu Yang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.14919">2612.14919</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.14919">PDF</a></p>

中文标题：ClinStab：通过双流对齐实现面向稳定性的医学时间序列学习

信号显示：用于医学时间序列的深度模型可以实现出色的基准准确性，但在采集伪影、生理变异性和教师指导的“少数据”训练条件下仍然表现脆弱。关键词：alignment、benchmark、code、dataset。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs (Gary Hahn, Samuel Hildebrand, Patience Yockey, Ethan Holland, Aaron Werth, Raymond Borges Hink, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15217">2612.15217</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15217">PDF</a></p>

中文标题：OTKnow：使用大语言模型（LLM）对操作技术设备的闭卷式事实知识进行测评

信号显示：在基于大语言模型（LLM）的代理能够安全地操作和配置运营技术（OT）设备之前，我们需要仅根据其训练数据来衡量它们对这些设备的基准知识。关键词：agent、rag、retrieval、deployment。代码/数据可用性需查看原文确认。

### 4. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment (Qingyuan Zhong, Zhan Yu, Jing Zhao, Hao Li, Zhe Zhao, Yanlin Wang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15066">2612.15066</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15066">PDF</a></p>

中文标题：SafeGuide：来自 Refusal to Positive Guidance，A Large-Scale Bilingual Dataset 面向 LLM Safety Alignment

信号显示：大语言模型（LLM）的快速发展凸显了确保其安全性的重要性。关键词：rag、alignment、safety、benchmark。代码/数据可用性需查看原文确认。

### 5. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>PRESAGE: Predictive RErouting for Safe Action GEneration (Gabriel Peixoto de Carvalho, Fernanda Miyuki Yamada, Hiroki Takahashi, Tetsuya Sawanobori, Takato Horii)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.14886">2612.14886</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.14886">PDF</a></p>

中文标题：PRESAGE：Predictive RErouting 面向 Safe Action GEneration

信号显示：从扩散规划器到视觉-语言-动作模型，生成式运动策略通过演示学习复杂的操纵行为。关键词：safety、benchmark、vision-language、robot。代码/数据可用性需查看原文确认。

### 6. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>AI agents write the fastest GPU molecular dynamics engine (Gianni De Fabritiis, Stefan Doerr)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.15283">2612.15283</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.15283">PDF</a></p>

中文标题：AI 代理编写最快的 GPU 分子动力学引擎

信号显示：当人工智能编码代理的唯一限制是遵守物理定律时，它们可以编写出比我们所知的最快GPU代码还要快的分子动力学（MD）引擎：从2009年ACEMD代码的源代码开始，多达20个代理的团队并行工作，。关键词：agent、benchmark、code、agents。代码/数据可用性需查看原文确认。

## 其他值得关注
- [FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models](https://arxiv.org/abs/2612.14847)
中文标题：FairACT：Evaluating Demographic Fairness in 视觉-语言-动作模型
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Topology-Aware Hidden-Branch Beliefs and Counterfactual Active Perception for Risk-Constrained UAV Navigation in Dense Forests](https://arxiv.org/abs/2612.14752)
中文标题：用于稠密森林中受风险约束的无人机导航的拓扑感知隐分支信念和反事实主动感知
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Objective vs. Subjective Content Understanding: Quantifying the Gap Between World Knowledge in Foundation Models And User Behavior For Short-Video Engagement Forecast](https://arxiv.org/abs/2612.14174)
中文标题：客观与主观内容理解：量化基础模型中的世界知识与用户行为之间在短视频互动预测方面的差距
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FAIRER: False-Negative Mining with Representation-based Classifiers and Raw-signal Priors for Multi-sensor Time Series Contrastive Learning](https://arxiv.org/abs/2612.15171)
中文标题：FAIRER：使用基于表示的分类器和原始信号先验进行多传感器时间序列对比学习的假阴性挖掘
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Pot of Gold: Efficient and Performant Evolutionary Policy Mixtures for Deep Reinforcement Learning](https://arxiv.org/abs/2612.15047)
中文标题：金罐：用于深度强化学习的高效、高性能进化策略组合
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [AnomCraft: A Data Pipeline and Benchmark for Mask-Free Reference-Guided Anomaly Generation](https://arxiv.org/abs/2612.14961)
中文标题：AnomCraft：A Data Pipeline 与 基准 面向 Mask-Free Reference-Guided Anomaly Generation
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents](https://arxiv.org/abs/2612.14598)
中文标题：VistaSpec：防止长时程多模态代理中推测性解码的性能下降
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Uni-Nutri: A Unified Framework for Food Nutrition Estimation with Arbitrary RGB-Anchored Modality Combinations](https://arxiv.org/abs/2612.14380)
中文标题：Uni-Nutri：一种用于食物营养估算的统一框架，具有任意 RGB 锚定模态组合
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening](https://arxiv.org/abs/2612.14232)
中文标题：DiGAConv：Diffusion-driven Guidance-modulated Adaptive Convolution 面向 Pansharpening
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [A Multifaceted Evaluation Protocol for Training-Free Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.14218)
中文标题：用于无训练开放词汇分词的多方面评估协议
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [What Are Twenty Balanced Labels per Class Worth in Long-Tailed Recognition?](https://arxiv.org/abs/2612.15422)
中文标题：在长尾识别中，每个类别 20 个平衡标签的价值是多少？
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](https://arxiv.org/abs/2612.15368)
中文标题：HyperLean：Learning to Extract 与 Compose 来自 Multi-Corpus Lean 4 Proof Hypergraphs
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration](https://arxiv.org/abs/2612.15315)
中文标题：MoLaW：用于一体化视频修复的运动对齐拉普拉斯极点记忆与小波细化
关注理由：涉及视频生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [ManiDF: A Manifold Distortion Field for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.15218)
中文标题：ManiDF：A Manifold Distortion Field 面向 Irregular Multivariate Time Series Forecasting
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CHORD: Class-Aware Cohort Alignment for Out-of-Distribution Detection in Digital Pathology](https://arxiv.org/abs/2612.15104)
中文标题：CHORD：Class-Aware Cohort Alignment 面向 Out-of-Distribution Detection in Digital Pathology
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [LoopDAS: Delta-Guided Activation Sparsity for Efficient Inference in Looped Language Models](https://arxiv.org/abs/2612.15005)
中文标题：LoopDAS：Delta-Guided Activation Sparsity 面向 Efficient Inference in Looped Language Models
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Mid-Layer Speech Alignment: From 2.4-Second Closed-Form Ridge to Local Full-Duplex Tool-Using Voice Agents](https://arxiv.org/abs/2612.14970)
中文标题：中层语音对齐：从 2.4 秒闭合形式脊线到本地全双工工具使用型语音代理
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Preserving Developer Intent in AI-Assisted Software Engineering: A Vision and a Research Roadmap](https://arxiv.org/abs/2612.14807)
中文标题：Preserving Developer Intent in AI-Assisted Software Engineering：A Vision 与 a Research Roadmap
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models](https://arxiv.org/abs/2612.14563)
中文标题：LoST：Localized Sparse Fine-Tuning 面向 Large-Scale Pre-Trained Models
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification](https://arxiv.org/abs/2612.14537)
中文标题：超越幻觉式引用：用于断言验证的 RAG 和代理方法基准
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
