---
title: "增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2027-01-02"
target_date: "2026-12-31"
actual_date: "2026-12-31"
fallback_from: ""
lang: "zh"
slug: "2027-01-02-serving-0-5-on-one-intel-arc"
summary: "今天主要跟进：增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。"
tags: ["agents", "code", "data-engineering", "evaluation", "rag", "reasoning", "safety", "systems", "training"]
topics: ["agents", "code", "data-engineering", "evaluation", "rag", "reasoning", "safety", "systems", "training"]
sources_page: "/zh/daily/2027-01-02-serving-0-5-on-one-intel-arc-sources/"
generated_at: "2027-01-01T16:26:47.498912+00:00"
page_type: "brief"
candidate_count: 534
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes", "Driving Through Wildfire Smoke: Closed-Loop Benchmarking and Failure Diagnosis of Vision-Language-Action Models for Autonomous Driving", "Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility", "EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models", "Progress-Aware Action Generation and Selection for Web Agents", "MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting"]
featured_paper_urls: ["https://arxiv.org/abs/2612.50598", "https://arxiv.org/abs/2612.49912", "https://arxiv.org/abs/2612.49577", "https://arxiv.org/abs/2612.50633", "https://arxiv.org/abs/2612.49652", "https://arxiv.org/abs/2612.50197"]
featured_paper_titles_zh: ["Serving π0.5 on One Intel Arc Pro B70：Accuracy，Latency 与 Moving Scenes", "穿行于野火烟雾之中：针对自动驾驶的视觉-语言-行动模型的闭环基准测试与故障诊断", "Activation Probe-Guided Soft-Tokens 面向 CBRNE Safety 与 Scientific Utility", "EasyMem：Making Long-Term Conversational Memory Easier 面向 Smaller Language Models", "Progress-Aware Action Generation 与 Selection 面向 Web Agents", "MAGE：Matrix-Weighted Attention Graph Energies 面向 LLM Family Fingerprinting"]
---

# 增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes (Marcin Spoczynski, Selvakumar Panneer, Alexander Heinecke)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50598">2612.50598</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50598">PDF</a></p>

中文标题：Serving π0.5 on One Intel Arc Pro B70：Accuracy，Latency 与 Moving Scenes

信号显示：π0.5 等视觉-语言-行动（VLA）策略在 NVIDIA GPU 上得到报告，并在推理过程中暂停世界的情况下进行评估。关键词：inference、serving、latency、vision-language。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Driving Through Wildfire Smoke: Closed-Loop Benchmarking and Failure Diagnosis of Vision-Language-Action Models for Autonomous Driving (Parthib Roy, Wesley Maia, Ross Greer)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.49912">2612.49912</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.49912">PDF</a></p>

中文标题：穿行于野火烟雾之中：针对自动驾驶的视觉-语言-行动模型的闭环基准测试与故障诊断

信号显示：在野火烟雾中驾驶的真实数据很少，在这种条件下进行测试会使驾驶员面临风险。关键词：benchmark、code、vision-language、eval。代码/数据可用性需查看原文确认。

### 3. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility (Shaona Ghosh, Jatin Nainani, Neehar Kondapaneni, Michael Pearce, Siddharth Boppana, Archa Jain, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.49577">2612.49577</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.49577">PDF</a></p>

中文标题：Activation Probe-Guided Soft-Tokens 面向 CBRNE Safety 与 Scientific Utility

信号显示：针对化学、生物、放射性、核和爆炸物（CBRNE）滥用的保障措施必须阻止有害援助，同时维护合法的科学工作。关键词：inference、serving、latency、safety。代码/数据可用性需查看原文确认。

### 4. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models (Beichen Huang, Zongxi Li, Haoran Xie)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50633">2612.50633</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50633">PDF</a></p>

中文标题：EasyMem：Making Long-Term Conversational Memory Easier 面向 Smaller Language Models

