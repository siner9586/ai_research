---
title: "让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力"
date: "2026-12-18"
target_date: "2026-12-16"
actual_date: "2026-12-16"
fallback_from: ""
lang: "zh"
slug: "2026-12-18-feature-selection-for-trajectory-inference"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。"
tags: ["agents", "code", "evaluation", "multimodal", "reasoning", "robotics", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "evaluation", "multimodal", "reasoning", "robotics", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-18-feature-selection-for-trajectory-inference-sources/"
generated_at: "2026-12-17T16:28:12.218466+00:00"
page_type: "brief"
candidate_count: 553
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Feature Selection for Trajectory Inference", "Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++", "Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps", "CertSkip-FPS: Certified Update Skipping with Fused Scale-Adaptive Execution for Exact Farthest Point Sampling", "Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda", "ASUKA: Aligned Semantics and Unified Karyology Architecture for Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation"]
featured_paper_urls: ["https://arxiv.org/abs/2612.27113", "https://arxiv.org/abs/2612.25782", "https://arxiv.org/abs/2612.26952", "https://arxiv.org/abs/2612.26257", "https://arxiv.org/abs/2612.25789", "https://arxiv.org/abs/2612.25777"]
featured_paper_titles_zh: ["轨迹推断的特征选择", "杂乱操纵处于什么位置？对 FetchBench++ 的六范式 SOTA 审计", "并非所有点积都一样：隐藏的 MMA 算术设计空间导致跨架构 LLM 推理存在差距", "CertSkip-FPS：采用融合尺度自适应执行的认证更新跳过，用于精确最远点采样", "Reinforcement Learning 面向 Spatial Decision Making：Methodological Gaps in GIScience 与 a Research Agenda", "ASUKA：Aligned Semantics 与 Unified Karyology Architecture 面向 Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation"]
---

# 让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Feature Selection for Trajectory Inference (Jing Wang, Jie Shen, Sayantan Kumar, Misaki Matsuura, Jeremy C. Weiss)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.27113">2612.27113</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.27113">PDF</a></p>

中文标题：轨迹推断的特征选择

信号显示：许多高风险的预测问题所产生的输出结果并非一个单一的数字，而是一条轨迹，例如患者的康复曲线、股市的走势或太阳周期的演变。关键词：inference、alignment、evaluation、benchmark。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++ (Yixuan Zhou, Tianyu Huang, Hesheng Wang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.25782">2612.25782</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.25782">PDF</a></p>

中文标题：杂乱操纵处于什么位置？对 FetchBench++ 的六范式 SOTA 审计

信号显示：机器人从杂乱的货架、抽屉和深箱中取回物品时，其可靠性如何？是否会发生碰撞？。关键词：agent、retrieval、alignment、evaluation。代码/数据可用性需查看原文确认。

### 3. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps (Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.26952">2612.26952</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.26952">PDF</a></p>

中文标题：并非所有点积都一样：隐藏的 MMA 算术设计空间导致跨架构 LLM 推理存在差距

信号显示：同一个大语言模型 (LLM) 量化为相同的微缩放 (MX) 浮点格式，在 NVIDIA Hopper 和 Blackwell GPU 上会产生不同的推理结果。关键词：inference、evaluation、benchmark、vision-language。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>CertSkip-FPS: Certified Update Skipping with Fused Scale-Adaptive Execution for Exact Farthest Point Sampling (Mingfan Zhao, Wendong Mao, Zhongfeng Wang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.26257">2612.26257</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.26257">PDF</a></p>

中文标题：CertSkip-FPS：采用融合尺度自适应执行的认证更新跳过，用于精确最远点采样

信号显示：最远点采样（FPS）是点云网络中一种常见的降采样算子，但它会针对每个点反复更新所维护的最近样本距离。关键词：inference、serving、safety、evaluation。代码/数据可用性需查看原文确认。

### 5. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda (Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah, Bright Wiredu Nuakoh, Wei Hong Tan, Wallelgn Melese Tema, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.25789">2612.25789</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.25789">PDF</a></p>

中文标题：Reinforcement Learning 面向 Spatial Decision Making：Methodological Gaps in GIScience 与 a Research Agenda

信号显示：强化学习（RL）越来越多地用于空间决策，包括导航、协调、传感器布置和资源分配，但评估实践仍不发达。关键词：agent、deployment、safety、evaluation。代码/数据可用性需查看原文确认。

### 6. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>ASUKA: Aligned Semantics and Unified Karyology Architecture for Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation (Junhao Peng, Jun Shi, Yichen Wang, Xiaodong Yue, Liyan Ma, Hexiang Mao, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.25777">2612.25777</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.25777">PDF</a></p>

中文标题：ASUKA：Aligned Semantics 与 Unified Karyology Architecture 面向 Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation

信号显示：计算病理学需要从 H&E 组织学图像和自然语言查询中分离出特定于查询的细胞核，例如肿瘤巢内的淋巴细胞或坏死外的恶性细胞核。关键词：inference、alignment、benchmark、code。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis](https://arxiv.org/abs/2612.27231)
中文标题：噪声潜在语义问题：拓展变分自编码器（VAE）在多模态合成中的重构-扩散性前沿
关注理由：涉及视频生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques](https://arxiv.org/abs/2612.26774)
中文标题：SCAMBRIDGE：Bridging Language Models 与 Humans in Scam Detection through Psychological Techniques
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography](https://arxiv.org/abs/2612.26518)
中文标题：GlyphTune：Controlling Stroke Deformation 面向 Chinese Semantic Typography
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Spatial-temporal Attributes Enhanced Prompt Weighting and Fusion for Video Recognition](https://arxiv.org/abs/2612.26227)
中文标题：用于视频识别的时空属性增强提示加权与融合
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [When Adversarial Evidence Is Partially Removed: Robust Targeted Transfer Attacks Under Visual Token Compression](https://arxiv.org/abs/2612.26129)
中文标题：当对抗性证据被部分移除时：视觉标记压缩下的稳健性目标迁移攻击
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Software Engineering 3.0: A Specification-Driven Agentic Engineering Paradigm](https://arxiv.org/abs/2612.25996)
中文标题：软件工程 3.0：一种以规范为导向的智能体工程范式
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Fast-SAM3Dv2: 3Dfy Anything in Images Faster with High-Fidelity Reconstruction](https://arxiv.org/abs/2612.25956)
中文标题：Fast-SAM3Dv2：通过高保真重建，更快地将图像中的任何内容转换为 3D
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Tcell: Mitigating Harmful Fine-tuning for Large Language Models via Gradient Alignment](https://arxiv.org/abs/2612.25747)
中文标题：Tcell：通过梯度对齐来缓解大型语言模型的有害微调
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design](https://arxiv.org/abs/2612.27211)
中文标题：电路板单元测试：闭合 AI 硬件设计的反馈回路
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [LIVoice-Simul Technical Report](https://arxiv.org/abs/2612.26159)
中文标题：LIVoice-Simul技术报告
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Few-Shot Cross-Day Neural Decoding of Attempted Handwriting](https://arxiv.org/abs/2612.25948)
中文标题：对尝试手写的少样本跨日神经解码
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Characterizing Responsiveness in Interactive World Model Serving](https://arxiv.org/abs/2612.25931)
中文标题：表征交互式世界模型服务的响应性
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [RetroInferV2: A Faster and More Accurate Sparse Attention Engine via Second-Order Estimation and GPU-Centric Fused Execution](https://arxiv.org/abs/2612.25912)
中文标题：RetroInferV2：通过二阶估计和以 GPU 为中心的融合执行实现更快、更准确的稀疏注意力引擎
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [DTS2: A Decoupled Two-Stage Semantic Alignment Framework for Nighttime Infrared and Visible Image Fusion](https://arxiv.org/abs/2612.25844)
中文标题：DTS2：A Decoupled Two-Stage Semantic Alignment 框架 面向 Nighttime Infrared 与 Visible Image Fusion
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](https://arxiv.org/abs/2612.27214)
中文标题：鲁莽的自我改进：衡量是否可以信任人工智能来开发人工智能
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Focused Diffusion: Improving Diffusion Vision-Language Models through Modality-Aware Masking](https://arxiv.org/abs/2612.27166)
中文标题：聚焦扩散：通过模态感知掩码改进扩散视觉-语言模型
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083)
中文标题：SPAL-EU：使用十二种欧洲语言的最小对立对来衡量多语言对齐
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR](https://arxiv.org/abs/2612.27072)
中文标题：Towards Performance 评测 of Object Tracking 面向 Rapid Drone Motion in LWIR
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067)
中文标题：MolmoWeb2：通过强化学习推进开放式视觉网络代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Fast Weight External Memory](https://arxiv.org/abs/2612.27029)
中文标题：快速权重外部存储器
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
