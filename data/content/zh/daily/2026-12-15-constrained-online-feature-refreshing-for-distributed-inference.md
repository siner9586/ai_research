---
title: "让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力"
date: "2026-12-15"
target_date: "2026-12-13"
actual_date: "2026-12-11"
fallback_from: "2026-12-13"
lang: "zh"
slug: "2026-12-15-constrained-online-feature-refreshing-for-distributed-inference"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "reasoning", "robotics", "safety", "systems", "training"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "reasoning", "robotics", "safety", "systems", "training"]
sources_page: "/zh/daily/2026-12-15-constrained-online-feature-refreshing-for-distributed-inference-sources/"
generated_at: "2026-12-14T16:57:22.023715+00:00"
page_type: "brief"
candidate_count: 517
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs", "RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving", "OpenAssembler: Customized Machine Learning Compilation and Whole-Model Execution", "Edge-based Pose Optimization for 3D Foundation Models Revisited", "Multi-Candidate Verbalization as a Reactive Measurement Instrument: Taxonomy, Reconciliation, and Bounds under Homogenization and Knowledge Collapse", "GestaltHeart: Mending a Broken Heart from Fragments That Never Align"]
featured_paper_urls: ["https://arxiv.org/abs/2612.18345", "https://arxiv.org/abs/2612.18163", "https://arxiv.org/abs/2612.18701", "https://arxiv.org/abs/2612.18375", "https://arxiv.org/abs/2612.18153", "https://arxiv.org/abs/2612.18406"]
featured_paper_titles_zh: ["Constrained Online Feature Refreshing 面向 Distributed Inference with Stale Inputs", "RedRSI-Serve：A Trustworthy，High-Efficiency，与 Self-Evolving Multi-Agent RSI System 面向 Production LLM Serving", "OpenAssembler：Customized Machine Learning Compilation 与 Whole-Model Execution", "Edge-based Pose Optimization 面向 3D Foundation Models Revisited", "Multi-Candidate Verbalization as a Reactive Measurement Instrument：Taxonomy，Reconciliation，与 Bounds under Homogenization 与 Knowledge Collapse", "GestaltHeart：Mending a Broken Heart 来自 Fragments That Never Align"]
---

# 让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs (Min-Su Kim, Seong-Ho Park, Hyun-Suk Lee)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18345">2612.18345</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18345">PDF</a></p>

