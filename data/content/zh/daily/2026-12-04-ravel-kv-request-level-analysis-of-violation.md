---
title: "提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2026-12-04"
target_date: "2026-12-02"
actual_date: "2026-11-29"
fallback_from: "2026-12-02"
lang: "zh"
slug: "2026-12-04-ravel-kv-request-level-analysis-of-violation"
summary: "今天主要跟进：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性。"
tags: ["agents", "evaluation", "rag", "robotics", "safety", "systems", "training", "video-generation"]
topics: ["agents", "evaluation", "rag", "robotics", "safety", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-04-ravel-kv-request-level-analysis-of-violation-sources/"
generated_at: "2026-12-03T21:58:44.875898+00:00"
page_type: "brief"
candidate_count: 400
featured_count: 6
mentions_count: 20
featured_paper_titles: ["RAVEL-KV: Request-Level Analysis of Violation Events in KV-Cache Compression", "Grounded Recursive Self-Improvement of Robot Agents", "Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness", "One Prior, Every Encoder: Distilling Where to Look into Histopathology MIL", "Selecting the Minimizer: Test-Time Depth Completion Beyond the Measured Pixels", "Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard"]
featured_paper_urls: ["https://arxiv.org/abs/2611.39925", "https://arxiv.org/abs/2611.39595", "https://arxiv.org/abs/2611.40104", "https://arxiv.org/abs/2611.39859", "https://arxiv.org/abs/2611.39837", "https://arxiv.org/abs/2611.39445"]
featured_paper_titles_zh: ["RAVEL-KV：Request-Level Analysis of Violation Events in KV-Cache Compression", "Grounded Recursive Self-Improvement of Robot Agents", "Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction 与 Fairness", "One Prior，Every Encoder：Distilling Where to Look into Histopathology MIL", "Selecting the Minimizer：Test-Time Depth Completion Beyond the Measured Pixels", "Rewarding Success as Risk：Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard"]
---

# 提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>RAVEL-KV: Request-Level Analysis of Violation Events in KV-Cache Compression (Saim Rehman, Muhammad Shafique)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.39925">2611.39925</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.39925">PDF</a></p>

中文标题：RAVEL-KV：Request-Level Analysis of Violation Events in KV-Cache Compression

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Key--value (KV) cache compression reduces the memory cost of long-context large language model (LLM) inference, yet average task scores can obscure request-level failures。关键词：rag、inference、compression、evaluation。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Grounded Recursive Self-Improvement of Robot Agents (Zhanjiang Yang, Xinan Xu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.39595">2611.39595</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.39595">PDF</a></p>

中文标题：Grounded Recursive Self-Improvement of Robot Agents

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Robots increasingly carry out tasks on their own, yet making them better is still largely driven by people。关键词：agent、safety、code、agents。代码/数据可用性需查看原文确认。

### 3. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction and Fairness (Tanay Patel, Xuelong An, Chen Chen)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.40104">2611.40104</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.40104">PDF</a></p>

中文标题：Are ECG Foundation Models Always Better? A Study of Heart Failure Risk Prediction 与 Fairness

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：ECG foundation models which leverage self-supervised learning (SSL), can learn data-efficient, transferable representations from large-scale unlabelled ECG recordings to enable strong performance across a wide range of cardiac disease diagnostic tasks。关键词：rag、deployment、evaluation、database。代码/数据可用性需查看原文确认。

### 4. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>One Prior, Every Encoder: Distilling Where to Look into Histopathology MIL (Juhyeon Kim, Chanjae Song, Mun Yong Yi)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.39859">2611.39859</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.39859">PDF</a></p>

中文标题：One Prior，Every Encoder：Distilling Where to Look into Histopathology MIL

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Multiple instance learning (MIL) aggregators for whole-slide image (WSI) analysis are typically trained from scratch for each task, often with few labels。关键词：inference、serving、benchmark、code。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Selecting the Minimizer: Test-Time Depth Completion Beyond the Measured Pixels (Yuhyun Kim, TaeSeop Kim, Dong-Geol Choi)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.39837">2611.39837</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.39837">PDF</a></p>

中文标题：Selecting the Minimizer：Test-Time Depth Completion Beyond the Measured Pixels

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Recent test-time optimization for depth completion adapts a frozen monocular metric-depth model to the sparse measurements of a single image through a low-rank adapter, and so needs no completion training set。关键词：rag、alignment、benchmark、code。代码/数据可用性需查看原文确认。

### 6. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard (Penghao Jiang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.39445">2611.39445</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.39445">PDF</a></p>

中文标题：Rewarding Success as Risk：Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases。关键词：safety、code、vision-language、robot。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Encoder-only Efficient UAV Control and Obstacle Avoidance through Environmental Dynamics and Epistemic Surprisal](https://arxiv.org/abs/2611.40010)
中文标题：Encoder-only Efficient UAV Control 与 Obstacle Avoidance through Environmental Dynamics 与 Epistemic Surprisal
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [ScientistCrew: A Multi-Agent Crew of AI Scientists That Writes, Checks, and Polishes Your Paper](https://arxiv.org/abs/2611.39546)
中文标题：ScientistCrew：A Multi-Agent Crew of AI Scientists That Writes，Checks，与 Polishes Your Paper
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Offline Cross-Tokenizer Distillation on a UTF-8 Byte Clock at Zero Teacher VRAM](https://arxiv.org/abs/2611.39489)
中文标题：Offline Cross-Tokenizer Distillation on a UTF-8 Byte Clock at Zero Teacher VRAM
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Source or Prefix? Retaining What Helps the Target in Autoregressive 3D Medical Image Translation](https://arxiv.org/abs/2611.40158)
中文标题：Source or Prefix? Retaining What Helps the Target in Autoregressive 3D Medical Image Translation
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SuperDyn: Preserving Thin Structures in Superquadric Decompositions of Deforming Objects](https://arxiv.org/abs/2611.39972)
中文标题：SuperDyn：Preserving Thin Structures in Superquadric Decompositions of Deforming Objects
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining](https://arxiv.org/abs/2611.39682)
中文标题：SimVLA 2.0：Instruction-Conditioned Control without Language Pretraining
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [GateAudit: Exact-Rational Risk-Limiting Audits with Causal Envelopes and Adaptive Re-Anchoring for Executable Agent Evaluation](https://arxiv.org/abs/2611.39541)
中文标题：GateAudit：Exact-Rational Risk-Limiting Audits with Causal Envelopes 与 Adaptive Re-Anchoring 面向 Executable Agent 评测
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Norms, Values, and other Ethical Constructs: Towards a Unifying Architecture for Technical Governance](https://arxiv.org/abs/2611.39422)
中文标题：Norms，Values，与 other Ethical Constructs：Towards a Unifying Architecture 面向 Technical Governance
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Adversarial Contextual Bandits via Private Online Confidence Oracles](https://arxiv.org/abs/2611.40126)
中文标题：Adversarial Contextual Bandits 通过 Private Online Confidence Oracles
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Learning Cultural Vectors for Cross-Cultural Generation](https://arxiv.org/abs/2611.40086)
中文标题：Learning Cultural Vectors 面向 Cross-Cultural Generation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Abliterated, but Better? Paired Evaluations of Cybersecurity Agents](https://arxiv.org/abs/2611.40063)
中文标题：Abliterated，but Better? Paired 评测s of Cybersecurity Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Diagnosing the Limits of Large Language Models for Structured Scientific Evidence Extraction](https://arxiv.org/abs/2611.40039)
中文标题：Diagnosing the Limits of Large Language Models 面向 Structured Scientific Evidence 抽取
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [AdaptiveDeltaXAI: Adaptive Online Explanation for Continuous Datacenter Telemetry Monitoring](https://arxiv.org/abs/2611.40027)
中文标题：AdaptiveDeltaXAI：Adaptive Online Explanation 面向 Continuous Datacenter Telemetry Monitoring
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Discovering Practical Algorithms for Least Squares using Language Models](https://arxiv.org/abs/2611.40024)
中文标题：Discovering Practical Algorithms 面向 Least Squares 使用 Language Models
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [A Data-Isolated Agent Harness for Analytical Workflows](https://arxiv.org/abs/2611.39978)
中文标题：一种Data-Isolated Agent Harness 面向 Analytical Workflows
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [A Deep Learning Benchmark for Wound Tissue Segmentation](https://arxiv.org/abs/2611.39948)
中文标题：一种Deep Learning 基准 面向 Wound Tissue Segmentation
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents](https://arxiv.org/abs/2611.39870)
中文标题：MobileLLM-R2：Advancing On-Device Language Models 来自 Reasoning to Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Osler: Open Medical Decision Models and MedDecide-Bench](https://arxiv.org/abs/2611.39842)
中文标题：Osler：Open Medical Decision Models 与 MedDecide-Bench
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [PaSM: Parsimonious Certified Routing for Trustworthy Serving of Merged Language Models](https://arxiv.org/abs/2611.39813)
中文标题：PaSM：Parsimonious Certified Routing 面向 Trustworthy Serving of Merged Language Models
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [CAIEC: Co-Accelerating Inference and Entropy Coding for Learning-Based Scientific Data Compression](https://arxiv.org/abs/2611.39765)
中文标题：CAIEC：Co-Accelerating Inference 与 Entropy Coding 面向 Learning-Based Scientific Data Compression
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