信号显示：现有的对话记忆架构在历史重写、检索规划和精确推理方面严重依赖强大的大语言模型。关键词：rag、retrieval、alignment、code。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Progress-Aware Action Generation and Selection for Web Agents (Joonhyun Jeong, Gilhyun Nam, Yeonsung Jung, Eunho Yang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.49652">2612.49652</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.49652">PDF</a></p>

中文标题：Progress-Aware Action Generation 与 Selection 面向 Web Agents

信号显示：尽管大语言模型近来取得了进展，但最先进的 Web 代理仍存在较高的失败率，并且在各种 Web 环境中仍落后于人类的表现。关键词：agent、benchmark、code、agents。代码/数据可用性需查看原文确认。

### 6. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting (Taekyun Lee, Chanyeong Jeong, Younho Jin, Hyo-Sung Ahn)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50197">2612.50197</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50197">PDF</a></p>

中文标题：MAGE：Matrix-Weighted Attention Graph Energies 面向 LLM Family Fingerprinting

信号显示：大语言模型（LLM）开发过程的透明度有限，因此需要进行溯源分析，以区分独立开发的模型和衍生模型。关键词：code、fine-tuning、post-training、training。代码/数据可用性需查看原文确认。

## 其他值得关注
- [LaMR: Latent Memory for Long-Horizon Recommendation Agents](https://arxiv.org/abs/2612.50101)
中文标题：LaMR：Latent Memory 面向 Long-Horizon Recommendation Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [PassFlow: Serving Looped LMs One Pass at a Time](https://arxiv.org/abs/2612.49994)
中文标题：PassFlow：一次一轮地为循环语言模型提供服务
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [Sensitive Benchmark, Inert Patches: A Positive-Controlled Replay of Budgeted LLM Agents for Repository Performance Optimization](https://arxiv.org/abs/2612.49863)
中文标题：Sensitive 基准，Inert Patches：A Positive-Controlled Replay of Budgeted LLM Agents 面向 Repository Performance Optimization
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Where on Earth Was That? Aligning Maps through Time](https://arxiv.org/abs/2612.49766)
中文标题：那到底是在地球上的哪个地方？跨越时间的地图对齐
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](https://arxiv.org/abs/2612.51095)
中文标题：Generalization Under Imperfect Geometry：An Empirical Study of 基于 LLM 的 Robot Coding Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments](https://arxiv.org/abs/2612.51073)
中文标题：PersonalOSWorld：基准ing Persistent Personal Agents in Real Computer Environments
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Circular Topological Transforms: Geometric Chirality with Completeness](https://arxiv.org/abs/2612.51048)
中文标题：圆环拓扑变换：具有完备性的几何手性
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents](https://arxiv.org/abs/2612.51000)
中文标题：SuperMem：Omni-Native Super-Hypergraph Memory 面向 LLM Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning](https://arxiv.org/abs/2612.50992)
中文标题：OmniPlex-RL：Context Compaction 面向 Native Omni-Modal Agentic Reinforcement Learning
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [EviFix: Strategy-Constrained Evidence Reasoning for Automated Vulnerability Repair](https://arxiv.org/abs/2612.50929)
中文标题：EviFix：Strategy-Constrained Evidence Reasoning 面向 Automated Vulnerability Repair
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents](https://arxiv.org/abs/2612.50913)
中文标题：从未来归来：基于模拟的远见，助力大语言模型（LLM）代理做出具有深远影响的决策
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CulturalScenes: Do Image Generators Respect Local Cultural Norms?](https://arxiv.org/abs/2612.50873)
中文标题：文化场景：图像生成器是否尊重当地文化规范？
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [The Gauge of Low-Precision Fast Matrix Multiplication](https://arxiv.org/abs/2612.50850)
中文标题：低精度快速矩阵乘法的度量
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [PHAME: Polar Hierarchical Adaptive Multi-task Encoder for Joint 3D Detection and Occupancy Prediction](https://arxiv.org/abs/2612.50817)
中文标题：PHAME：Polar Hierarchical Adaptive Multi-task Encoder 面向 Joint 3D Detection 与 Occupancy Prediction
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Graph-in-the-loop inference decouples graph fidelity from language-model scale at two model sizes](https://arxiv.org/abs/2612.50801)
中文标题：图参与式推理在两种模型规模下将图保真度与语言模型规模解耦
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FRAC: Global-Local Evidence Fusion With Relation-Aware Signed Residual Correction for Low-Altitude Referring Remote Sensing Image Segmentation](https://arxiv.org/abs/2612.50793)
中文标题：FRAC：用于低空参照遥感图像分割的具有关系感知有符号残差校正的全局-局部证据融合
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Robustness from Execution Structure in Learning-Augmented Non-Clairvoyant Scheduling](https://arxiv.org/abs/2612.50772)
中文标题：在学习增强型非先知调度中，执行结构带来的稳健性
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees](https://arxiv.org/abs/2612.50728)
中文标题：LFO-BTG：一种符号连接方法，通过第一性原理技能和类型化行为树将概率性 VLM 规划与执行解耦
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks](https://arxiv.org/abs/2612.50677)
中文标题：使用智能体的帕累托优化：两种材料设计任务中奖励表示的比较
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure](https://arxiv.org/abs/2612.50644)
中文标题：基准衡量什么以及它们遗漏了什么：作为技术和治理基础设施的LLM评估
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
