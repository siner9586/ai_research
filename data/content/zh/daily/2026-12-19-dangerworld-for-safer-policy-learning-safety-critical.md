---
title: "改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性"
date: "2026-12-19"
target_date: "2026-12-17"
actual_date: "2026-12-17"
fallback_from: ""
lang: "zh"
slug: "2026-12-19-dangerworld-for-safer-policy-learning-safety-critical"
summary: "今天主要跟进：改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "evaluation", "rag", "robotics", "speech-audio", "systems", "training", "video-generation"]
topics: ["agents", "code", "evaluation", "rag", "robotics", "speech-audio", "systems", "training", "video-generation"]
sources_page: "/zh/daily/2026-12-19-dangerworld-for-safer-policy-learning-safety-critical-sources/"
generated_at: "2026-12-18T16:11:37.117637+00:00"
page_type: "brief"
candidate_count: 659
featured_count: 6
mentions_count: 20
featured_paper_titles: ["DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies", "Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction", "Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill", "Entropy-Weighted Window Coverage for Auditing Language Model Watermarks", "Tail2Drive: A Collaborative Benchmark for Long-Tail Driving", "Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling"]
featured_paper_urls: ["https://arxiv.org/abs/2612.29367", "https://arxiv.org/abs/2612.28983", "https://arxiv.org/abs/2612.27668", "https://arxiv.org/abs/2612.29372", "https://arxiv.org/abs/2612.29206", "https://arxiv.org/abs/2612.28948"]
featured_paper_titles_zh: ["用于更安全策略的危险世界：学习安全关键型世界模型，以实现更安全的自动驾驶策略", "Pelican-Sim 2.0：A Unified World Model Simulator 面向 Open-World Embodied Interaction", "Governing an AI-Built 评测：A Controlled Study of the audit-xls Agent Skill", "用于审计语言模型水印的熵加权窗口覆盖率", "Tail2Drive：A Collaborative 基准 面向 Long-Tail Driving", "Omni-PsyBench：基准ing Counseling Competence of Text 与 Speech Language Models over Multi-Session Counseling"]
---

# 改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性

## 今天最值得跟进的方向

今天的高分论文主要指向：改进图像生成、视觉理解和可控渲染、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 改进图像生成、视觉理解和可控渲染

