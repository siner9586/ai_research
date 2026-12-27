---
title: "提升模型推理、规划和验证能力、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性"
date: "2026-12-28"
target_date: "2026-12-26"
actual_date: "2026-12-24"
fallback_from: "2026-12-26"
lang: "zh"
slug: "2026-12-28-looped-weight-space-programming-llm-written-transformers"
summary: "今天主要跟进：提升模型推理、规划和验证能力、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "data-engineering", "evaluation", "interpretability", "multimodal", "rag", "reasoning", "robotics", "systems", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "interpretability", "multimodal", "rag", "reasoning", "robotics", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-28-looped-weight-space-programming-llm-written-transformers-sources/"
generated_at: "2026-12-27T16:55:15.830154+00:00"
page_type: "brief"
candidate_count: 494
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning", "Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss", "When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State", "Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning", "Reversing the Matthew Split in KV Retention", "Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation"]
featured_paper_urls: ["https://arxiv.org/abs/2612.41432", "https://arxiv.org/abs/2612.41406", "https://arxiv.org/abs/2612.41317", "https://arxiv.org/abs/2612.41298", "https://arxiv.org/abs/2612.41245", "https://arxiv.org/abs/2612.41191"]
featured_paper_titles_zh: ["循环权重空间编程：用于长算法推理的 LLM 编写的 Transformer", "最后位置的记忆：具有有界净损失的编码代理的存储记录", "When Can a Disconnected Agent Act? Budgeted Policy Leases 与 Safe Abstention Under Stale State", "利用生成式不确定性建模实现分布鲁棒的离线强化学习", "扭转 KV 留存率中的“马太效应”", "通过正交等价变换提高持续强化学习的可塑性"]
---

# 提升模型推理、规划和验证能力、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性

## 今天最值得跟进的方向

