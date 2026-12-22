---
title: "让 Agent 更可靠地调用工具和复用技能、改进图像生成、视觉理解和可控渲染"
date: "2026-12-23"
target_date: "2026-12-21"
actual_date: "2026-12-21"
fallback_from: ""
lang: "zh"
slug: "2026-12-23-bullseye-webcam-eye-tracking-in-the-browser"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "safety", "systems", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "safety", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-23-bullseye-webcam-eye-tracking-in-the-browser-sources/"
generated_at: "2026-12-22T16:35:14.951718+00:00"
page_type: "brief"
candidate_count: 687
featured_count: 6
mentions_count: 20
featured_paper_titles: ["BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design", "The Shape of Forgetting: Modeling Retrained Outputs for Machine Unlearning", "ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education", "Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul", "A Data-Centric Perspective on the Lifecycle of Large Language Models", "When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space"]
featured_paper_urls: ["https://arxiv.org/abs/2612.35215", "https://arxiv.org/abs/2612.34452", "https://arxiv.org/abs/2612.34804", "https://arxiv.org/abs/2612.34617", "https://arxiv.org/abs/2612.34128", "https://arxiv.org/abs/2612.35476"]
featured_paper_titles_zh: ["BullsEye：采用混合几何-神经设计，在浏览器中通过网络摄像头进行眼动追踪", "遗忘的形态：对再训练输出进行建模，以实现机器遗忘", "Oracle：用于具有成本感知 Lyapunov 控制的代理 RAG 的离线强化学习，应用于教育领域", "Turath-Nusantara：A Clean-Room Unicode 16.0 基准 与 Neuro-Symbolic Toolkit 面向 Kitab Kuning，Pegon，Jawi，与 Pesantren Makna Gandul", "从数据为中心的视角看待大型语言模型的生命周期", "当模型握住手术刀时：在权重空间中打破和锁定大语言模型（LLM）对齐"]
---

# 让 Agent 更可靠地调用工具和复用技能、改进图像生成、视觉理解和可控渲染

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design (Maxime Rivest, Christopher Potts, Moritz Sudhof)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.35215">2612.35215</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.35215">PDF</a></p>

中文标题：BullsEye：采用混合几何-神经设计，在浏览器中通过网络摄像头进行眼动追踪

信号显示：基于网络摄像头的眼动追踪器在各种科学和工业领域得到广泛应用，而最新的方法（WebEyeTrack、SaccadeJS）则完全在浏览器中运行，同时实现准确的注视点估算。关键词：serving、evaluation、benchmark、open-source。代码/数据可用性需查看原文确认。

### 2. 改进图像生成、视觉理解和可控渲染

<p class="paper-meta-line"><span>The Shape of Forgetting: Modeling Retrained Outputs for Machine Unlearning (Alessio Mora, Paolo Bellavista)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.34452">2612.34452</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.34452">PDF</a></p>

中文标题：遗忘的形态：对再训练输出进行建模，以实现机器遗忘

信号显示：机器遗忘通常对照不使用待遗忘数据重新训练的“神谕”模型进行评估。关键词：inference、alignment、evaluation、eval。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education (Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo, Buru Chang, Soyi Jung, Joongheon Kim)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.34804">2612.34804</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.34804">PDF</a></p>

中文标题：Oracle：用于具有成本感知 Lyapunov 控制的代理 RAG 的离线强化学习，应用于教育领域

信号显示：代理式检索增强生成（RAG）辅导器的操作人员需要设定每个查询的平均服务成本目标，但代理式RAG的强化学习控制器并不设定此类目标。关键词：agent、rag、retrieval、serving。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul (Ridlo Abelian)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.34617">2612.34617</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.34617">PDF</a></p>

中文标题：Turath-Nusantara：A Clean-Room Unicode 16.0 基准 与 Neuro-Symbolic Toolkit 面向 Kitab Kuning，Pegon，Jawi，与 Pesantren Makna Gandul