中文标题：Constrained Online Feature Refreshing 面向 Distributed Inference with Stale Inputs

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Refreshing every feature before each prediction is costly when features are distributed across sensors, edge devices, agents, or remote feature stores。关键词：agent、rag、inference、benchmark。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving (Juntong Wu, Junyi Chen, Yifei Liu, Rongqian Wang, Xuwei Li, Hao Zeng, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18163">2612.18163</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18163">PDF</a></p>

中文标题：RedRSI-Serve：A Trustworthy，High-Efficiency，与 Self-Evolving Multi-Agent RSI System 面向 Production LLM Serving

信号显示：Deploying 大语言模型 (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication。关键词：agent、workflow、rag、serving。代码/数据可用性需查看原文确认。

### 3. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>OpenAssembler: Customized Machine Learning Compilation and Whole-Model Execution (Qingyang Lucas Fang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18701">2612.18701</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18701">PDF</a></p>

中文标题：OpenAssembler：Customized Machine Learning Compilation 与 Whole-Model Execution

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Modern GPU deep-learning compilers such as TorchInductor and Triton emit PTX intermediate code and delegate final register allocation, instruction scheduling, and machine-code generation to NVIDIA's closed-source \texttt{ptxas} assembler。关键词：benchmark、code、open-source、execution。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Edge-based Pose Optimization for 3D Foundation Models Revisited (Mattia D&#x27;Urso, Leonardo Monchieri, Francesco Di Sario, Linfei Pan, Daniel Barath, Marc Pollefeys, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18375">2612.18375</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18375">PDF</a></p>

中文标题：Edge-based Pose Optimization 面向 3D Foundation Models Revisited

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Multi-view 3D foundation models (3DFMs) reconstruct scenes in seconds, but their camera poses are less accurate than those of classical Structure-from-Motion (SfM), which relies on feature matching and bundle adjustment。关键词：rag、alignment、benchmark、code。代码/数据可用性需查看原文确认。

### 5. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Multi-Candidate Verbalization as a Reactive Measurement Instrument: Taxonomy, Reconciliation, and Bounds under Homogenization and Knowledge Collapse (An-Sheng Jhang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18153">2612.18153</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18153">PDF</a></p>

中文标题：Multi-Candidate Verbalization as a Reactive Measurement Instrument：Taxonomy，Reconciliation，与 Bounds under Homogenization 与 Knowledge Collapse

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Post-training alignment reduces per-prompt output diversity and concentrates generations on canonical modes, while tightening cross-document information-density dispersion even as pretraining drives within-text uniformity; separately, knowledge collapse and lo。关键词：inference、alignment、code、post-training。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>GestaltHeart: Mending a Broken Heart from Fragments That Never Align (Junjie Cheng, Linyang Tian, Naicheng Jiang, Guangyuan Li, Lam Ngo, Yihong Chen, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.18406">2612.18406</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.18406">PDF</a></p>

中文标题：GestaltHeart：Mending a Broken Heart 来自 Fragments That Never Align

信号显示：该研究围绕题名与摘要所揭示的问题展开，具体信号需结合原文进一步核验：Complete patient-specific heart models for simulation require many anatomical structures。关键词：rag、code、data、dataset。代码/数据可用性需查看原文确认。

## 其他值得关注
- [CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.18102)
中文标题：CyberPlayground：A Controllable 基准 面向 Repository-Level Agentic Vulnerability Discovery
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution](https://arxiv.org/abs/2612.18709)
中文标题：R3Trace：Inspectable Long-Context Reasoning 结合 Evidence Attribution
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL](https://arxiv.org/abs/2612.18291)
中文标题：Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [BoCon: An Extremely Low-Cost Universal Robot Teleoperation Framework](https://arxiv.org/abs/2612.17981)
中文标题：BoCon：An Extremely Low-Cost Universal Robot Teleoperation 框架
关注理由：涉及机器人与具身智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Demographic-Preserving Face Obfuscation via Constrained Latent Editing](https://arxiv.org/abs/2612.17895)
中文标题：Demographic-Preserving Face Obfuscation 通过 Constrained Latent Editing
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Qwen4-35B-A3B on One H100: A Deployment-Centric Analysis of a Hybrid Linear/Sparse-Attention Mixture-of-Experts Model](https://arxiv.org/abs/2612.17856)
中文标题：Qwen4-35B-A3B on One H100：A Deployment-Centric Analysis of a Hybrid Linear/Sparse-Attention Mixture-of-Experts Model
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038)
中文标题：ArcheOne-3D：落地 Any 3D Object in the Wild
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [EigenMark : Robust and Undetectable Image Watermarking](https://arxiv.org/abs/2612.19030)
中文标题：EigenMark：Robust 与 Undetectable Image Watermarking
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Containing Rogue AI Swarms with Defender Agents](https://arxiv.org/abs/2612.18956)
中文标题：Containing Rogue AI Swarms 结合 Defender Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model](https://arxiv.org/abs/2612.18943)
中文标题：Qwen-Image-2.1：A General，Fast，与 Strong Open Image Generation Foundation Model
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Agentic Intelligence at the Edge: Lifecycles, Orchestration, and System-Level Challenges](https://arxiv.org/abs/2612.18928)
中文标题：Agentic Intelligence at the Edge：Lifecycles，Orchestration，与 System-Level Challenges
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Beyond Single-Turn Safety: Evaluating Privacy and Documentation Boundaries in Multi-Turn Clinical AI Interactions](https://arxiv.org/abs/2612.18852)
中文标题：Beyond Single-Turn Safety：Evaluating Privacy 与 Documentation Boundaries in Multi-Turn Clinical AI Interactions
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification](https://arxiv.org/abs/2612.18826)
中文标题：Automated Brand Impersonation Detection through Proactive Domain Discovery 与 AI-Assisted Classification
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement](https://arxiv.org/abs/2612.18769)
中文标题：RSI-Compass：An Extensible 框架 面向 Evaluating Autonomous Research，Self-Improvement，与 Recursive Self-Improvement
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation](https://arxiv.org/abs/2612.18712)
中文标题：AAFT：Anatomy-Aware Federated Fine-Tuning 面向 Communication-Efficient VLM Adaptation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Segmento: Flexible In-Context Segmentation of 3D Biomedical Imaging Datasets](https://arxiv.org/abs/2612.18696)
中文标题：Segmento：Flexible In-Context Segmentation of 3D Biomedical Imaging Datasets
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Refusal Beyond Training Depth: Representation-Behavior Dissociation in Looped Language Models](https://arxiv.org/abs/2612.18672)
中文标题：Refusal Beyond Training Depth：Representation-Behavior Dissociation in Looped Language Models
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Missing Modality Is Not Vital: Bidirectional Shared-Coordinate Imputation for Robust RGB-IR Detection](https://arxiv.org/abs/2612.18659)
中文标题：Missing Modality Is Not Vital：Bidirectional Shared-Coordinate Imputation 面向 Robust RGB-IR Detection
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [How Far Can Draft Trees Go? Establishing and Approaching the Throughput Oracle in Speculative Decoding](https://arxiv.org/abs/2612.18604)
中文标题：How Far Can Draft Trees Go? Establishing 与 Approaching the Throughput Oracle in Speculative Decoding
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [ELDA: Repair-Free Autoregressive Generation of Gate-Level Circuit Graphs via Endpoint-Level Demand Assignment](https://arxiv.org/abs/2612.18592)
中文标题：ELDA：Repair-Free Autoregressive Generation of Gate-Level Circuit Graphs 通过 Endpoint-Level Demand Assignment
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
