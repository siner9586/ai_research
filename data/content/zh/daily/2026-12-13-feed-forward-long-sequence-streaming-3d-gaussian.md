---
title: "提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力"
date: "2026-12-13"
target_date: "2026-12-11"
actual_date: "2026-12-10"
fallback_from: "2026-12-11"
lang: "zh"
slug: "2026-12-13-feed-forward-long-sequence-streaming-3d-gaussian"
summary: "今天主要跟进：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力。"
tags: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "systems"]
topics: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "systems"]
sources_page: "/zh/daily/2026-12-13-feed-forward-long-sequence-streaming-3d-gaussian-sources/"
generated_at: "2026-12-12T16:36:31.560764+00:00"
page_type: "brief"
candidate_count: 587
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval", "PhysHow: Grounding Procedural Knowledge into Physical Experience", "Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts", "Random Splits Overstate Knowledge Tracing", "Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection", "MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents"]
featured_paper_urls: ["https://arxiv.org/abs/2612.17335", "https://arxiv.org/abs/2612.17324", "https://arxiv.org/abs/2612.17306", "https://arxiv.org/abs/2612.17303", "https://arxiv.org/abs/2612.17247", "https://arxiv.org/abs/2612.17174"]
featured_paper_titles_zh: ["具有令牌记忆检索的前馈长序列流式 3D 高斯溅射", "PhysHow：落地 Procedural Knowledge into Physical Experience", "人工智能水域上的迷雾：善意初衷，意外后果。通过表征转变实现人工智能对齐的视角", "随机分割夸大了知识追踪", "用于可解释性心律失常检测的分层门控脉冲神经网络", "MM-SkillBench & MM-SkillRouter：基准ing 与 Routing Multimodal Skills 面向 Agents"]
---

# 提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力

## 今天最值得跟进的方向

