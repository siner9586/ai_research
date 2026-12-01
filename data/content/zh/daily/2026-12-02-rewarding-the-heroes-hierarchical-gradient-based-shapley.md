---
title: "让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性、提升模型推理、规划和验证能力"
date: "2026-12-02"
target_date: "2026-11-30"
actual_date: "2026-11-30"
fallback_from: ""
lang: "zh"
slug: "2026-12-02-rewarding-the-heroes-hierarchical-gradient-based-shapley"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性、提升 RAG 检索和知识库问答可靠性。"
tags: ["agents", "code", "evaluation", "rag", "reasoning", "robotics", "safety", "systems", "video-generation"]
topics: ["agents", "code", "evaluation", "rag", "reasoning", "robotics", "safety", "systems", "video-generation"]
sources_page: "/zh/daily/2026-12-02-rewarding-the-heroes-hierarchical-gradient-based-shapley-sources/"
generated_at: "2026-12-01T17:04:20.422803+00:00"
page_type: "brief"
candidate_count: 693
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Rewarding the Heroes: Hierarchical Gradient-Based Shapley for Fair Federated Valuation", "LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation", "X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots", "Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation", "ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression", "Gaussian Self-Attention at Long Contexts: Sharp Rates, Score Rank, and Causal Masks"]
featured_paper_urls: ["https://arxiv.org/abs/2611.40268", "https://arxiv.org/abs/2611.41409", "https://arxiv.org/abs/2611.40488", "https://arxiv.org/abs/2611.41822", "https://arxiv.org/abs/2611.41446", "https://arxiv.org/abs/2611.40895"]
featured_paper_titles_zh: ["奖励英雄：基于分层梯度的Shapley值，用于公平的联邦估值", "LAMP：Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs 面向 Generative Recommendation", "X-Box：Hierarchical Cross-Embodiment Boxing 面向 Humanoid Robots", "Dahlia：An M基于 LLM 的 Metric 面向 Fine-Grained Text-Audio Alignment in Text-to-Audio Generation", "ReSQue：Representative Surrogate Query 面向 Streaming Video KV Cache Compression", "长上下文中的高斯自注意力：尖锐率、得分排名和因果掩码"]
---

# 让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性、提升模型推理、规划和验证能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、提升 RAG 检索和知识库问答可靠性、提升 RAG 检索和知识库问答可靠性。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Rewarding the Heroes: Hierarchical Gradient-Based Shapley for Fair Federated Valuation (Zehua Cheng, Wei Dai, Zhipeng Wang, Jiahao Sun)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.40268">2611.40268</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.40268">PDF</a></p>

中文标题：奖励英雄：基于分层梯度的Shapley值，用于公平的联邦估值

信号显示：联邦学习（FL）实现了跨分散数据孤岛的协作模型训练，但由于缺乏可扩展的机制来衡量每个参与者的真正贡献（这是公平性、稳健性的基本先决条件），因此在结构上仍然很脆弱。关键词：agent、rag、benchmark、agents。代码/数据可用性需查看原文确认。

### 2. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation (Yixuan Xu, Yuheng Chen, Fan Zhang, Hailin Liu, Zhixi Xiong, Chao Yang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.41409">2611.41409</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.41409">PDF</a></p>

中文标题：LAMP：Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs 面向 Generative Recommendation

信号显示：生成式推荐系统通过预测离散语义 ID (SID) 来检索下一个项目，但现有的解码器在索引解析、解码效率和多意图表达能力之间存在尖锐的矛盾。关键词：inference、latency、alignment、code。代码/数据可用性需查看原文确认。

### 3. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>X-Box: Hierarchical Cross-Embodiment Boxing for Humanoid Robots (Kaige Liu, Wentao Dong, Kangning Yin, Yiming Sun, Yang Tang, Yang Li, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.40488">2611.40488</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.40488">PDF</a></p>

中文标题：X-Box：Hierarchical Cross-Embodiment Boxing 面向 Humanoid Robots

信号显示：以拳击为例，高动态的机器人间互动仍然是全自主人形机器人操作的一大挑战。关键词：rag、deployment、motion、frame。代码/数据可用性需查看原文确认。

### 4. 提升模型推理、规划和验证能力