<p class="paper-meta-line"><span>DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies (Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.29367">2612.29367</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.29367">PDF</a></p>

中文标题：用于更安全策略的危险世界：学习安全关键型世界模型，以实现更安全的自动驾驶策略

信号显示：世界模型提供了一种可扩展的方法，用于生成自动驾驶场景，以进行策略训练和评估。关键词：safety、evaluation、benchmark、fine-tuning。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction (Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.28983">2612.28983</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.28983">PDF</a></p>

中文标题：Pelican-Sim 2.0：A Unified World Model Simulator 面向 Open-World Embodied Interaction

信号显示：扩展具身智能需要与物理世界进行广泛的互动，但收集机器人的经验并在真实环境中反复执行候选行为仍然成本高昂。关键词：agent、alignment、code、memory。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill (Gregory M. Ruddell)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.27668">2612.27668</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.27668">PDF</a></p>

中文标题：Governing an AI-Built 评测：A Controlled Study of the audit-xls Agent Skill

信号显示：随着人工智能编码代理承担越来越多的实施工作，工程师的主要任务从编写代码转变为提前指定行为并证明行为已实现。关键词：agent、evaluation、code、coding。代码/数据可用性需查看原文确认。

### 4. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Entropy-Weighted Window Coverage for Auditing Language Model Watermarks (Jun Yang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.29372">2612.29372</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.29372">PDF</a></p>

中文标题：用于审计语言模型水印的熵加权窗口覆盖率

信号显示：滑动窗口水印将一个密钥与前面的 $L$ 个标记进行哈希运算，以对候选的下一个标记进行评分：生成器偏好高分，而检测器则标记分数对齐后 $p$ 值低于 $α$ 的段落。关键词：rag、serving、alignment、Retrieval and RAG。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Tail2Drive: A Collaborative Benchmark for Long-Tail Driving (Éloi Zablocki, Elias Ramzi, Ellington Kirby, Amaia Cardiel, Monika Wysoczanska, Alexandre Boulch, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.29206">2612.29206</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.29206">PDF</a></p>

中文标题：Tail2Drive：A Collaborative 基准 面向 Long-Tail Driving

信号显示：目前，驾驶策略在闭环基准上的得分已接近特权专家，但这些得分很少能说明它们如何处理罕见情况。关键词：agent、rag、safety、benchmark。代码/数据可用性需查看原文确认。

### 6. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling (Shihao Xu, Mingcong Zuo, Xinying Zhang, Zhenlin Zhang, Jiani Cheng, Wenbo Wang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.28948">2612.28948</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.28948">PDF</a></p>

中文标题：Omni-PsyBench：基准ing Counseling Competence of Text 与 Speech Language Models over Multi-Session Counseling

信号显示：大语言模型（LLM）正被越来越多地用于心理健康支持。关键词：safety、evaluation、benchmark、code。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Anchor-Conditioned On-Policy Distillation for Concept Erasure in Text-to-Image Generative Models](https://arxiv.org/abs/2612.28284)
中文标题：用于文本到图像生成模型中概念擦除的锚点条件策略内蒸馏
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Koopman-Guided Diffusion for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2612.28221)
中文标题：Koopman-Guided Diffusion 面向 Probabilistic Time Series Forecasting
关注理由：涉及视频生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Seeing Around Occlusions: Steering Video Diffusion with Geometric Anchors for Training-Free Stereo Video Synthesis](https://arxiv.org/abs/2612.28176)
中文标题：看穿遮挡：使用几何锚点引导视频扩散，实现无需训练的立体视频合成
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Evaluating the epidemiological fidelity of LLM-generated synthetic cardiovascular cohorts: A multi-country benchmarking study](https://arxiv.org/abs/2612.27883)
中文标题：评估LLM生成的心血管合成队列的流行病学忠实度：一项多国基准研究
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](https://arxiv.org/abs/2612.27733)
中文标题：可用性不等同于授权：代理型商业中的未经授权的权益消费
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [EMCoP: Efficient Multi-Task Cooperative Perception](https://arxiv.org/abs/2612.29142)
中文标题：EMCoP：高效多任务协同感知
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](https://arxiv.org/abs/2612.29125)
中文标题：CuVerFlo：An Agentic Harness 面向 Generating Formally Verified Rust CUDA Kernels
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Robuster SAM: Robustifying Segment Anything through Attack-Conditioned Low-Rank Capacity Allocation](https://arxiv.org/abs/2612.29075)
中文标题：更稳健的 SAM：通过攻击条件下的低秩容量分配来增强“Segment Anything”的稳健性
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Cov-EPLB: Covariance-Aware Expert Parallel Load Balancing](https://arxiv.org/abs/2612.28972)
中文标题：Cov-EPLB：协方差感知专家并行负载均衡
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](https://arxiv.org/abs/2612.28911)
中文标题：“刀剑神域”项目技术报告：打造 ALICE，一款具备长期记忆和表达性语音的模块化全双工 AI 伴侣
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Energy-Calibrated Task-Oriented Communication for Cooperative Multi-UAV Edge Inference](https://arxiv.org/abs/2612.28386)
中文标题：面向任务的能量校准通信，用于协同多无人机边缘推理
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [UniPLM: Unified Physical Language Model for Autonomous Driving](https://arxiv.org/abs/2612.28074)
中文标题：UniPLM：Unified Physical Language Model 面向 Autonomous Driving
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use](https://arxiv.org/abs/2612.28037)
中文标题：小语言模型在工作中能学到多少东西？衡量笔记、检索和 LoRA 在工具使用方面的学习潜力
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [What Makes a Watermark Survive? Understanding Robust Image Watermarking through Representation Margins](https://arxiv.org/abs/2612.27927)
中文标题：是什么让水印得以存续？通过表示边界了解稳健的图像水印
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews](https://arxiv.org/abs/2612.27714)
中文标题：SR 数据提取插件：一款基于浏览器的工具，用于在系统性综述中进行 AI 辅助的数据提取，并提供来源高亮显示和人工验证功能
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311)
中文标题：ReAdam：Reformulating Adam 面向 Low-bit Quantization
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](https://arxiv.org/abs/2612.29160)
中文标题：ESPA：An Efficient 与 Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MirageBench: When Does Lagged Causal Discovery Survive Latent Confounding?](https://arxiv.org/abs/2612.29138)
中文标题：MiRAGeBench：滞后因果发现何时能够克服潜在的混杂因素？
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Iditarod: What Makes a Good Distributed Trace Representation?](https://arxiv.org/abs/2612.29133)
中文标题：Iditarod：什么是好的分布式跟踪表示？
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [From Relevance to Utility: Yuanbao Search for LLM Agents](https://arxiv.org/abs/2612.29115)
中文标题：从相关性到实用性：元宝搜索 LLM 代理
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
