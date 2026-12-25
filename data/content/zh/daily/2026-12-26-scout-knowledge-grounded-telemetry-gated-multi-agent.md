---
title: "让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性"
date: "2026-12-26"
target_date: "2026-12-24"
actual_date: "2026-12-24"
fallback_from: ""
lang: "zh"
slug: "2026-12-26-scout-knowledge-grounded-telemetry-gated-multi-agent"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性。"
tags: ["agents", "code", "data-engineering", "evaluation", "interpretability", "multimodal", "rag", "robotics", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "interpretability", "multimodal", "rag", "robotics", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-26-scout-knowledge-grounded-telemetry-gated-multi-agent-sources/"
generated_at: "2026-12-25T16:23:45.027632+00:00"
page_type: "brief"
candidate_count: 494
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS", "Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection", "Discriminative Flow Matching: A Teacher-Guided Feature Regularize", "Evolving Agent Expertise from Conversational Feedback", "Plan Where You Can Predict: Continuous Visual Semantics for Video Generation", "Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth"]
featured_paper_urls: ["https://arxiv.org/abs/2612.40654", "https://arxiv.org/abs/2612.40396", "https://arxiv.org/abs/2612.41405", "https://arxiv.org/abs/2612.41207", "https://arxiv.org/abs/2612.41068", "https://arxiv.org/abs/2612.40648"]
featured_paper_titles_zh: ["Scout：Knowledge-Grounded，Telemetry-Gated Multi-Agent Bug Finding 面向 a Production DBMS", "Compare the Effects，Not the Run：Typed-Effect Metamorphic Testing 面向 LLM-Agent Prompt Injection", "Discriminative Flow Matching：A Teacher-Guided Feature Regularize", "Evolving Agent Expertise 来自 Conversational Feedback", "Plan Where You Can Predict：Continuous Visual Semantics 面向 Video Generation", "Security of Mobile AI Agents：Threat Models，Attack Scenarios，与 Defense-in-Depth"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS (Jyoti Leeka)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40654">2612.40654</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40654">PDF</a></p>

中文标题：Scout：Knowledge-Grounded，Telemetry-Gated Multi-Agent Bug Finding 面向 a Production DBMS

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries。关键词：agent、workflow、rag、deployment。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection (Wei Ma)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40396">2612.40396</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40396">PDF</a></p>

中文标题：Compare the Effects，Not the Run：Typed-Effect Metamorphic Testing 面向 LLM-Agent Prompt Injection

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it。关键词：agent、serving、code、open-source。代码/数据可用性需查看原文确认。

### 3. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Discriminative Flow Matching: A Teacher-Guided Feature Regularize (Om Govind Jha, Manoj Bamniya, Ayon Borthakur)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41405">2612.41405</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41405">PDF</a></p>

中文标题：Discriminative Flow Matching：A Teacher-Guided Feature Regularize

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning。关键词：rag、retrieval、inference、serving。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Evolving Agent Expertise from Conversational Feedback (Changyue Wang, Runzhong Qiao, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41207">2612.41207</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41207">PDF</a></p>

中文标题：Evolving Agent Expertise 来自 Conversational Feedback

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve。关键词：agent、rag、benchmark、code。代码/数据可用性需查看原文确认。

### 5. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Plan Where You Can Predict: Continuous Visual Semantics for Video Generation (Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41068">2612.41068</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41068">PDF</a></p>

中文标题：Plan Where You Can Predict：Continuous Visual Semantics 面向 Video Generation

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified。关键词：inference、serving、alignment、multimodal。代码/数据可用性需查看原文确认。

### 6. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth (Li Shi, Shipei Qu, Xuangan Xiao, Chen Lu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40648">2612.40648</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40648">PDF</a></p>

中文标题：Security of Mobile AI Agents：Threat Models，Attack Scenarios，与 Defense-in-Depth

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：System-level AI agents shipped on mainstream smartphones in 2026。关键词：agent、deployment、evaluation、code。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Disease Foundation](https://arxiv.org/abs/2612.41372)
中文标题：Disease Foundation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [COVER-DDI: A Coverage-Stratified Evaluation of LLM-Based Drug-Drug Interaction Verification](https://arxiv.org/abs/2612.40359)
中文标题：COVER-DDI：A Coverage-Stratified 评测 of 基于 LLM 的 Drug-Drug Interaction Verification
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](https://arxiv.org/abs/2612.41316)
中文标题：可扩展 Deterministic 与 Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](https://arxiv.org/abs/2612.41292)
中文标题：Beyond target-score optimization：safety-gated recursive self-improvement of clinical AI agents
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write](https://arxiv.org/abs/2612.40693)
中文标题：Code-Site Threat Obligations：Telling Coding Agents What Is Hostile Where They Write
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory](https://arxiv.org/abs/2612.40671)
中文标题：Lambda Meta Genesis：A Self-Programming Agent 框架 with Scoped Procedural Memory
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [IntelX: Autonomous Indoor Exploration via Local Coverage Gain Prediction and Structure-Aware Planning](https://arxiv.org/abs/2612.40651)
中文标题：IntelX：Autonomous Indoor Exploration via Local Coverage Gain Prediction 与 Structure-Aware Planning
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Design and Evaluation of an On-Premises Verifiable AI Feedback System for Handwritten College English Writing](https://arxiv.org/abs/2612.40355)
中文标题：Design 与 评测 of an On-Premises Verifiable AI Feedback System 面向 Handwritten College English Writing
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)
中文标题：WAM Beats VLA on Most Tasks in a Controlled Comparison
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344)
中文标题：DemenCare：Caregiver-Centric Metrics 与 Pilot 评测 面向 Informal Dementia Caregiver Support
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning](https://arxiv.org/abs/2612.41309)
中文标题：cinnamon：A Python Library 面向 Declaring，Checking，与 Reusing Configuration Spaces in Machine Learning
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283)
中文标题：HyLin：Modality-Aware Hybrid Attention 面向 Efficient Long-Context Vision-Language Models
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Parrot: Pareto-Guided Search for Compositional Perturbation Testing of Deep Learning Systems](https://arxiv.org/abs/2612.41227)
中文标题：Parrot：Pareto-Guided Search 面向 Compositional Perturbation Testing of Deep Learning Systems
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation](https://arxiv.org/abs/2612.41209)
中文标题：AWKN-Mark：A Stage-Level 基准 面向 Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Acquisition-Physics-Defined Joint-Embedding Multi-View Learning for 3D Computed Tomography](https://arxiv.org/abs/2612.41174)
中文标题：Acquisition-Physics-Defined Joint-Embedding Multi-View Learning 面向 3D Computed Tomography
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Clarification Timing under a Fixed Search Budget](https://arxiv.org/abs/2612.41080)
中文标题：Clarification Timing under a Fixed Search Budget
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074)
中文标题：ForeGuard：Task-Grounded Predictive Multimodal Safety 面向 Embodied Agents
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)
中文标题：Nesterov Policy Optimization
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](https://arxiv.org/abs/2612.41016)
中文标题：EvolvingResearch 基准：How Well Do Deep Research Agents Adapt to Evolving User Requirements?
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Mobius: Bridging Mutual Supervision and Compensation between LVLMs and SAMs for Trustworthy Medical Vision-Language Systems](https://arxiv.org/abs/2612.40858)
中文标题：Mobius：Bridging Mutual Supervision 与 Compensation between LVLMs 与 SAMs 面向 Trustworthy Medical Vision-Language Systems
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
