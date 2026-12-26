---
title: "增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2026-12-27"
target_date: "2026-12-25"
actual_date: "2026-12-24"
fallback_from: "2026-12-25"
lang: "zh"
slug: "2026-12-27-are-images-necessary-for-visual-safety-alignment"
summary: "今天主要跟进：增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "systems", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "systems", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-27-are-images-necessary-for-visual-safety-alignment-sources/"
generated_at: "2026-12-26T16:15:28.430970+00:00"
page_type: "brief"
candidate_count: 494
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Are Images Necessary for Visual Safety Alignment?", "FlexVLMs: Vision-Grounded Flexible Generation of VLMs in Dynamic Environments", "Reference-guided Video Camouflaged Object Detection", "Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices", "Calibrated Refusal Optimization for Multimodal Tool-Use Agents", "UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs"]
featured_paper_urls: ["https://arxiv.org/abs/2612.40825", "https://arxiv.org/abs/2612.40807", "https://arxiv.org/abs/2612.40792", "https://arxiv.org/abs/2612.40754", "https://arxiv.org/abs/2612.40753", "https://arxiv.org/abs/2612.40750"]
featured_paper_titles_zh: ["Are Images Necessary 面向 Visual Safety Alignment?", "FlexVLMs：Vision-Grounded Flexible Generation of VLMs in Dynamic Environments", "Reference-guided Video Camouflaged Object Detection", "Probe，Predict，Plan：Hardware-Aware Test-Time Scaling on Personal Devices", "Calibrated Refusal Optimization 面向 Multimodal Tool-Use Agents", "UniLatent：可扩展 Latent Alignment Across Heterogeneous Image 与 Video VAEs"]
---

# 增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Are Images Necessary for Visual Safety Alignment? (Langqi Yang, Tianhang Zheng, Yuhan Li, Kedong Xiu, Mengnan Zhao, Youbang Sun, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40825">2612.40825</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40825">PDF</a></p>

