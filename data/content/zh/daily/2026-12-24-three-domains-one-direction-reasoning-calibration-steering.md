---
title: "提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能"
date: "2026-12-24"
target_date: "2026-12-22"
actual_date: "2026-12-22"
fallback_from: ""
lang: "zh"
slug: "2026-12-24-three-domains-one-direction-reasoning-calibration-steering"
summary: "今天主要跟进：提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性、提升 RAG 检索和知识库问答可靠性。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "robotics", "systems", "training", "vision-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "robotics", "systems", "training", "vision-generation"]
sources_page: "/zh/daily/2026-12-24-three-domains-one-direction-reasoning-calibration-steering-sources/"
generated_at: "2026-12-23T16:26:36.858619+00:00"
page_type: "brief"
candidate_count: 605
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Three Domains, One Direction: Reasoning-Calibration Steering Transfers Across Domains", "InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification", "Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization", "Chip Design by Conversation: A 125 mm^2 NPU Array from RTL to Layout", "OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths", "SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN"]
featured_paper_urls: ["https://arxiv.org/abs/2612.36266", "https://arxiv.org/abs/2612.37219", "https://arxiv.org/abs/2612.37525", "https://arxiv.org/abs/2612.36377", "https://arxiv.org/abs/2612.37670", "https://arxiv.org/abs/2612.36200"]
featured_paper_titles_zh: ["三大领域，一个方向：跨领域的推理-校准指导迁移", "InfoGAInVLA：通过行动引导的多视图稀疏化最大化视觉信息增益", "Matched，but Where? Query-Conditioned Point Prediction 面向 3DGS-based Visual Localization", "Chip Design by Conversation：A 125 mm^2 NPU Array 来自 RTL to Layout", "OTLA：通过最优传输实现跨深度模型迁移的加权层对齐", "SkyWard：当无人机VLN中的局部几何形状失效时，学习视觉前瞻风险"]
---

# 提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能

## 今天最值得跟进的方向

