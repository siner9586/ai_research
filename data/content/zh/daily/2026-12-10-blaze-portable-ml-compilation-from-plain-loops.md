---
title: "让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力"
date: "2026-12-10"
target_date: "2026-12-08"
actual_date: "2026-12-08"
fallback_from: ""
lang: "zh"
slug: "2026-12-10-blaze-portable-ml-compilation-from-plain-loops"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。"
tags: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-10-blaze-portable-ml-compilation-from-plain-loops-sources/"
generated_at: "2026-12-09T16:22:43.927496+00:00"
page_type: "brief"
candidate_count: 605
featured_count: 6
mentions_count: 20
featured_paper_titles: ["Blaze: Portable ML Compilation From Plain Loops for Humans and Agents", "IGAS: Imagination-Guided Automated Attack Search for World Models", "VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms", "Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds", "MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation", "TDSL: Text-Guided Dual-Stream Learning with CLIP for Generalized Multimodal Face Anti-Spoofing"]
featured_paper_urls: ["https://arxiv.org/abs/2612.13627", "https://arxiv.org/abs/2612.12801", "https://arxiv.org/abs/2612.13613", "https://arxiv.org/abs/2612.13520", "https://arxiv.org/abs/2612.13165", "https://arxiv.org/abs/2612.12860"]
featured_paper_titles_zh: ["Blaze：Portable ML Compilation 来自 Plain Loops 面向 Humans 与 Agents", "IGAS：Imagination-Guided Automated Attack Search 面向 世界模型", "VLA-HIL：Hardware-Aware Closed-Loop 评测 of VLA Policies on Embedded 平台s", "面向 Self-Evolving AI Agents：Wireless Digital Twins as Training Grounds", "MICS-Bench：A 基准 of Foundation Models 面向 Medical In-Context Segmentation", "TDSL：使用 CLIP 进行文本引导的双流学习，用于通用多模态人脸防欺诈"]
---

# 让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能、增强多模态模型理解图表和文档的能力。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Blaze: Portable ML Compilation From Plain Loops for Humans and Agents (Manjeet Singh)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.13627">2612.13627</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.13627">PDF</a></p>

中文标题：Blaze：Portable ML Compilation 来自 Plain Loops 面向 Humans 与 Agents

