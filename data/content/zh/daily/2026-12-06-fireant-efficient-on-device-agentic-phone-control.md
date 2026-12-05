---
title: "让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2026-12-06"
target_date: "2026-12-04"
actual_date: "2026-12-03"
fallback_from: "2026-12-04"
lang: "zh"
slug: "2026-12-06-fireant-efficient-on-device-agentic-phone-control"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "systems", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "systems", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-06-fireant-efficient-on-device-agentic-phone-control-sources/"
generated_at: "2026-12-05T16:16:35.519831+00:00"
page_type: "brief"
candidate_count: 711
featured_count: 6
mentions_count: 20
featured_paper_titles: ["FireAnt: Efficient on-device agentic phone control", "Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations", "RAPID: How to distill models in-domain (fast)", "Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents", "Meta-IMSC: Implicit Masking-enhanced Fast-adaptation OFDM Semantic Communication System with Meta-learning", "MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine"]
featured_paper_urls: ["https://arxiv.org/abs/2612.06285", "https://arxiv.org/abs/2612.06202", "https://arxiv.org/abs/2612.06138", "https://arxiv.org/abs/2612.06137", "https://arxiv.org/abs/2612.05952", "https://arxiv.org/abs/2612.05872"]
featured_paper_titles_zh: ["FireAnt：高效的设备端代理式手机控制", "Compose：Orchestrating Coding Agents 面向 Large-Scale Multi-Repository Code Migrations", "RAPID：如何在域内蒸馏模型（快速）", "信号而非判决：针对使用工具的Agent的状态化运行时保护", "Meta-IMSC：基于元学习的隐式掩码增强型快速自适应OFDM语义通信系统", "MedDM-Bench：Multimodal 评测 of Decision Models in Medicine"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>FireAnt: Efficient on-device agentic phone control (Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.06285">2612.06285</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.06285">PDF</a></p>

中文标题：FireAnt：高效的设备端代理式手机控制

信号显示：大多数关于自主手机控制的研究都将效率视为仅与代理设计相关的问题：缩小或加速策略，同时保留其所处的环境——几乎总是以图形用户界面 (GUI) 为主的真实应用程序，通过屏幕截图和视觉-语言模型驱动。关键词：agent、deployment、latency、safety。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations (Pantazis Deligiannis, Rahee Ghosh Peshawaria, Gabriela Martinez Sanchez, Galen Hunt)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.06202">2612.06202</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.06202">PDF</a></p>

中文标题：Compose：Orchestrating Coding Agents 面向 Large-Scale Multi-Repository Code Migrations

信号显示：随着平台、依赖项和架构要求的变化，代码迁移会反复发生，而在旧代码中进行迁移成本高昂。关键词：agent、code、open-source、agents。代码/数据可用性需查看原文确认。

### 3. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>RAPID: How to distill models in-domain (fast) (Felix B. Mueller, Jan F. Meier, Alexander Ecker, Timo Lüddecke)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.06138">2612.06138</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.06138">PDF</a></p>

中文标题：RAPID：如何在域内蒸馏模型（快速）

信号显示：视觉基础模型提供了强大的通用功能，但其规模和计算要求使其在许多现实世界的部署中不切实际。关键词：serving、deployment、evaluation、code。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents (Tiancheng Zhu, Mingjie Chen, Mingxue Zhang, Tian Gao, Rui Yang, Yuxuan Xi, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.06137">2612.06137</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.06137">PDF</a></p>

中文标题：信号而非判决：针对使用工具的Agent的状态化运行时保护

信号显示：使用工具的代理在不同的风险容忍度下运行多步工作流，但现有的监控机制将上下文处理与判决生成耦合在一起：不断增长或被截断的转录会放弃早期约束并引发误报，而缓慢的自回归解码。关键词：agent、workflow、deployment、compression。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Meta-IMSC: Implicit Masking-enhanced Fast-adaptation OFDM Semantic Communication System with Meta-learning (Mingtong Zhang, Haixia Zhang, Dongfeng Yuan)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.05952">2612.05952</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.05952">PDF</a></p>

中文标题：Meta-IMSC：基于元学习的隐式掩码增强型快速自适应OFDM语义通信系统

信号显示：语义通信正成为6G愿景的关键使能技术，而正交频分复用（OFDM）则是其实际部署的代表性方案。关键词：rag、deployment、code、api。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine (Yunhao Bai, Zhongwei Qiu, Guangyu Guo, Wenqi Zhong, Juntao Jiang, Qinji Yu, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.05872">2612.05872</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.05872">PDF</a></p>

中文标题：MedDM-Bench：Multimodal 评测 of Decision Models in Medicine

信号显示：决策模型一次性将输入和预定义选项直接映射到概率，为时间紧迫的临床护理提供亚秒级响应。关键词：rag、latency、evaluation、benchmark。代码/数据可用性需查看原文确认。

## 其他值得关注
- [StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.06134)
中文标题：StageGate-RSI：Stage-Decoupled Attribution 与 Statistically Gated Recursive Self-Improvement 面向 Agentic Vulnerability Discovery
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation](https://arxiv.org/abs/2612.06105)
中文标题：DuetCrafter：使用几何工具进行自主混合 3D 建模，以生成高保真网格
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Diagnosing State Validity in Agent-Generated Code](https://arxiv.org/abs/2612.05893)
中文标题：诊断代理生成的代码中的状态有效性
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B](https://arxiv.org/abs/2612.05890)
中文标题：推理配置能恢复多少权重空间编辑的增益？对Qwen3.5-0.8B的预先注册检查
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Big Data Architecture for Large Organizations:Incorporating Generative AI and Agentic AI](https://arxiv.org/abs/2612.05877)
中文标题：Big Data Architecture 面向 Large Organizations：Incorporating Generative AI 与 Agentic AI
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems](https://arxiv.org/abs/2612.05834)
中文标题：HAFAR：Hallucination-Aware Filtering 与 Augmentation Refinement 面向 LLM-Augmented Recommender Systems
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Learning Task Completion: Unified Training for VLA and Egocentric Video](https://arxiv.org/abs/2612.05789)
中文标题：学习任务完成：VLA 和以自我为中心的视频统一培训
关注理由：涉及视觉与图像生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift](https://arxiv.org/abs/2612.05740)
中文标题：在真实偏移下，合成损坏低估了类别一致性故障
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling](https://arxiv.org/abs/2612.05727)
中文标题：A2O：用于仅视觉语义 3D 占用自动标注的资产到占用
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice](https://arxiv.org/abs/2612.05720)
中文标题：ARISE：了解故障模式并改善RLT在实践中的表现
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference](https://arxiv.org/abs/2612.05696)
中文标题：SVIPE：Sequentially Verified Prior Elicitation 面向 Guaranteed Knowledge-Driven Bayesian Inference
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?](https://arxiv.org/abs/2612.05675)
中文标题：Dream-Folding-Bench：编码代理能否自行折叠蛋白质？
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt](https://arxiv.org/abs/2612.05667)
中文标题：一种Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Unimodal, Calibrated, and Order-Aware: A Deep Architecture for Reliable Ordinal Regression](https://arxiv.org/abs/2612.05653)
中文标题：单峰、校准和有序感知：一种用于可靠有序回归的深度架构
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649)
中文标题：ICE：One Input Corrector 面向 Many Frozen Models Across Unseen Domains
关注理由：涉及数据工程中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638)
中文标题：一个记忆，三种接口：用于共享世界记忆的对齐潜在代码以及容量-干扰极限
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs](https://arxiv.org/abs/2612.05634)
中文标题：DriveSink：用于驱动MLLM的视觉令牌压缩，带注意力汇补偿
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures](https://arxiv.org/abs/2612.05633)
中文标题：一种评测 框架 面向 Agentic AI in Manufacturing Standard Operation 与 Maintenance Procedures
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Unified Physical-Digital Face Security across Lossy Channels](https://arxiv.org/abs/2612.05590)
中文标题：跨有损信道的统一物理-数字面部安全
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA](https://arxiv.org/abs/2612.05580)
中文标题：选择有意义的图像：全球和本地视觉线索在EQA中的重要性
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