今天的高分论文主要指向：提升模型推理、规划和验证能力、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning (Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41432">2612.41432</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41432">PDF</a></p>

中文标题：循环权重空间编程：用于长算法推理的 LLM 编写的 Transformer

信号显示：大语言模型（LLM）解释算法的能力远胜于其自行在文本中执行算法的能力。关键词：rag、benchmark、code、program。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss (Mehmet Iscan)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41406">2612.41406</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41406">PDF</a></p>

中文标题：最后位置的记忆：具有有界净损失的编码代理的存储记录

信号显示：大语言模型（LLM）编码代理将早期问题的记录作为记忆检索。关键词：agent、memory、agents、Agents and Tool Use。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State (Muralidhar Kurni, Ramesh Krishnamaneni)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41317">2612.41317</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41317">PDF</a></p>

中文标题：When Can a Disconnected Agent Act? Budgeted Policy Leases 与 Safe Abstention Under Stale State

信号显示：AI 代理可能在没有当前权限的情况下离线规划，无法调用工具。关键词：agent、inference、safety、tool。代码/数据可用性需查看原文确认。

### 4. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning (Jiaqi Wen, Xi Chen, Laixi Shi, Jianyi Yang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41298">2612.41298</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41298">PDF</a></p>

中文标题：利用生成式不确定性建模实现分布鲁棒的离线强化学习

信号显示：分布鲁棒离线强化学习通过针对环境动态的不确定性集优化策略，来应对部署环境的分布偏移挑战。关键词：rag、deployment、evaluation、eval。代码/数据可用性需查看原文确认。

### 5. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Reversing the Matthew Split in KV Retention (GuoLi Wu, Zeyi Wen)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41245">2612.41245</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41245">PDF</a></p>

中文标题：扭转 KV 留存率中的“马太效应”

信号显示：当缓存超出其预算时，键值对将被逐出——这是长上下文服务中的常见做法。关键词：serving、compression、code、cache。代码/数据可用性需查看原文确认。

### 6. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation (Guodong Zheng, Qiyang Zhou, Enneng Yang, Sijie Yang, Yihan Chen, Yan Sun, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.41191">2612.41191</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.41191">PDF</a></p>

中文标题：通过正交等价变换提高持续强化学习的可塑性

信号显示：在持续强化学习（CRL）中，随着训练的进行，智能体的学习新任务的能力可能会逐渐下降，这种现象被称为可塑性丧失。关键词：agent、serving、training、rl。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching](https://arxiv.org/abs/2612.41238)
中文标题：漂移容易，解析困难：在语码转换下诊断和修正指令遵循
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling](https://arxiv.org/abs/2612.41046)
中文标题：一种Favorable Regime Between ODE 与 SDE 面向 Few-Step Diffusion Sampling
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence](https://arxiv.org/abs/2612.40944)
中文标题：通过校准的神经元级证据实现对大语言模型生成文本的代理稳健、无需训练的检测
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference](https://arxiv.org/abs/2612.40925)
中文标题：SAN：通过动态伙伴推理实现的风格自适应零样本协调
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents](https://arxiv.org/abs/2612.40874)
中文标题：如何让现有的实验室仪器实现自主运行？初探基于 KVM 的计算机使用代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Attention-Guided Multimodal Physiological Signal Fusion Network for Driver Cognitive Workload Recognition](https://arxiv.org/abs/2612.40852)
中文标题：用于驾驶员认知工作负荷识别的注意力引导多模态生理信号融合网络
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging](https://arxiv.org/abs/2612.40841)
中文标题：当多机构数据集聚合掩盖基础模型中类似快捷方式的行为时（医学影像）
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](https://arxiv.org/abs/2612.40834)
中文标题：WorldPACE：Physically Aligned Post-Training 面向 Reliable World Modeling
关注理由：涉及机器人与具身智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [EQ-ICS: Efficient and High-Quality Training-Free In-Context Segmentation](https://arxiv.org/abs/2612.40684)
中文标题：EQ-ICS：Efficient 与 High-Quality Training-Free In-Context Segmentation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652)
中文标题：在异质驾驶风格下推断反事实交通世界：一个多元交互式世界模型
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [The Xu-TGR Criteria for Artificial General Intelligence: From the Concept of Generality to a Minimal Benchmark Design for Quasi-AGI](https://arxiv.org/abs/2612.40545)
中文标题：徐-TGR 人工通用智能标准：从通用性概念到准 AGI 的最低基准设计
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?](https://arxiv.org/abs/2612.40532)
中文标题：WEDex：前沿模型能否在现实世界中控制两只灵巧的手？
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement](https://arxiv.org/abs/2612.40531)
中文标题：受限分块：通过推理时精化实现接触丰富的操作的在线策略优化
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [Titrate: Evaluating LLM agents with fewer executions](https://arxiv.org/abs/2612.40453)
中文标题：滴定：使用更少的执行次数评估 LLM 代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Robust LLM Unlearning against Multi-Turn Attacks via Test-Time Adaptation](https://arxiv.org/abs/2612.40435)
中文标题：通过测试时自适应实现针对多轮攻击的稳健 LLM 遗忘
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report](https://arxiv.org/abs/2612.40402)
中文标题：TriageGuard：引用证据的内存取证和加密恶意软件分类，以及抗注入 LLM 报告
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MulGeCa: Anchoring Scattered Semantic Representations to Physical Entities](https://arxiv.org/abs/2612.40363)
中文标题：MulGeCa：将分散的语义表征锚定到物理实体
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [ERA-Rail: Training-Free Rail-Surface Defect Segmentation with Independent Region Decoding and Conservative Selection](https://arxiv.org/abs/2612.40333)
中文标题：ERA-RAIl：采用独立区域解码和保守选择的无训练轨道表面缺陷分割
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](https://arxiv.org/abs/2612.40208)
中文标题：Make：多智能体语境转移下的分布鲁棒知识编辑
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images](https://arxiv.org/abs/2612.40152)
中文标题：“思维链”帮助多模态大语言模型看清降质图像
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