信号显示：东南亚伊斯兰文本遗产，包括无元音标记的古典阿拉伯语（Kitab Kuning Gundul）、爪哇语/巽他语/马都拉语的Aksara Pegon、马来语的Aksara Jawi以及伊斯兰寄宿学校的行间语法注释（Makna Gandul/rumuz），仍然严重缺乏研究。关键词：rag、benchmark、code、eval。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>A Data-Centric Perspective on the Lifecycle of Large Language Models (Jun Rao, Xuebo Liu, Haotian Yan, Junjie Shen, Haosi Mo, Yanghaopeng Dong, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.34128">2612.34128</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.34128">PDF</a></p>

中文标题：从数据为中心的视角看待大型语言模型的生命周期

信号显示：从预训练语料库到推理过程中检索的外部上下文，数据决策影响着大语言模型（LLM）开发的每个阶段。关键词：agent、workflow、retrieval、inference。代码/数据可用性需查看原文确认。

### 6. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space (Baiyang Dai, Yuanda Xu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.35476">2612.35476</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.35476">PDF</a></p>

中文标题：当模型握住手术刀时：在权重空间中打破和锁定大语言模型（LLM）对齐

信号显示：强化学习可以增强 LLM 的安全性，使其抵御静态的一次性权重攻击，但当前沿模型充当交互式权重空间编程器 (WSP)，通过代码检查激活并重写神经权重，而不使用梯度时，这一屏障就会崩溃。关键词：alignment、safety、evaluation、code。代码/数据可用性需查看原文确认。

## 其他值得关注
- [DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation](https://arxiv.org/abs/2612.34193)
中文标题：DualSpec：Joint Spectral Inversion 与 Distillation 面向 LLM-enhanced Sequential Recommendation
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance](https://arxiv.org/abs/2612.35264)
中文标题：采用双路径成对指导的成对指导图像风格化
关注理由：涉及视频生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187)
中文标题：权重空间编程并不能取代思考，但它可以决定何时思考：可引导激活的轻推解码
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation](https://arxiv.org/abs/2612.35137)
中文标题：SafeRobo：Real-World Data 面向 Training Generalist Robots in Safe Manipulation
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement](https://arxiv.org/abs/2612.35101)
中文标题：封面之外：运动对齐与参考引导的细化相结合，实现 Live Photo 增强
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations](https://arxiv.org/abs/2612.35090)
中文标题：STR-Bamba：统一分子字符串表示的混合编码器-解码器基础模型
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](https://arxiv.org/abs/2612.34336)
中文标题：StateVLA：Persistent 3D State Learning 面向 Geometry-Grounded 视觉-语言-动作模型
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Language Models as Observers of Their Own Bias](https://arxiv.org/abs/2612.34280)
中文标题：语言模型作为自身偏见的观察者
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253)
中文标题：RepeatMem：Scope-Aware Retrieval 面向 Scope-Complete Queries in Long-Horizon Agent Memory
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [NEIN-TSF: Not Every Irregularity Is Noise in Time-Series Forecasting](https://arxiv.org/abs/2612.33863)
中文标题：NEIN-TSF：在时间序列预测中，并非所有异常情况都是噪声
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [$χ_0$: Empirical Laws Guide Atomistic Modeling at Scale](https://arxiv.org/abs/2612.35451)
中文标题：$χ_0$：经验定律指导大规模原子建模
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [PTQ4SAM3D: Post-Training Quantization for 3Dfying Anything Model](https://arxiv.org/abs/2612.35145)
中文标题：PTQ4SAM3D：Post-Training Quantization 面向 3Dfying Anything Model
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Seeing Through Corneal Reflections: Open-Vocabulary Object Recognition from Corneal Imagery](https://arxiv.org/abs/2612.34491)
中文标题：透过角膜反射观察：基于角膜影像的开放词汇物体识别
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Selective Privileged Alignment for Faithful UI Generation](https://arxiv.org/abs/2612.34361)
中文标题：用于忠实生成用户界面的选择性特权对齐
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [When Specifications Are Only Partially Formalized: Towards Reliable Clinical Reasoning](https://arxiv.org/abs/2612.34198)
中文标题：当规范仅部分正式化时：迈向可靠的临床推理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Keep the Lesion, Move the Body: Volume-Preserving Deep Registration for Longitudinal PSMA PET/CT](https://arxiv.org/abs/2612.34024)
中文标题：保留病灶，移动躯体：用于纵向PSMA PET/CT的保体积深度配准
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](https://arxiv.org/abs/2612.33811)
中文标题：视觉-语言评判器可防止机器人操纵强化学习中的奖励操纵
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Adaptive Distillation via Online Drift Projection for Exemplar-Free Class-Incremental Learning](https://arxiv.org/abs/2612.33767)
中文标题：通过在线漂移投影实现自适应蒸馏，用于无样本类增量学习
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](https://arxiv.org/abs/2612.35491)
中文标题：一个对象，多种形式：通过后训练在视觉基础模型中实现等变对象表示
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction](https://arxiv.org/abs/2612.35478)
中文标题：DMap：Efficient Dense Matching 与 Bundle Adjustment 面向 Accurate 3D Reconstruction
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