中文标题：Are Images Necessary 面向 Visual Safety Alignment?

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Visual safety alignment for vision-language models (VLMs) typically relies on safety training images。关键词：serving、alignment、safety、benchmark。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>FlexVLMs: Vision-Grounded Flexible Generation of VLMs in Dynamic Environments (Yi Zhao, MinHao Ling, Yuqi Huang, Zhaoyu Fan, Weiran Guo, Yuchen Cao, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40807">2612.40807</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40807">PDF</a></p>

中文标题：FlexVLMs：Vision-Grounded Flexible Generation of VLMs in Dynamic Environments

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Vision-language models (VLMs) increasingly describe live scenes for embodied agents and visual assistants。关键词：agent、code、vision-language、robotics。代码/数据可用性需查看原文确认。

### 3. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Reference-guided Video Camouflaged Object Detection (Xin Zhang, Keren Fu, Qijun Zhao)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40792">2612.40792</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40792">PDF</a></p>

中文标题：Reference-guided Video Camouflaged Object Detection

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Video camouflaged object detection (VCOD) is severely challenged by the extreme similarity between targets and background, where existing methods relying solely on appearance and motion cues often suffer from ambiguous target definition and limited discriminab。关键词：inference、serving、deployment、benchmark。代码/数据可用性需查看原文确认。

### 4. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices (Sneha Deshmukh)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40754">2612.40754</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40754">PDF</a></p>

中文标题：Probe，Predict，Plan：Hardware-Aware Test-Time Scaling on Personal Devices

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting。关键词：rag、inference、serving、reasoning。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Calibrated Refusal Optimization for Multimodal Tool-Use Agents (Hyemin Boo, Yeongeun Byeon, Jiyoung Lee)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40753">2612.40753</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40753">PDF</a></p>

中文标题：Calibrated Refusal Optimization 面向 Multimodal Tool-Use Agents

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Multimodal tool-use agents have solved complex multimodal reasoning tasks beyond their initial perceptual capabilities。关键词：agent、safety、benchmark、multimodal。代码/数据可用性需查看原文确认。

### 6. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs (Zihao He, Songhua Liu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.40750">2612.40750</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.40750">PDF</a></p>

中文标题：UniLatent：可扩展 Latent Alignment Across Heterogeneous Image 与 Video VAEs

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Visual generative models rely on incompatible VAEs, trapping decoders, super-resolvers, editors, and diffusion transformers in single-tokenizer silos。关键词：rag、alignment、code、diffusion。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Beyond Ranking: How Score Spacing Shapes Visual Token Pruning](https://arxiv.org/abs/2612.40712)
中文标题：Beyond Ranking：How Score Spacing Shapes Visual Token Pruning
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](https://arxiv.org/abs/2612.40708)
中文标题：Fail or Foul：Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models](https://arxiv.org/abs/2612.40649)
中文标题：QSPrompt：Quotient-Spectral Soft Prompt 面向 Jailbreak Defense in Vision-Language Models
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Text-to-SQL, Chain-of-Thought, graph-based reasoning, semantic parsing](https://arxiv.org/abs/2612.40646)
中文标题：Text-to-SQL，Chain-of-Thought，graph-based reasoning，semantic parsing
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time](https://arxiv.org/abs/2612.40548)
中文标题：InpaintTrace：An Object-Level 基准 面向 Inpainting Localization Across Time
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence](https://arxiv.org/abs/2612.40468)
中文标题：Maps as Claims：OpenMapTrust 面向 Verifying Open Vector Maps Against Earth Observation Evidence
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465)
中文标题：Auth2State：基准ing Personalized Privacy in LLM Agent Memory
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [The Impact of the MIT + NO CLAUDE License](https://arxiv.org/abs/2612.40448)
中文标题：The Impact of the MIT + NO CLAUDE License
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [GRAIL-AMC: Diffusion-Based Generative Replay for Class-Incremental Automatic Modulation Classification](https://arxiv.org/abs/2612.40431)
中文标题：GRAIL-AMC：Diffusion-Based Generative Replay 面向 Class-Incremental Automatic Modulation Classification
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [A Survey on Knowledge Distillation of Vision-Language Models](https://arxiv.org/abs/2612.40399)
中文标题：一种Survey on Knowledge Distillation of Vision-Language Models
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era](https://arxiv.org/abs/2612.40364)
中文标题：REGISTRAR：Multimodal Remote Sensing Image Registration in the Agentic Era
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Risk Bounds for Physical AI: Decision Ambiguity and Model Incompleteness](https://arxiv.org/abs/2612.40347)
中文标题：Risk Bounds 面向 Physical AI：Decision Ambiguity 与 Model Incompleteness
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models](https://arxiv.org/abs/2612.40326)
中文标题：AnomalyPruning：Crop-Adaptive 与 Attention-Distilled Token Pruning 面向 Industrial Anomaly Detection with Large Multimodal Models
关注理由：涉及视觉与图像生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SIEVE: Estimate-Aware Clustering in the Query-Induced Space for Sparse Attention](https://arxiv.org/abs/2612.40324)
中文标题：SIEVE：Estimate-Aware Clustering in the Query-Induced Space 面向 Sparse Attention
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [MedScissor: Towards General and Efficient Medical Image Understanding with Vision-Language Models](https://arxiv.org/abs/2612.40296)
中文标题：MedScissor：Towards General 与 Efficient Medical Image Understanding with Vision-Language Models
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [FinDecide: Evaluating Decision Models for Korean Financial AI Services](https://arxiv.org/abs/2612.40210)
中文标题：FinDecide：Evaluating Decision Models 面向 Korean Financial AI Services
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Prototype-Grounded World Model for Tooth Alignment with Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2612.40207)
中文标题：Prototype-Grounded World Model 面向 Tooth Alignment with Joint-Embedding Predictive Architecture
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183)
中文标题：LiveDraft：Speculative Revision 面向 Streaming Vision-Language Inference
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Recorded scores allow activation-based safety monitors to be maintained across language model updates](https://arxiv.org/abs/2612.40172)
中文标题：Recorded scores allow activation-based safety monitors to be maintained across language model updates
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](https://arxiv.org/abs/2612.41439)
中文标题：Seasoned Place：基准ing Spatial Understanding 面向 Seasoned Robots
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
