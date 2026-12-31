---
title: "让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升代码生成、执行反馈和自动修复能力"
date: "2027-01-01"
target_date: "2026-12-30"
actual_date: "2026-12-30"
fallback_from: ""
lang: "zh"
slug: "2027-01-01-meta-rubrics-learning-to-discover-rubrics-at"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升代码生成、执行反馈和自动修复能力。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "reasoning", "safety", "speech-audio", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "reasoning", "safety", "speech-audio", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2027-01-01-meta-rubrics-learning-to-discover-rubrics-at-sources/"
generated_at: "2026-12-31T16:02:51.450922+00:00"
page_type: "brief"
candidate_count: 559
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation", "Selective Answer Replacement in Frozen Language Models", "vCRIS: Cross-Layer Residual Signals for Runtime Safety Control in Large Language Models", "Adapt Part of the Way: Class Text as a Prior for Few-Shot Self-Supervised Vision Models", "Successor Targets for Representation Alignment in Decoder-Free World Models", "Contrastive Strategy Geometry,Soft-Prompt Conditioning, and Fail-Closed Routing for Multilingual Jailbreak Defense"]
featured_paper_urls: ["https://arxiv.org/abs/2612.49083", "https://arxiv.org/abs/2612.48651", "https://arxiv.org/abs/2612.48215", "https://arxiv.org/abs/2612.48575", "https://arxiv.org/abs/2612.48464", "https://arxiv.org/abs/2612.48416"]
featured_paper_titles_zh: ["元评分细则：学习在部署时发现评分细则，以实现高效的任务适应", "冻结语言模型中的选择性答案替换", "vCRIS：Cross-Layer Residual Signals 面向 Runtime Safety Control in Large Language Models", "部分适应：将类别文本作为少样本自监督视觉模型的先验", "在无解码器世界模型中实现表征对齐的后继目标", "用于多语言越狱防御的对比策略几何、软提示条件和故障安全路由"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力、提升代码生成、执行反馈和自动修复能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation (Anikait Singh, Chelsea Finn, Aviral Kumar, Rémi Munos)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.49083">2612.49083</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.49083">PDF</a></p>

中文标题：元评分细则：学习在部署时发现评分细则，以实现高效的任务适应

信号显示：大语言模型（LLM）代理正越来越多地部署在任务目标未充分明确且没有针对具体任务的评估器的开放式环境中。关键词：agent、inference、deployment、evaluation。代码/数据可用性需查看原文确认。

### 2. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Selective Answer Replacement in Frozen Language Models (Jubba Smail, Massa Baali)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.48651">2612.48651</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.48651">PDF</a></p>

中文标题：冻结语言模型中的选择性答案替换

信号显示：即使同一冻结模型的另一次生成给出了正确答案，语言模型仍可能生成看似合理但并不正确的答案。关键词：inference、deployment、latency、evaluation。代码/数据可用性需查看原文确认。

### 3. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>vCRIS: Cross-Layer Residual Signals for Runtime Safety Control in Large Language Models (Junfeng Zhao, Yifan Dou, Yuan Li, Lei Zheng, Jialai Wang, Chenglong Li, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.48215">2612.48215</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.48215">PDF</a></p>

中文标题：vCRIS：Cross-Layer Residual Signals 面向 Runtime Safety Control in Large Language Models

信号显示：针对大语言模型（LLM）的运行时防御通常会在执行前检查输入，或在解码后检查输出，导致预填到解码的边界未得到充分利用。关键词：serving、deployment、safety、evaluation。代码/数据可用性需查看原文确认。

### 4. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Adapt Part of the Way: Class Text as a Prior for Few-Shot Self-Supervised Vision Models (Daniel Shalam, Simon Korman)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.48575">2612.48575</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.48575">PDF</a></p>

中文标题：部分适应：将类别文本作为少样本自监督视觉模型的先验

信号显示：使用视觉-语言模型进行小样本分类主要依靠 CLIP 等联合训练的编码器对，其共享空间允许将图像直接与文本进行比较。关键词：inference、alignment、benchmark、code。代码/数据可用性需查看原文确认。

### 5. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Successor Targets for Representation Alignment in Decoder-Free World Models (Zeqiang Zhang, Zhao Yang, Fabian Wurzberger, Vincent François-Lavet, Arne Peter Raulf, Daniel Alexander Braun)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.48464">2612.48464</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.48464">PDF</a></p>

中文标题：在无解码器世界模型中实现表征对齐的后继目标

信号显示：表征学习目标将世界模型置于一个时间范围内，但当前的目标很少要求潜在状态捕捉在较长时间尺度上保持稳定的结构：重建和嵌入对齐目标将目标置于短期时间尺度上，而预测目标则将目标置于较长的时间尺度上。关键词：alignment、benchmark、code、temporal。代码/数据可用性需查看原文确认。

### 6. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Contrastive Strategy Geometry,Soft-Prompt Conditioning, and Fail-Closed Routing for Multilingual Jailbreak Defense (Arka Dutta, Sivaji Bandyopadhyay)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.48416">2612.48416</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.48416">PDF</a></p>

中文标题：用于多语言越狱防御的对比策略几何、软提示条件和故障安全路由

信号显示：使用印度语系的诱导性越狱利用了社交工程框架中的跨语言对齐漏洞。关键词：rag、alignment、safety、benchmark。代码/数据可用性需查看原文确认。

## 其他值得关注
- [CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation](https://arxiv.org/abs/2612.48366)
中文标题：CMR：Content-Anchored Selective Memory Retrieval 面向 Long-Sequence Recommendation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails](https://arxiv.org/abs/2612.48039)
中文标题：Vibe Trading：具有确定性执行防护的自然语言策略生成
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [IRL4IDM: Inverse Reinforcement Learning for Inverse Dynamics Model in Video Generative Robot Planner](https://arxiv.org/abs/2612.47745)
中文标题：IRL4IDM：Inverse Reinforcement Learning 面向 Inverse Dynamics Model in Video Generative Robot Planner
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers](https://arxiv.org/abs/2612.47509)
中文标题：ScheduleBench：评估由大语言模型生成的实时调度器
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs](https://arxiv.org/abs/2612.48743)
中文标题：GGUFlash：An Inference Engine 面向 Fast，Lossless Speculative Decoding of Quantized GGUF LLMs
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [Risk-Averse Counterfactual Decision-Making under Bandit Feedback](https://arxiv.org/abs/2612.48563)
中文标题：在多臂老虎机反馈下的风险规避型反事实决策
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation](https://arxiv.org/abs/2612.48268)
中文标题：用并行混合模型替代串行去噪，用于生成式推荐
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models](https://arxiv.org/abs/2612.48084)
中文标题：SAGE：使用小型语言模型生成具有差异隐私的合成表格数据，并具备模式感知能力
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](https://arxiv.org/abs/2612.48064)
中文标题：When Does a Tool-使用 Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970)
中文标题：RoboMurphy：基准ing Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Fine-grained Safety-Critical Event Generation via a Vision-as-Inverse Graphics pipeline with Verifiable Feedback](https://arxiv.org/abs/2612.47764)
中文标题：通过具有可验证反馈的“视觉即逆向图形”流水线生成精细的安全关键事件
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [From $\mathcal{A}$ to $(\mathcal{A} \mid \boldsymbol{s})$: State-Conditioned Optimization Algorithm Design with Large Language Models](https://arxiv.org/abs/2612.47763)
中文标题：从 $\mathcal{A}$ 到 $(\mathcal{A} \mid \boldsymbol{s})$：基于大语言模型的受状态条件约束的优化算法设计
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Judge the Image, Not the Words: Label-Free Self-Distillation against Text Bias in VLM Quality Judges](https://arxiv.org/abs/2612.49023)
中文标题：评判图像，而非文字：针对 VLM 质量评判中的文本偏见进行无标签自蒸馏
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Cross-Layer Cooperative Intelligence in Assistive and Rehabilitative Robots- A Futuristic Perspective](https://arxiv.org/abs/2612.49009)
中文标题：助残和康复机器人的跨层协同智能——未来展望
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier](https://arxiv.org/abs/2612.48987)
中文标题：LOOM：一种通用数据系统设计，旨在将可验证环境推向能力前沿
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols](https://arxiv.org/abs/2612.48936)
中文标题：ProtoGuard：Safe 与 Token-Efficient LLM Agent Interaction Through Formal Protocols
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts](https://arxiv.org/abs/2612.48925)
中文标题：学习保留什么：针对长视野大语言模型（LLM）上下文的在线语义保留
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction](https://arxiv.org/abs/2612.48894)
中文标题：PaperGlass：Separating Adjudication 来自 Serialization in Agentic Scientific Document Reconstruction
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation](https://arxiv.org/abs/2612.48799)
中文标题：CineLong：一致的长镜头多镜头视听生成
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory](https://arxiv.org/abs/2612.48768)
中文标题：Simeron Recall 将双平面检索与加密和单比特存储相结合
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
