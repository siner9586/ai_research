---
title: "提升代码生成、执行反馈和自动修复能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能"
date: "2026-12-17"
target_date: "2026-12-15"
actual_date: "2026-12-15"
fallback_from: ""
lang: "zh"
slug: "2026-12-17-class-preserving-cross-modal-knowledge-distillation"
summary: "今天主要跟进：提升代码生成、执行反馈和自动修复能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "safety", "systems", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "safety", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-17-class-preserving-cross-modal-knowledge-distillation-sources/"
generated_at: "2026-12-16T17:02:53.609235+00:00"
page_type: "brief"
candidate_count: 625
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Class-Preserving Cross-Modal Knowledge Distillation", "Disentangling What and Where: Distributional Hyperbolic Alignment for Language-Guided Medical Image Segmentation", "NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning", "Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks", "Weight-Space In-Context Reinforcement Learning", "RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures"]
featured_paper_urls: ["https://arxiv.org/abs/2612.23525", "https://arxiv.org/abs/2612.24295", "https://arxiv.org/abs/2612.24029", "https://arxiv.org/abs/2612.23681", "https://arxiv.org/abs/2612.24990", "https://arxiv.org/abs/2612.24575"]
featured_paper_titles_zh: ["保留类别的跨模态知识蒸馏", "解耦“什么”和“在哪里”：用于语言引导式医学图像分割的分布双曲对齐", "NavDATA：Dynamic-Aware Trajectory Augmentation 来自 Action-Free RGB Videos 面向 Navigation Learning", "LLM 排序器物有所值吗？针对两项金融检索任务的紧凑型微调排序器", "权重空间上下文强化学习", "RoboTouch：在触觉观测失败的情况下对视觉-触觉操纵的鲁棒性进行基准测试"]
---

# 提升代码生成、执行反馈和自动修复能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能

## 今天最值得跟进的方向

今天的高分论文主要指向：提升代码生成、执行反馈和自动修复能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Class-Preserving Cross-Modal Knowledge Distillation (Shicai Wei, Luyi Chen, Kaijie Zhang, Xiangyu Meng, Guiduo Duan)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.23525">2612.23525</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.23525">PDF</a></p>

中文标题：保留类别的跨模态知识蒸馏

信号显示：跨模态知识蒸馏（CMKD）在基于异构模态训练的模型之间转移知识。关键词：serving、alignment、benchmark、code。代码/数据可用性需查看原文确认。

### 2. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Disentangling What and Where: Distributional Hyperbolic Alignment for Language-Guided Medical Image Segmentation (Jian Shi, Biren Xiao, Xiaopeng Dong, Junqin Bai, Pingping Zhang, Bo Zhang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.24295">2612.24295</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.24295">PDF</a></p>

中文标题：解耦“什么”和“在哪里”：用于语言引导式医学图像分割的分布双曲对齐