今天的高分论文主要指向：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升模型推理、规划和验证能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval (Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17335">2612.17335</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17335">PDF</a></p>

中文标题：具有令牌记忆检索的前馈长序列流式 3D 高斯溅射

信号显示：流式前馈 3D 高斯溅射 (3DGS) 处理一系列输入图像，在新观测数据到达时，能够对长序列和场景更新进行可扩展的重建。关键词：retrieval、alignment、code、memory。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>PhysHow: Grounding Procedural Knowledge into Physical Experience (Jieneng Chen, Ruihong Shen, Chengxin Qian, Evans Han, Haowen Zhou, Sean Wu, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17324">2612.17324</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17324">PDF</a></p>

中文标题：PhysHow：落地 Procedural Knowledge into Physical Experience

信号显示：编码代理的改进速度很快，因为每个软件任务都可以通过运行其测试来进行检查。关键词：agent、rag、safety、evaluation。代码/数据可用性需查看原文确认。

### 3. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts (Augusto Camargo)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17306">2612.17306</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17306">PDF</a></p>

中文标题：人工智能水域上的迷雾：善意初衷，意外后果。通过表征转变实现人工智能对齐的视角

信号显示：人工智能对齐既包括使系统遵循预期目标，也包括决定应由谁的意图和价值观来指导系统。关键词：alignment、safety、evaluation、risk。代码/数据可用性需查看原文确认。

### 4. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Random Splits Overstate Knowledge Tracing (Haiwei Yu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17303">2612.17303</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17303">PDF</a></p>

中文标题：随机分割夸大了知识追踪

信号显示：知识追踪（KT）模型预测学习者是否会正确回答下一个问题。关键词：evaluation、benchmark、code、eval。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection (Rahul Pemmaraju, Anshul Voleti, Aaron D Milstein)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17247">2612.17247</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17247">PDF</a></p>

中文标题：用于可解释性心律失常检测的分层门控脉冲神经网络

信号显示：虽然深度学习算法在自动心律失常检测方面取得了令人瞩目的表现，但它们通常需要大量计算资源，因此不适合用于持续的设备端监测。关键词：rag、database、memory、Retrieval and RAG。代码/数据可用性需查看原文确认。

### 6. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>MM-SkillBench &amp; MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents (Siqi Wan, Jingwen Chen, Yehao Li, Yingwei Pan, Ting Yao, Tao Mei)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.17174">2612.17174</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.17174">PDF</a></p>

中文标题：MM-SkillBench & MM-SkillRouter：基准ing 与 Routing Multimodal Skills 面向 Agents

信号显示：客服代表的绩效越来越依赖于理解、选择和重复使用外部技能的能力。关键词：agent、rag、retrieval、evaluation。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Predictive Dual Ascent for Safe Reinforcement Learning](https://arxiv.org/abs/2612.17100)
中文标题：用于安全强化学习的预测性双重上升法
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071)
中文标题：DriveVerse：Agentic Driving World Modeling 面向 Generation，Simulation 与 评测
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [StackEvolve: Autonomous Optimization of AI Systems with Coding Agents](https://arxiv.org/abs/2612.16914)
中文标题：StackEvolve：使用编码代理自主优化 AI 系统
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Hypersphere-Aware Modality Decomposition in Vision-Language Joint Embedding Space](https://arxiv.org/abs/2612.16796)
中文标题：视觉-语言联合嵌入空间中的超球面感知模态分解
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FragMCTS: Fragment-Constrained LLM Sampling Guided by MCTS for Multi-Objective Molecule Generation](https://arxiv.org/abs/2612.16789)
中文标题：FragMCTS：Fragment-Constrained LLM Sampling Guided by MCTS 面向 Multi-Objective Molecule Generation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation](https://arxiv.org/abs/2612.16742)
中文标题：当增益在标尺中时：标准、抽样和模型：量化训练后和代理评估中的测量敏感性
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [GeoFocus: Reallocating Visual Tokens to Where MLLMs Look for Training-Free Ultra-High-Resolution Remote Sensing VQA](https://arxiv.org/abs/2612.16608)
中文标题：GeoFocus：Reallocating Visual Tokens to Where MLLMs Look 面向 Training-Free Ultra-High-Resolution Remote Sensing VQA
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked](https://arxiv.org/abs/2612.16607)
中文标题：串通是一种博弈：LLM 智能体从第一天起就结成卡特尔，且无人要求
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Robust 3D Spatial Reasoning under Point-Cloud Degradation: From Diagnosis to Geometry-Anchored Visual Token Restoration](https://arxiv.org/abs/2612.16572)
中文标题：点云退化下的稳健 3D 空间推理：从诊断到几何锚定视觉标记恢复
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541)
中文标题：LEO-Gaussian：Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting 面向 Continuous-Time Tomographic Reconstruction
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SAHM: Semantic Arabic Hybrid Model for Optimized Query Expansion](https://arxiv.org/abs/2612.16540)
中文标题：SAHM：Semantic Arabic Hybrid Model 面向 Optimized Query Expansion
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [One Model, Two Query Worlds: Unifying Keyword and Natural-Language Query Understanding at NetEase Cloud Music](https://arxiv.org/abs/2612.16518)
中文标题：一个模型，两个查询世界：网易云音乐统一关键词和自然语言查询理解
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Trans-KV: Geometry-Decoupled Dual-Regime Streaming Quantization for Heterogeneous Long-Context KV Caches](https://arxiv.org/abs/2612.16389)
中文标题：Trans-KV：Geometry-Decoupled Dual-Regime Streaming Quantization 面向 Heterogeneous Long-Context KV Caches
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Auditing Biological Plausibility Claims in Neural Architectures with Structural--Functional Connectomic Assays](https://arxiv.org/abs/2612.16348)
中文标题：使用结构-功能连接组学分析审核神经架构中的生物学合理性主张
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [From Change Captions to Semantic Tags: Multi-Task Change Understanding in Remote Sensing](https://arxiv.org/abs/2612.16338)
中文标题：从变化字幕到语义标签：遥感中的多任务变化理解
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence](https://arxiv.org/abs/2612.16318)
中文标题：LingSante-3.1-flash：拓展医疗智能的疆界
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Scale or Scrutiny? Evaluating a Conversational Fact-Checking Assistant with LLM Simulators and Professional Fact-Checkers](https://arxiv.org/abs/2612.16303)
中文标题：规模还是细致？使用大语言模型模拟器和专业事实核查员评估对话式事实核查助手
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [BRepAssemblyLLM: Reasoning over BReps for Executable CAD Assembly](https://arxiv.org/abs/2612.16240)
中文标题：BRepAssemblyLLM：Reasoning over BReps 面向 Executable CAD Assembly
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Adaptive Arbitration in Command Space for Target Following Under Passability Mismatch](https://arxiv.org/abs/2612.16210)
中文标题：在通行性不匹配情况下，针对目标跟随的命令空间自适应仲裁
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Understanding Business Values and Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance](https://arxiv.org/abs/2612.16198)
中文标题：Understanding Business Values 与 Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
