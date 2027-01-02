---
title: "让 Agent 更可靠地调用工具和复用技能、用新基准和评测方法暴露模型短板、提升 RAG 检索和知识库问答可靠性"
date: "2027-01-03"
target_date: "2027-01-01"
actual_date: "2026-12-31"
fallback_from: "2027-01-01"
lang: "zh"
slug: "2027-01-03-duplexbridge-enabling-full-duplex-gui-interaction-with"
summary: "今天主要跟进：让 Agent 更可靠地调用工具和复用技能、用新基准和评测方法暴露模型短板、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "evaluation", "multimodal", "rag", "robotics", "safety", "systems", "training", "vision-generation"]
topics: ["agents", "code", "evaluation", "multimodal", "rag", "robotics", "safety", "systems", "training", "vision-generation"]
sources_page: "/zh/daily/2027-01-03-duplexbridge-enabling-full-duplex-gui-interaction-with-sources/"
generated_at: "2027-01-02T16:04:37.736701+00:00"
page_type: "brief"
candidate_count: 534
featured_count: 6
mentions_count: 20
featured_paper_titles: ["DuplexBridge: Enabling Full-Duplex GUI Interaction with Turn-Based Large Multimodal Models", "Checking Clinical Risk Models for Directional Reversals and Incompatible Nested Outcomes", "Arena-OM: Agent Harness for Ontology Matching Evaluation", "MXFP4-BP211: Zero-Overhead Progressive Bit-Plane Decomposition for Per-Request Precision Scaling on Unified-Memory Blackwell MoEs", "The Next Step in 3D Generation Post-Training", "Hierarchical Place-Value Columns: One-Shot Sequence Memory with Provable Finite-Precision Recall"]
featured_paper_urls: ["https://arxiv.org/abs/2612.50494", "https://arxiv.org/abs/2612.50454", "https://arxiv.org/abs/2612.50420", "https://arxiv.org/abs/2612.50342", "https://arxiv.org/abs/2612.50153", "https://arxiv.org/abs/2612.50076"]
featured_paper_titles_zh: ["DuplexBridge：实现与回合制大型多模态模型的全双工 GUI 交互", "检查临床风险模型是否存在方向性逆转和不兼容的嵌套结果", "Arena-OM：Agent Harness 面向 Ontology Matching 评测", "MXFP4-BP211：Zero-Overhead Progressive Bit-Plane Decomposition 面向 Per-Request Precision Scaling on Unified-Memory Blackwell MoEs", "3D 生成后训练的下一步", "分层数位列：具有可证明有限精度召回的一次性序列记忆"]
---

# 让 Agent 更可靠地调用工具和复用技能、用新基准和评测方法暴露模型短板、提升 RAG 检索和知识库问答可靠性

## 今天最值得跟进的方向

