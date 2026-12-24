---
title: "让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2026-12-25"
target_date: "2026-12-23"
actual_date: "2026-12-23"
fallback_from: ""
lang: "zh"
slug: "2026-12-25-structure-preserving-graph-neural-operators-for-dynamic"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "evaluation", "multimodal", "rag", "safety", "speech-audio", "training"]
topics: ["agents", "code", "evaluation", "multimodal", "rag", "safety", "speech-audio", "training"]
sources_page: "/zh/daily/2026-12-25-structure-preserving-graph-neural-operators-for-dynamic-sources/"
generated_at: "2026-12-24T16:15:28.542839+00:00"
page_type: "brief"
candidate_count: 592
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Structure-Preserving Graph Neural Operators for Dynamic State Estimation and Rare-Event Stability Assessment Under Heavy-Tailed Disturbances", "LatentRisk-JA: A Psychiatrist-Reviewed Japanese Benchmark for Evaluating LLM Response Safety under Culturally Latent Mental Health Risk", "NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents", "CAMSPER: a governed agentic AI platform for data-intensive science", "Coding Agents Can Write Code. Can They Delete It?", "Safety Is Discernment, Not Refusal: Teaching Large Reasoning Models to Judge Before They Act"]
featured_paper_urls: ["https://arxiv.org/abs/2612.38786", "https://arxiv.org/abs/2612.38683", "https://arxiv.org/abs/2612.39541", "https://arxiv.org/abs/2612.39236", "https://arxiv.org/abs/2612.39207", "https://arxiv.org/abs/2612.38635"]
featured_paper_titles_zh: ["用于动态状态估计和重尾扰动下罕见事件稳定性评估的结构保持图神经网络算子", "LatentRisk-JA：A Psychiatrist-Reviewed Japanese 基准 面向 Evaluating LLM Response Safety under Culturally Latent Mental Health Risk", "NextDuplex：A Three-Tier 基准 面向 Real-World Chinese Contact-Center Voice Agents", "CAMSPER：a governed agentic AI 平台 面向 data-intensive science", "编码代理可以编写代码。它们能删除代码吗？", "安全在于明辨，而非拒绝：教导大型推理模型在行动前先做出判断"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Structure-Preserving Graph Neural Operators for Dynamic State Estimation and Rare-Event Stability Assessment Under Heavy-Tailed Disturbances (Huy Hoang Le, Guang Lin, Kim-Anh Nguyen)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.38786">2612.38786</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.38786">PDF</a></p>

中文标题：用于动态状态估计和重尾扰动下罕见事件稳定性评估的结构保持图神经网络算子

信号显示：重尾扰动和稀疏同步矢量测量使动态状态估计和短时域稳定性评估变得复杂。关键词：rag、inference、serving、evaluation。代码/数据可用性需查看原文确认。

### 2. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>LatentRisk-JA: A Psychiatrist-Reviewed Japanese Benchmark for Evaluating LLM Response Safety under Culturally Latent Mental Health Risk (Hiroki Arashi, Shohei Hisada, Keisuke Orimo, Mitsuhisa Ota, Masahiro Kazama, Kenji Igarashi, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.38683">2612.38683</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.38683">PDF</a></p>

中文标题：LatentRisk-JA：A Psychiatrist-Reviewed Japanese 基准 面向 Evaluating LLM Response Safety under Culturally Latent Mental Health Risk

信号显示：经历心理困扰的人往往会低估自己的处境，通过自我贬低来描述困难，比如“我只是太软弱了”。如果对话系统照单全收这种轻描淡写，就可能忽视风险，并强化这样的信念：。关键词：safety、benchmark、code、eval。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents (NextDuplex Team, Zheqian Chen, Jiaqiang Hong, Zhicheng Huang, Xinghua Jiang, Yuanyang Jin, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.39541">2612.39541</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.39541">PDF</a></p>

中文标题：NextDuplex：A Three-Tier 基准 面向 Real-World Chinese Contact-Center Voice Agents

信号显示：电话客服代表通过窄带信道开展工作，其中存在背景旁观者言语、中途停顿、轮流发言重叠以及严格的实时延迟预算。关键词：agent、retrieval、latency、safety。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>CAMSPER: a governed agentic AI platform for data-intensive science (A. Molaeinezhad, M. Riello, N. A. Walton, R. Daniels, F. De Angeli, E. A. González-Solares, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.39236">2612.39236</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.39236">PDF</a></p>

中文标题：CAMSPER：a governed agentic AI 平台 面向 data-intensive science

信号显示：我们隆重推出 CAMSPER，即剑桥科学探索与研究平台，这是一个受监管的智能体人工智能平台，用于数据密集型科学研究。关键词：agent、deployment、evaluation、code。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Coding Agents Can Write Code. Can They Delete It? (Bowen Qin, Yi Xie)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.39207">2612.39207</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.39207">PDF</a></p>

中文标题：编码代理可以编写代码。它们能删除代码吗？

信号显示：编码代理编写代码的能力越来越强。关键词：agent、safety、benchmark、code。代码/数据可用性需查看原文确认。

### 6. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Safety Is Discernment, Not Refusal: Teaching Large Reasoning Models to Judge Before They Act (Junyi Shu, Chenrui Wang, Jiayuan Ma, Yuqi Lu, Yongheng Liu, Jing Li)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.38635">2612.38635</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.38635">PDF</a></p>

中文标题：安全在于明辨，而非拒绝：教导大型推理模型在行动前先做出判断

信号显示：经过对齐的大型推理模型在有害基准上实现了高安全性，但却过度拒绝敏感的良性请求。关键词：rag、inference、serving、safety。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Rethinking EEG-to-Image Decoding: From Fine-Grained Temporal Encoding to Hierarchy-Consistent Design](https://arxiv.org/abs/2612.39051)
中文标题：Rethinking EEG-to-Image Decoding：来自 Fine-Grained Temporal Encoding to Hierarchy-Consistent Design
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337)
中文标题：KDA：内核设计代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation](https://arxiv.org/abs/2612.38114)
中文标题：稳健的因果“先预测后优化”方法：将电子商务中的短期和长期指标联系起来，以实现成本敏感型曝光分配
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SPAR: Learning VLM Risk from Structured Peer Agreement](https://arxiv.org/abs/2612.39637)
中文标题：SPAR：Learning VLM Risk 来自 Structured Peer Agreement
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset](https://arxiv.org/abs/2612.39286)
中文标题：运动等变伪视频增强：从单个静态息肉数据集进行视频风格泛化
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Interior Meta-Solvers Break an Exponential Double Oracle Barrier](https://arxiv.org/abs/2612.39194)
中文标题：内部元求解器突破了指数级双重预言机障碍
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [ComAgent3D: An Agentic System for Point Cloud Completion in the Wild](https://arxiv.org/abs/2612.38553)
中文标题：ComAgent3D：用于在真实场景中完成点云的智能体系统
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [AR-ReasonSeg: Reasoning over Anatomical Relations for Joint Segmentation of Lesions and Associated Structures](https://arxiv.org/abs/2612.38173)
中文标题：AR-ReasonSeg：Reasoning over Anatomical Relations 面向 Joint Segmentation of Lesions 与 Associated Structures
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains](https://arxiv.org/abs/2612.39507)
中文标题：古德哈特幻象：前沿基准如何扭曲排名并夸大优化收益
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [From Static Compression to Query-Adaptive Representation for Efficient Visual Document Retrieval](https://arxiv.org/abs/2612.39255)
中文标题：从静态压缩到查询自适应表示，实现高效的视觉文档检索
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Fusion of Molecular Experts: Large Language Models for Multi-Objective Photoswitch Design](https://arxiv.org/abs/2612.39015)
中文标题：分子专家的融合：用于多目标光控开关设计的大型语言模型
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure Representation, Supporting-Evidence Retrieval, and Answer Generation](https://arxiv.org/abs/2612.38955)
中文标题：DocLayout-MM-RAG Bench：A Provenance-Linked 基准 面向 Document-Structure Representation，Supporting-Evidence Retrieval，与 Answer Generation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Profiling Batch-1 Serving for a Frozen 552B Sparse MoE: Bandwidth Walls, Routed-Expert Orthogonality, and Geometry-Aware Approximations](https://arxiv.org/abs/2612.38926)
中文标题：Profiling Batch-1 Serving 面向 a Frozen 552B Sparse MoE：Bandwidth Walls，Routed-Expert Orthogonality，与 Geometry-Aware Approximations
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860)
中文标题：逆合成的苦涩教训：最小化代理外壳与专用大语言模型（LLM）框架
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Beyond Local Positives: LLM-Verified Diverse Positive Mining for Generalized Category Discovery](https://arxiv.org/abs/2612.38681)
中文标题：超越局部正样本：通过 LLM 验证的多样化正样本挖掘，实现泛化类别发现
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Repair Inference after Representation-Alignment Failure](https://arxiv.org/abs/2612.38591)
中文标题：在表示对齐失败后修复推理
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [ReSpecMo: Retrieval Spec-Motion guided for Piano Hand Motion Generation](https://arxiv.org/abs/2612.38242)
中文标题：ReSpecMo：Retrieval Spec-Motion guided 面向 Piano Hand Motion Generation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Structured Kinematic Routing for Unified Action Difference Reasoning](https://arxiv.org/abs/2612.38162)
中文标题：用于统一动作差异推理的结构化运动学路径规划
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Learning Paired Image-Text Modes for Multimodal Dataset Distillation](https://arxiv.org/abs/2612.38161)
中文标题：学习用于多模态数据集蒸馏的图文配对模式
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://arxiv.org/abs/2612.39741)
中文标题：DESA：Delivered-Energy Spectral Allocation 面向 Merging Reinforced Experts
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