<p class="paper-meta-line"><span>Dahlia: An MLLM-Based Metric for Fine-Grained Text-Audio Alignment in Text-to-Audio Generation (Shuitsu Koyama, Hiroki Nishimaki, Koki Seno, Yusuke Takagi, Hina Kogure, Yuiga Wada, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.41822">2611.41822</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.41822">PDF</a></p>

中文标题：Dahlia：An M基于 LLM 的 Metric 面向 Fine-Grained Text-Audio Alignment in Text-to-Audio Generation

信号显示：文本转音频生成技术在实现逼真和多样化的音频合成方面取得了快速进展，但可靠的评估仍是一项待解决的难题。关键词：rag、alignment、evaluation、benchmark。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression (Daehyeon Choi, Sangwoo Youn, Chanho Park, Jaihoon Kim, Phillip Y. Lee, Byung-Kwan Lee, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.41446">2611.41446</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.41446">PDF</a></p>

中文标题：ReSQue：Representative Surrogate Query 面向 Streaming Video KV Cache Compression

信号显示：流式视频理解需要多模态大语言模型 (MLLM) 在已知未来问题之前压缩不断增长的 KV 缓存，这存在丢失相关信息的风险。关键词：rag、compression、alignment、benchmark。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Gaussian Self-Attention at Long Contexts: Sharp Rates, Score Rank, and Causal Masks (Niles Yang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2611.40895">2611.40895</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2611.40895">PDF</a></p>

中文标题：长上下文中的高斯自注意力：尖锐率、得分排名和因果掩码

信号显示：当每个softmax行集中在少数几个键上时，对行取平均值是否仍能消除值噪声？。关键词：rag、code、memory、long context。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Synchronous Verified Semantic Caching: An Empirical Study](https://arxiv.org/abs/2611.40702)
中文标题：同步验证语义缓存：一项实证研究
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Safe in Its Own Words: Self-Guided Safety Alignment for Multimodal Reasoning Models](https://arxiv.org/abs/2611.40302)
中文标题：用自己的话来说明安全：多模态推理模型的自我引导式安全对齐
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](https://arxiv.org/abs/2611.41910)
中文标题：SelfGuard：Self-Supervised Deviation Modeling 面向 Multi-Modal Jailbreak Detection
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [ASAP: Arbitrary-Step Safe Planning with MeanFlow and Control Barrier Functions](https://arxiv.org/abs/2611.41794)
中文标题：ASAP：使用MeanFlow和控制势垒函数的任意步长安全规划
关注理由：涉及机器人与具身智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Echo4DMesh: Temporally Consistent 4D Cardiac Mesh Reconstruction from Sparse Echocardiography](https://arxiv.org/abs/2611.41753)
中文标题：Echo4DMesh：Temporally Consistent 4D Cardiac Mesh Reconstruction 来自 Sparse Echocardiography
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience](https://arxiv.org/abs/2611.41672)
中文标题：RAAG：Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry 来自 Successful Experience
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [SWE-GPU-Bench: Can Language Models Solve Real-World GPU Software Engineering Tasks?](https://arxiv.org/abs/2611.41278)
中文标题：SWE-GPU-Bench：语言模型能否解决现实世界的 GPU 软件工程任务？
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [VGGT-Long++: Optimize Scale, Align Geometry, and Adapt Online for Globally Consistent Long-Sequence 3D Reconstruction](https://arxiv.org/abs/2611.41137)
中文标题：VGGT-Long++：Optimize Scale，Align Geometry，与 Adapt Online 面向 Globally Consistent Long-Sequence 3D Reconstruction
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon](https://arxiv.org/abs/2611.40944)
中文标题：Local-First RSI：Deterministic-Verifier Self-Improvement Loops 面向 LLM Agents on Apple Silicon
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models](https://arxiv.org/abs/2611.40897)
中文标题：GWMDriveVLA：A Comprehensive 基准 面向 Driving 视觉-语言-动作模型
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [No Decision Without a Record: Fail-Closed Evidence Completeness and Its Cost in an Agent Policy Decision Point](https://arxiv.org/abs/2611.40782)
中文标题：No Decision Without a Record：Fail-Closed Evidence Completeness 与 Its Cost in an Agent Policy Decision Point
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents](https://arxiv.org/abs/2611.40686)
中文标题：相同的意图，不同的行动：将请求表述作为大语言模型 (LLM) 智能体的安全变量
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [BTAE: Bottom-Up Traceable Agentic Engineering via Deterministic Knowledge Graphs and Four-Dimensional Epistemic Governance](https://arxiv.org/abs/2611.40640)
中文标题：BTAE：通过确定性知识图谱和四维认知治理实现的自下而上可追溯性主体工程
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality as Design Principles](https://arxiv.org/abs/2611.40429)
中文标题：用于 LLM 推理的分子字符串：单元查询对齐和表征局部性作为设计原则
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Temporal Relational Fingerprint-Guided Normality Learning for Time-Series Anomaly Detection](https://arxiv.org/abs/2611.40311)
中文标题：用于时间序列异常检测的基于时间关系指纹的正常性学习
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs](https://arxiv.org/abs/2611.41777)
中文标题：来自 Overhead to Memory：Consolidating Visual Evidence into Timestamps 面向 Temporal-Aware Token Compression in Streaming Video LLMs
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data](https://arxiv.org/abs/2611.41696)
中文标题：柏拉图式推理：无需在成对数据上进行训练的开放世界多模态推理
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation](https://arxiv.org/abs/2611.41642)
中文标题：MIKASA-Robo-MMM：评估移动操纵中的记忆
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks](https://arxiv.org/abs/2611.41383)
中文标题：PhoneBench：Phone Agents Ace Existing 基准s but Fail Everyday Tasks
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](https://arxiv.org/abs/2611.41116)
中文标题：重排器有帮助，但还不够：迈向针对检索增强生成的强中毒攻击
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