今天的高分论文主要指向：让 Agent 更可靠地调用工具和复用技能、用新基准和评测方法暴露模型短板、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>DuplexBridge: Enabling Full-Duplex GUI Interaction with Turn-Based Large Multimodal Models (Caoyuan Ma, Zhimin Zhang, Ji Zhao, Taiqiang Wu, Wenzheng Chang, Haiyuan Wan, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50494">2612.50494</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50494">PDF</a></p>

中文标题：DuplexBridge：实现与回合制大型多模态模型的全双工 GUI 交互

信号显示：OpenAI 的 Skydive 将桌面视频和语音流式传输到专有的 GPT 规划器，该规划器在发布时需要昂贵的订阅费用。关键词：latency、multimodal、open-source、tool。代码/数据可用性需查看原文确认。

### 2. 用新基准和评测方法暴露模型短板

<p class="paper-meta-line"><span>Checking Clinical Risk Models for Directional Reversals and Incompatible Nested Outcomes (Zhiyu Liu, Xinyu Yang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50454">2612.50454</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50454">PDF</a></p>

中文标题：检查临床风险模型是否存在方向性逆转和不兼容的嵌套结果

信号显示：即使在病情恶化而预测风险从未下降的情况下，临床预测系统也可以为同一名患者分配更高的14天死亡率，而不是6个月死亡率。关键词：evaluation、eval、Benchmarks and Evaluation。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Arena-OM: Agent Harness for Ontology Matching Evaluation (Zhangcheng Qiang)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50420">2612.50420</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50420">PDF</a></p>

中文标题：Arena-OM：Agent Harness 面向 Ontology Matching 评测

信号显示：本体匹配（OM）是实现本体互操作性的关键技术。关键词：agent、workflow、alignment、evaluation。代码/数据可用性需查看原文确认。

### 4. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>MXFP4-BP211: Zero-Overhead Progressive Bit-Plane Decomposition for Per-Request Precision Scaling on Unified-Memory Blackwell MoEs (Eduardo Fonseca)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50342">2612.50342</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50342">PDF</a></p>

中文标题：MXFP4-BP211：Zero-Overhead Progressive Bit-Plane Decomposition 面向 Per-Request Precision Scaling on Unified-Memory Blackwell MoEs

信号显示：在统一内存工作站集群上部署万亿参数的混合专家 (MoE) 模型，会遇到一个明显的带宽与精度之间的障碍。关键词：rag、serving、compression、safety。代码/数据可用性需查看原文确认。

### 5. 改进图像生成、视觉理解和可控渲染

<p class="paper-meta-line"><span>The Next Step in 3D Generation Post-Training (Cao Duy, Hong-Phuc Lai, Anh Tran, Phong Nguyen)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50153">2612.50153</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50153">PDF</a></p>

中文标题：3D 生成后训练的下一步

信号显示：后训练已成为使生成模型与人类偏好和特定任务目标保持一致的有效方法，但其在 3D 生成方面的应用仍然有限。关键词：serving、alignment、benchmark、post-training。代码/数据可用性需查看原文确认。

### 6. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Hierarchical Place-Value Columns: One-Shot Sequence Memory with Provable Finite-Precision Recall (Mu-Chun Su, Yi-Zeng Hsieh)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.50076">2612.50076</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.50076">PDF</a></p>

中文标题：分层数位列：具有可证明有限精度召回的一次性序列记忆

信号显示：一种记忆，它在一次感知后存储每个序列，不遗忘任何一个，从扭曲的线索中找到每一个序列，并预测新的序列，所有这些都具有粗略的权重，并且贯穿一生，这是受大脑启发的计算的一个长期目标。关键词：rag、retrieval、memory、search。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Benchmarking vision-language models for coding iRAP road attributes from street imagery](https://arxiv.org/abs/2612.50339)
中文标题：基准ing vision-language models 面向 coding iRAP road attributes 来自 street imagery
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents](https://arxiv.org/abs/2612.50281)
中文标题：Procedo：Learning Process References 来自 Passing Runs to Evaluate Computer-Use Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Safety $\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems](https://arxiv.org/abs/2612.50228)
中文标题：Safety $\times$ Security：AgentS$^2$Range 面向 Evaluating Long-Horizon Cyber Attacks on Agent-based Systems
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Backstop First: Empirical Failure Modes of Reasoning-DoS Defenses and the Role of Deterministic Caps](https://arxiv.org/abs/2612.50211)
中文标题：先有兜底机制：推理-DoS 防御的经验性失效模式以及确定性上限的作用
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery](https://arxiv.org/abs/2612.50110)
中文标题：FD-ToolBench：基准ing Full-Duplex Voice Agents Across Live Tool Calling 与 Asynchronous Result Delivery
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Safety Certificates for Systems with Memory: Applications to Fractional-Order Dynamics](https://arxiv.org/abs/2612.50062)
中文标题：带记忆系统的安全证书：分数阶动力学应用
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Extraction and Standardisation of Vaccine Reactions from Social Media Using Large Language Models](https://arxiv.org/abs/2612.50026)
中文标题：使用大语言模型从社交媒体中提取和标准化疫苗反应
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera](https://arxiv.org/abs/2612.49995)
中文标题：MemoWrist：使用单腕摄像头实现实时机器人操作的空间记忆
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [DChord: Schema-Aware Speculative Decoding for Structured Generation](https://arxiv.org/abs/2612.49951)
中文标题：DChord：Schema-Aware Speculative Decoding 面向 Structured Generation
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Frozen LLMs Meet Radio: Unifying Signal Cognition and Wireless Sensing](https://arxiv.org/abs/2612.49949)
中文标题：冻结 LLM 与无线电的结合：统一信号认知和无线传感
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Size Matters in Anomaly Detection, Especially for Small Defects](https://arxiv.org/abs/2612.49941)
中文标题：在异常检测中，尺寸很重要，尤其是对于小缺陷而言
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [Awakening Verbalizer Forensics: Training-Free Readout Alignment for AI-Generated Image Detection in MLLMs](https://arxiv.org/abs/2612.49913)
中文标题：Awakening Verbalizer Forensics：Training-Free Readout Alignment 面向 AI-Generated Image Detection in MLLMs
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [TETHER: Robust Watermarking for Diffusion Models via Latent Synchronization and Content Binding](https://arxiv.org/abs/2612.49905)
中文标题：TETHER：Robust Watermarking 面向 Diffusion Models via Latent Synchronization 与 Content Binding
关注理由：涉及视觉与图像生成中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [The First Tap Is Personal: Stage-Aware Personalization for Small Mobile GUI Agents](https://arxiv.org/abs/2612.49894)
中文标题：First Tap Is Personal：Stage-Aware Personalization 面向 Small Mobile GUI Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MM-ImpBench: Measuring Multimodal Implicitness for Graded Evaluation of Vision--Language Models](https://arxiv.org/abs/2612.49855)
中文标题：MM-ImpBench：Measuring Multimodal Implicitness 面向 Graded 评测 of Vision--Language Models
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](https://arxiv.org/abs/2612.49854)
中文标题：SingGuard-RSI：具有协同演化利用机制的统一策略自适应决策护栏
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Finite-Depth Analysis and Simple Training-Free Tangent-Step Control for Mamba](https://arxiv.org/abs/2612.49810)
中文标题：Mamba 的有限深度分析和简单的无训练切线步长控制
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [RecoverScope: Physical-State Scoped Skill Recovery for Robot-Use Agents](https://arxiv.org/abs/2612.49571)
中文标题：RecoverScope：Physical-State Scoped Skill Recovery 面向 Robot-Use Agents
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach](https://arxiv.org/abs/2612.51150)
中文标题：我们能否在代码存在之前发现代理团队中的静默式移交故障？一种变异测试方法
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting](https://arxiv.org/abs/2612.51054)
中文标题：PrefixSplat：Shared Level of Detail 面向 Multi-Camera Gaussian Splatting
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