今天的高分论文主要指向：提升模型推理、规划和验证能力、提升 RAG 检索和知识库问答可靠性、提升 RAG 检索和知识库问答可靠性。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Three Domains, One Direction: Reasoning-Calibration Steering Transfers Across Domains (Yung-Hsuan Yang, Wenyu Wang, Justin Tandon, Akhilesh Bitla, Kevin Zhu, Madhur Panwar, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.36266">2612.36266</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.36266">PDF</a></p>

中文标题：三大领域，一个方向：跨领域的推理-校准指导迁移

信号显示：激活引导使用从内部表征中提取的方向，在推理时修改模型的行为。关键词：rag、inference、alignment、benchmark。代码/数据可用性需查看原文确认。

### 2. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification (Wei Yao, Jing Xia, Ziwei Wang, Chuyao Wang, Shiyan Hu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.37219">2612.37219</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.37219">PDF</a></p>

中文标题：InfoGAInVLA：通过行动引导的多视图稀疏化最大化视觉信息增益

信号显示：视觉-语言-动作（VLA）模型已在机器人操作中得到广泛应用，但处理大量视觉标记会产生大量计算开销。关键词：rag、inference、serving、alignment。代码/数据可用性需查看原文确认。

### 3. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization (Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.37525">2612.37525</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.37525">PDF</a></p>

中文标题：Matched，but Where? Query-Conditioned Point Prediction 面向 3DGS-based Visual Localization

信号显示：3D 高斯溅射 (3DGS) 已成为一种强大的场景表示方法，可用于视觉定位，能够实现 2D 图像关键点与 3D 高斯基元之间的直接匹配，并可高效地渲染以优化姿态。关键词：rag、retrieval、compression、code。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Chip Design by Conversation: A 125 mm^2 NPU Array from RTL to Layout (Shaohua Dong)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.36377">2612.36377</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.36377">PDF</a></p>

中文标题：Chip Design by Conversation：A 125 mm^2 NPU Array 来自 RTL to Layout

信号显示：我们报告了一项由没有芯片设计背景的人士进行的芯片实施工作，该人士仅通过与大语言模型（Anthropic Claude Opus 5.5）聊天，仅使用开源工具来完成这项工作。关键词：code、open-source、tool、tools。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths (Lorenzo Benedetti, Simone Magistri, Aniello Panariello, Filippo Rinaldi, Angelo Porrello, Simone Calderara, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.37670">2612.37670</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.37670">PDF</a></p>

中文标题：OTLA：通过最优传输实现跨深度模型迁移的加权层对齐

信号显示：任务向量将任务特定的适应性编码为微调模型权重与预训练模型权重之间的逐层差异。关键词：rag、compression、alignment、code。代码/数据可用性需查看原文确认。

### 6. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN (Xiaoyu Zhai, Shuxiang Zhang, Zhuqing Wang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.36200">2612.36200</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.36200">PDF</a></p>

中文标题：SkyWard：当无人机VLN中的局部几何形状失效时，学习视觉前瞻风险

信号显示：明确的局部 3D 几何形状有助于空中视觉-语言模型判断附近的障碍物净空，但使用可靠的局部线索进行训练可以降低风险预测器在预测前方更远处的危险时对 RGB 的敏感性。关键词：latency、multimodal、vision-language、Multimodal Models。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570)
中文标题：用于超长视野智能体强化学习的焦点信用分配
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925)
中文标题：CoRe-WAM：Condition-Aligned Distillation 与 Recurrent Action Refinement 面向 Efficient World-Action Models
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization](https://arxiv.org/abs/2612.36846)
中文标题：R2Loc：Raster-与-Ray Geometry 面向 Feed-Forward UAV-to-Map Localization
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [CAPT: Cross-modal Anchored Prompt Tuning for Universal Cross-Domain Retrieval](https://arxiv.org/abs/2612.36840)
中文标题：CAPT：Cross-modal Anchored Prompt Tuning 面向 Universal Cross-Domain Retrieval
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344)
中文标题：How Much of Agent-基准 Progress Is Certifiable?
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation](https://arxiv.org/abs/2612.36321)
中文标题：SOPD-UIR：通过子轨迹策略内蒸馏实现生成式统一图像修复
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization](https://arxiv.org/abs/2612.36232)
中文标题：Confucius4-T3PO：通过帕累托策略优化实现同声传译
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](https://arxiv.org/abs/2612.36222)
中文标题：Intent2Query：来自 Natural Language Intent to Executable Spatiotemporal Queries 面向 Multi-Agent Trajectory Retrieval
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Distributional Residual Adaptation for Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.36204)
中文标题：用于开放词汇分词的分布残差自适应
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651)
中文标题：PurpAgent：将安全推理集成到编码代理中
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping](https://arxiv.org/abs/2612.37619)
中文标题：RAP：通过误差引导的早期停止实现分辨率感知世界模型规划
关注理由：涉及机器人与具身智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation](https://arxiv.org/abs/2612.37236)
中文标题：Diagnosing Target Preservation 面向 Reliable M基于 LLM 的 Referring Video Object Segmentation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FAQC-DETR:Foreground Prior-Guided Asymmetric Query Competition for Maritime Small Object Detection](https://arxiv.org/abs/2612.36696)
中文标题：FAQC-DETR：Foreground Prior-Guided Asymmetric Query Competition 面向 Maritime Small Object Detection
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](https://arxiv.org/abs/2612.36607)
中文标题：Skydive-Neo：开源原生全双工语音计算机使用代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](https://arxiv.org/abs/2612.36324)
中文标题：可审计的指标盲3D程序修复：组相关RL下的评估器泄露和弃权脆弱性
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FLEX: Online Polygon Exploration on Grids via Flow Matching](https://arxiv.org/abs/2612.36295)
中文标题：FLEX：通过流匹配在网格上进行在线多边形探索
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](https://arxiv.org/abs/2612.36225)
中文标题：ProcEvo：通过过程引导的归因实现自我演化的多智能体编排
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [SLoHa: A 4D Human Locomotion Dataset of Scene-constrained Large-object Handling via a Democratic Data Acquisition Solution](https://arxiv.org/abs/2612.36192)
中文标题：SLoHa：通过民主数据采集解决方案实现的场景受限大物体搬运 4D 人体运动数据集
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Agentic Optimization for Hardware-Aware Large Language Model Compression](https://arxiv.org/abs/2612.36110)
中文标题：面向硬件感知的超大规模语言模型压缩的代理优化
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744)
中文标题：Nested-MoE：Learning a Model Family Across Memory Budgets 来自 One Pretrained MoE
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