信号显示：机器学习运算符是简单的数学循环，但快速执行取决于特定于硬件的内存层次结构、矩阵指令和线程同步。关键词：agent、inference、safety、code。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>IGAS: Imagination-Guided Automated Attack Search for World Models (Junjian Zhang, Hao Tan, Ruonan Li, Zhiyang Cui, Dong Zhu, Aiping Li, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.12801">2612.12801</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.12801">PDF</a></p>

中文标题：IGAS：Imagination-Guided Automated Attack Search 面向 世界模型

信号显示：世界模型智能体在各种控制任务中都取得了出色的表现，但其对抗鲁棒性仍未得到充分探索。关键词：agent、evaluation、agents、Agents and Tool Use。代码/数据可用性需查看原文确认。

### 3. 增强多模态模型理解图表和文档的能力

<p class="paper-meta-line"><span>VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms (Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.13613">2612.13613</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.13613">PDF</a></p>

中文标题：VLA-HIL：Hardware-Aware Closed-Loop 评测 of VLA Policies on Embedded 平台s

信号显示：视觉-语言-动作 (VLA) 模型提供了一个统一的接口，用于将视觉观察和自然语言指令转换为机器人的操作。关键词：inference、latency、evaluation、code。代码/数据可用性需查看原文确认。

### 4. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds (Ali Saeizadeh, Pedram Johari, Tommaso Melodia)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.13520">2612.13520</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.13520">PDF</a></p>

中文标题：面向 Self-Evolving AI Agents：Wireless Digital Twins as Training Grounds

信号显示：人工智能（AI）代理可以编写代码并进行工程实验；我们提出了一种框架，通过该框架训练它们将过去无线实验的经验教训发扬光大，从而使它们在未曾接触过的任务中有所进步。关键词：agent、rag、code、agents。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>MICS-Bench: A Benchmark of Foundation Models for Medical In-Context Segmentation (Huamin Wang, Rongzhao Zhang, Jie Xu, Hanyu Jiang, Wenjun Liao, Shichuan Zhang, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.13165">2612.13165</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.13165">PDF</a></p>

中文标题：MICS-Bench：A 基准 of Foundation Models 面向 Medical In-Context Segmentation

信号显示：情境学习（ICL）使基础模型能够在不更新参数的情况下适应新任务，但其在医学影像分割方面的能力仍未得到充分探索。关键词：rag、benchmark、code、multimodal。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>TDSL: Text-Guided Dual-Stream Learning with CLIP for Generalized Multimodal Face Anti-Spoofing (Qingyong Chi, Hui Ma, Yingjie Ma, Linlin Shen, Zitong Yu)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.12860">2612.12860</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.12860">PDF</a></p>

中文标题：TDSL：使用 CLIP 进行文本引导的双流学习，用于通用多模态人脸防欺诈

信号显示：广义多模态人脸防欺骗 (FAS) 集成了多种视觉模态，旨在保护人脸识别系统免受欺骗攻击，并确保在未见过的部署环境中具有稳健的泛化能力。关键词：rag、deployment、alignment、evaluation。代码/数据可用性需查看原文确认。

## 其他值得关注
- [SPAN: Salient Point-Guided Supervision for Zero-Shot Video Moment Retrieval](https://arxiv.org/abs/2612.12777)
中文标题：SPAN：Salient Point-Guided Supervision 面向 Zero-Shot Video Moment Retrieval
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation](https://arxiv.org/abs/2612.12749)
中文标题：EndoVLG：Region-to-Region Vision-Language Modeling 面向 Endoscopy Report Generation
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Orthogonal Dual-Stalk White-Box Cellular Sheaf Networks for Joint IoT Emitter Authentication, Spoofing Defense, and Spatial Sensing](https://arxiv.org/abs/2612.12684)
中文标题：用于联合物联网发射器身份认证、欺骗防御和空间传感的正交双杆白盒蜂窝束网络
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [HiFuse: A Hierarchical Visual Fusion Framework for Unified EEG Visual Decoding](https://arxiv.org/abs/2612.12650)
中文标题：HiFuse：A Hierarchical Visual Fusion 框架 面向 Unified EEG Visual Decoding
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [From Prompt Engineering to Context Engineering: A Practical Guide for Contemporary AI Tools](https://arxiv.org/abs/2612.12444)
中文标题：来自 Prompt Engineering to Context Engineering：A Practical Guide 面向 Contemporary AI Tools
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684)
中文标题：AmphionLive：一款开源的全双工语音交互代理
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2](https://arxiv.org/abs/2612.13614)
中文标题：Heimdal：A PII Masking Model That Outperforms OpenAI's Privacy Filter 与 GLiNER2
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [MobileMambaV2: Scaling Multi-Receptive Visual Mamba Networks](https://arxiv.org/abs/2612.13492)
中文标题：MobileMambaV2：扩展多感受野视觉 Mamba 网络
关注理由：涉及训练与后训练中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [nanoMaternalPFN: A Family of Efficient Lightweight Tabular Foundation Models for Maternal and Perinatal Health Prediction](https://arxiv.org/abs/2612.13471)
中文标题：nanoMaternalPFN：A Family of Efficient Lightweight Tabular Foundation Models 面向 Maternal 与 Perinatal Health Prediction
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [When Does Evaluation-Policy Self-Rewriting Pay Off? Scheduling Dominance, Structural-Prior Erosion, and Guarded Code Adaptation](https://arxiv.org/abs/2612.13251)
中文标题：评估策略的自我重写何时会奏效？调度主导、结构优先侵蚀和受保护代码适配
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization](https://arxiv.org/abs/2612.13150)
中文标题：Agentic-Grep：采用反馈训练的重排序进行以 Grep 为中心的上下文管理，以实现软件问题定位
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [End-to-End Secure Aggregation for Lightweight signSGD Federated Learning](https://arxiv.org/abs/2612.13095)
中文标题：End-to-End Secure Aggregation 面向 Lightweight signSGD Federated Learning
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Safety Alignment for Reasoning Models via Segment-aware Reinforcement Learning with On-Policy Self-Reflective Distillation](https://arxiv.org/abs/2612.12990)
中文标题：通过基于片段的强化学习与策略内自我反思性蒸馏实现推理模型的安全对齐
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search](https://arxiv.org/abs/2612.12974)
中文标题：GRAM-RR：Generative Rationale Alignment 面向 Multi-Intent Retrieval 与 Ranking in E-commerce Search
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [What Really Matters in Zero-Shot Image Captioning?](https://arxiv.org/abs/2612.12973)
中文标题：零样本图像标注中真正重要的是什么？
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving](https://arxiv.org/abs/2612.12957)
中文标题：Quantization Scientist：Agent-Driven Discovery of Optimized Quantization Recipes 面向 LLM Serving
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [When Solver Progress Outruns Selection in Self-Evolving Agents](https://arxiv.org/abs/2612.12902)
中文标题：当求解器进度在自我进化智能体中超过选择时
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Verifiable CryptoNets: Proving Neural-Network Inference on Encrypted Data](https://arxiv.org/abs/2612.12546)
中文标题：可验证的CryptoNet：对加密数据进行神经网络推理的证明
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution](https://arxiv.org/abs/2612.12500)
中文标题：Rosetta：通过差分执行实现二进制反编译的强化学习
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [FactorRoute: Cost-Aware Conformal Routing of Large Language Models](https://arxiv.org/abs/2612.12473)
中文标题：FaCTorRoute：大型语言模型的成本感知保形路由
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
