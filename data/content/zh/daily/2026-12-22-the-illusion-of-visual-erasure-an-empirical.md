---
title: "让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力、提升模型推理、规划和验证能力"
date: "2026-12-22"
target_date: "2026-12-20"
actual_date: "2026-12-18"
fallback_from: "2026-12-20"
lang: "zh"
slug: "2026-12-22-the-illusion-of-visual-erasure-an-empirical"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "speech-audio", "systems", "training", "video-generation"]
topics: ["agents", "code", "data-engineering", "evaluation", "multimodal", "rag", "reasoning", "robotics", "safety", "speech-audio", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-22-the-illusion-of-visual-erasure-an-empirical-sources/"
generated_at: "2026-12-21T16:46:14.394530+00:00"
page_type: "brief"
candidate_count: 597
featured_count: 6
mentions_count: 20
featured_paper_titles: ["The Illusion of Visual Erasure: An Empirical Security Analysis of Image, Document, and Container Redaction Failures, and a Formal Framework for Safe Redaction", "Off the Record: Demystifying Multimodal Side-Channel Inference by Frontier Models", "iMS Priority: A Resilient Scheduler for Chains of Intelligent Microservices", "FlashTransducer: Memory-Efficient RNN-T with IO Awareness", "Conformal Preference Weighting for Label-Noise-Robust Direct Preference Optimization", "Physics-Based Multimodal Cardiac Image Synthesis"]
featured_paper_urls: ["https://arxiv.org/abs/2612.30426", "https://arxiv.org/abs/2612.29847", "https://arxiv.org/abs/2612.29803", "https://arxiv.org/abs/2612.31146", "https://arxiv.org/abs/2612.30959", "https://arxiv.org/abs/2612.30545"]
featured_paper_titles_zh: ["Illusion of Visual Erasure：An Empirical Security Analysis of Image，Document，与 Container Redaction Failures，与 a Formal 框架 面向 Safe Redaction", "非公开信息：由前沿模型揭示多模态旁路推理的奥秘", "iMS Priority：A Resilient Scheduler 面向 Chains of Intelligent Microservices", "FlashTransducer：具有 IO 感知的内存高效 RNN-T", "用于标签噪声鲁棒直接偏好优化的保形偏好加权", "基于物理的多模态心脏影像合成"]
---

# 让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力、提升模型推理、规划和验证能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>The Illusion of Visual Erasure: An Empirical Security Analysis of Image, Document, and Container Redaction Failures, and a Formal Framework for Safe Redaction (Aman Kumar)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.30426">2612.30426</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.30426">PDF</a></p>

中文标题：Illusion of Visual Erasure：An Empirical Security Analysis of Image，Document，与 Container Redaction Failures，与 a Formal 框架 面向 Safe Redaction

信号显示：视觉遮挡通常被视为不可逆的擦除边界：从业人员会模糊证件、马赛克处理面部、涂上半透明的黑色标记、在PDF中画上不透明的矩形，或裁剪敏感的屏幕区域。关键词：workflow、serving、code、open-source。代码/数据可用性需查看原文确认。

### 2. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Off the Record: Demystifying Multimodal Side-Channel Inference by Frontier Models (Yi Liu, Gelei Deng, Yutao Wu, Yuekang Li, Xiang Zheng, Cong Wang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.29847">2612.29847</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.29847">PDF</a></p>

中文标题：非公开信息：由前沿模型揭示多模态旁路推理的奥秘

信号显示：OpenAI的Skydive等实时人工智能助手的出现，引发了人们对人工智能能够从日常音频和视频中推断出什么的隐私担忧。关键词：inference、code、multimodal、search。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>iMS Priority: A Resilient Scheduler for Chains of Intelligent Microservices (Sajad H. Al Hamada, Arvind Krishnamurthy, Dongfang Zhao)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.29803">2612.29803</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.29803">PDF</a></p>

中文标题：iMS Priority：A Resilient Scheduler 面向 Chains of Intelligent Microservices

信号显示：LLM 代理将一个用户请求转换为一系列相互依赖的模型调用：一个 ReAct 循环、一次树搜索、一次多轮对话。关键词：agent、inference、serving、latency。代码/数据可用性需查看原文确认。

### 4. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>FlashTransducer: Memory-Efficient RNN-T with IO Awareness (Matthew Zhang, Conor Williams)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.31146">2612.31146</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.31146">PDF</a></p>

中文标题：FlashTransducer：具有 IO 感知的内存高效 RNN-T

信号显示：换能器模型在流式和低延迟自动语音识别（ASR）中无处不在，但众所周知，它们非常占用内存。关键词：latency、alignment、memory、speech。代码/数据可用性需查看原文确认。

### 5. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Conformal Preference Weighting for Label-Noise-Robust Direct Preference Optimization (Hussein M. Ali, Abdulhady Abas Abdulla, Moloud Abdar, Fatemeh Daneshfar, Mourad Oussalah)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.30959">2612.30959</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.30959">PDF</a></p>

中文标题：用于标签噪声鲁棒直接偏好优化的保形偏好加权

信号显示：直接偏好优化（DPO）及其不确定性感知变体假设附加到每个答案对的偏好标签是正确的。关键词：alignment、reasoning、verifier、math。代码/数据可用性需查看原文确认。

### 6. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Physics-Based Multimodal Cardiac Image Synthesis (Elias Stenhede, Eirik Fagerbakke, Joanna Sulkowska, Arian Ranjbar)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.30545">2612.30545</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.30545">PDF</a></p>

中文标题：基于物理的多模态心脏影像合成

信号显示：我们推出了CardioForger，这是一款快速的4D心脏模拟工具，采用基于物理的图像渲染器，其参数分布是从真实图像中学习而来。关键词：code、multimodal、synthetic data、fine-tuning。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Multiple frozen encoders with language nuisance projection and supervised contrastive alignment for cross-lingual face-voice association](https://arxiv.org/abs/2612.31077)
中文标题：具有语言干扰投影和监督式对比对齐的多个冻结编码器，用于跨语言面部-声音关联
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents](https://arxiv.org/abs/2612.31020)
中文标题：MosaicRec：Diagnosing Specification 落地 与 Set Construction in Recommendation Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [DeeperSWE: Same Repository, Deeper Tasks for Coding Agents](https://arxiv.org/abs/2612.30583)
中文标题：DeeperSWE：Same Repository，Deeper Tasks 面向 Coding Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding](https://arxiv.org/abs/2612.30433)
中文标题：VQ-LLMTS：Vector Quantization-based Large Language Models 面向 Time Series Forecasting 与 Understanding
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Patch-Bench: Evaluating Data and Privilege Minimization in Skill-Using Agents](https://arxiv.org/abs/2612.30302)
中文标题：Patch-Bench：Evaluating Data 与 Privilege Minimization in Skill-使用 Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Preserving Identity: A Near-Free Lunch in Ultra-Low-Rate Face Compression](https://arxiv.org/abs/2612.30169)
中文标题：保留身份：超低速率人脸压缩的近乎免费的午餐
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models](https://arxiv.org/abs/2612.29966)
中文标题：SafeDarwin：Anchored Evolution of Context-Conditioned Safety Memory 面向 Vision-Language Models
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection](https://arxiv.org/abs/2612.29963)
中文标题：隐藏在显而易见的片段中：通过组合环境注入越狱基于LVLM的具身智能体
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication](https://arxiv.org/abs/2612.31308)
中文标题：IoTAuth：A Secure 与 可扩展 框架 面向 Decentralized IoT Authentication
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device MoE Inference](https://arxiv.org/abs/2612.31103)
中文标题：Joint Runtime Optimization of Expert Count 与 Precision 面向 Efficient On-Device MoE Inference
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM](https://arxiv.org/abs/2612.30703)
中文标题：MiND-SLAM：一种可部署于微控制器的神经密集型SLAM
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Quantum Algorithms for Risk-Sensitive Bandits: Matching Upper and Lower Bounds for Quantum CVaR Estimation](https://arxiv.org/abs/2612.30689)
中文标题：Quantum Algorithms 面向 Risk-Sensitive Bandits：Matching Upper 与 Lower Bounds 面向 Quantum CVaR Estimation
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Aligning Flow Models with Pairwise Trajectory Optimization](https://arxiv.org/abs/2612.30285)
中文标题：通过成对轨迹优化使流体模型保持一致
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](https://arxiv.org/abs/2612.31362)
中文标题：空间智能：基础、架构、方法、应用和挑战
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration](https://arxiv.org/abs/2612.31243)
中文标题：从模糊到精确：通过基于模式的探索对自然语言政策进行消歧
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving](https://arxiv.org/abs/2612.31105)
中文标题：用于高效确定性LLM服务的填充感知自适应推测解码
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [CoTWatch: Activation Oracles as Chain-of-Thought Monitors](https://arxiv.org/abs/2612.30946)
中文标题：CoTWatch：作为“思维链”监视器的激活预言机
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [A four-branch contrastive learning framework for metabolite identification from tandem mass spectra](https://arxiv.org/abs/2612.30890)
中文标题：用于从串联质谱中鉴定代谢物的四分支对比学习框架
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Learning to Resist Poisoned Memories: An Empirical Analysis](https://arxiv.org/abs/2612.30670)
中文标题：学会抵御有毒记忆：一项实证分析
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation](https://arxiv.org/abs/2612.30647)
中文标题：压缩、选择和门控：迈向高效的医学影像去标注
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