信号显示：语言引导的医学影像分割（LMIS）旨在根据临床报告的引导，勾画出特定的病灶或解剖结构。关键词：rag、alignment、code、memory。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>NavDATA: Dynamic-Aware Trajectory Augmentation from Action-Free RGB Videos for Navigation Learning (Jiayi Zeng, Hao Su, Bingran Chen, Yuehao Huang, Kai Tang, Zonghui Hua, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.24029">2612.24029</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.24029">PDF</a></p>

中文标题：NavDATA：Dynamic-Aware Trajectory Augmentation 来自 Action-Free RGB Videos 面向 Navigation Learning

信号显示：学习在动态环境中导航需要多样化的场景和互动，而互联网上庞大的 RGB 视频库中大规模地捕捉到了这些场景和互动。关键词：deployment、safety、evaluation、video。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks (Yuzhen Hu, Duy Tuong Phuoc Pham, Kikwang Kim)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.23681">2612.23681</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.23681">PDF</a></p>

中文标题：LLM 排序器物有所值吗？针对两项金融检索任务的紧凑型微调排序器

信号显示：大语言模型（LLM）提供灵活的相关性排名，但会带来高昂的推理成本。关键词：agent、retrieval、inference、benchmark。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Weight-Space In-Context Reinforcement Learning (Dan Qiao)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.24990">2612.24990</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.24990">PDF</a></p>

中文标题：权重空间上下文强化学习

信号显示：监督式情境强化学习（ICRL）代理——例如算法蒸馏（AD）、决策预训练变压器（DPT）和递归算法蒸馏（RAD）——在每个控制步骤都会调用一个序列模型，即使连续动作。关键词：agent、alignment、code、agents。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures (Lei Yang, Ziyang Liu, Ziying Song, Lei Ye, Jiangtao Su, Zhuoran Xu, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.24575">2612.24575</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.24575">PDF</a></p>

中文标题：RoboTouch：在触觉观测失败的情况下对视觉-触觉操纵的鲁棒性进行基准测试

信号显示：触觉传感对于精确的机器人操作至关重要，视觉-触觉模型最近在接触丰富的任务上取得了实质性进展。关键词：rag、deployment、evaluation、benchmark。代码/数据可用性需查看原文确认。

## 其他值得关注
- [UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra](https://arxiv.org/abs/2612.23572)
中文标题：UniMS：Unified Bidirectional Modeling of Molecules 与 Mass Spectra
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Estimating LLM Serving Latency Near and Beyond the Training Data](https://arxiv.org/abs/2612.25078)
中文标题：估算训练数据附近和之外的 LLM 服务延迟
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences](https://arxiv.org/abs/2612.24717)
中文标题：How Do Large Language 与 Vision-Language Models Pack a Box? Evaluating AI Models 面向 Grocery Packing Sequences
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models](https://arxiv.org/abs/2612.24609)
中文标题：通过生成式多模态大型语言模型的查询重构，实现文化遗产藏品的组合图像检索
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SODA: Learning from Annotation Disagreement for Reliable Automated Assistance in Sperm Morphology Assessment](https://arxiv.org/abs/2612.24339)
中文标题：SODA：Learning 来自 Annotation Disagreement 面向 Reliable Automated Assistance in Sperm Morphology 评估
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings](https://arxiv.org/abs/2612.24257)
中文标题：在没有目标图像的情况下内化感觉运动前瞻性：受大脑启发的无目标预测性 JEPA 方法校准了视觉子目标上限
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis](https://arxiv.org/abs/2612.24182)
中文标题：Harness Matters：Code Execution versus Analytical Tools 面向 Agentic Root Cause Analysis
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105)
中文标题：KernelRank：基准ing LLM Kernel Optimization 面向 RSI Infrastructure across GPU，PPU，与 NPU
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [RIVEL: Target-Rival Contrast for Open-Vocabulary Audio-Visual Event Localization](https://arxiv.org/abs/2612.24100)
中文标题：RIVEL：Target-Rival Contrast 面向 Open-Vocabulary Audio-Visual Event Localization
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)
中文标题：一种AI scientist 面向 verifiable wireless communications research
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Searching Places in Historical Photo Archives by Fusing Complementary Visual Features](https://arxiv.org/abs/2612.23898)
中文标题：通过融合互补视觉特征在历史照片档案中搜索地点
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces](https://arxiv.org/abs/2612.23685)
中文标题：When Redaction Breaks Debugging：Measuring 与 Mitigating Diagnostic Information Loss in LLM Agent Traces
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566)
中文标题：TradingTeam：Programmatic Multi-Agent Orchestration 面向 Financial Decision Making
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CoKV: Accelerating Multi-Agent Serving with KV Page Ownership](https://arxiv.org/abs/2612.23532)
中文标题：CoKV：通过 KV 页所有权加速多智能体服务
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](https://arxiv.org/abs/2612.25141)
中文标题：SafeUMM：通过学习精化和效用感知奖励实现统一多模态模型的安全对齐
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.25045)
中文标题：NavMoments：基准ing Open-World Navigation Reasoning in Vision-Language Models
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation](https://arxiv.org/abs/2612.25038)
中文标题：Multi-Agent Zero Trust 框架 面向 Cyber Attacks Detection 与 Mitigation
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](https://arxiv.org/abs/2612.25035)
中文标题：Agnosia：Removing Harmful Visual Concepts 来自 VLMs without Fine-tuning
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing](https://arxiv.org/abs/2612.25016)
中文标题：IDEdit：IDentity-Preserving Post-Training 面向 Faithful Video Editing
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges](https://arxiv.org/abs/2612.24877)
中文标题：信息检索和RAG中的形式偏见：偏好、机制、缓解措施和挑战
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
