---
title: "提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力"
date: "2026-12-31"
target_date: "2026-12-29"
actual_date: "2026-12-29"
fallback_from: ""
lang: "zh"
slug: "2026-12-31-companysim-beyond-industry-taxonomies-with-open-embeddings"
summary: "今天主要跟进：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。"
tags: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
topics: ["agents", "code", "evaluation", "multimodal", "rag", "reasoning", "safety", "speech-audio", "systems", "training", "video-generation", "vision-generation"]
sources_page: "/zh/daily/2026-12-31-companysim-beyond-industry-taxonomies-with-open-embeddings-sources/"
generated_at: "2026-12-30T16:54:39.961850+00:00"
page_type: "brief"
candidate_count: 524
featured_count: 6
mentions_count: 20
featured_paper_titles: ["CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval", "Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel", "AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving", "Weight-Space Programming as Compilation", "Why Do LLM Guardrails Overturn Correct Decisions? Diagnosing and Repairing Late-Layer Errors", "TideSVC: Disentangled Bilingual Singing Voice Conversion with Pitch-Aware Interaction and Unified Streaming"]
featured_paper_urls: ["https://arxiv.org/abs/2612.46667", "https://arxiv.org/abs/2612.46393", "https://arxiv.org/abs/2612.46243", "https://arxiv.org/abs/2612.46094", "https://arxiv.org/abs/2612.45942", "https://arxiv.org/abs/2612.45736"]
featured_paper_titles_zh: ["CompanySim：超越行业分类，使用开放式嵌入进行可比公司检索", "芯片设计的递归自我改进：从 AI 辅助 EDA 到计算飞轮", "AlterVLA：一种具有潜在时间变化预测功能的视觉-语言-行动模型，用于自动驾驶", "作为编译的权重空间编程", "为什么 LLM 防护机制会推翻正确的决策？诊断和修复后层错误", "TideSVC：采用音高感知交互和统一流式传输的解耦双语歌声音频转换"]
---

# 提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、提升代码生成、执行反馈和自动修复能力

## 今天最值得跟进的方向

今天的高分论文主要指向：提升 RAG 检索和知识库问答可靠性、让 Agent 更可靠地调用工具和复用技能、让 Agent 更可靠地调用工具和复用技能。下面按核心问题、方法线索、主要论点和关键词整理，便于快速判断后续跟进价值。

## 重点论文：核心问题、方法线索与关键词

### 1. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval (Sebastian Erhardt)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.46667">2612.46667</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.46667">PDF</a></p>

中文标题：CompanySim：超越行业分类，使用开放式嵌入进行可比公司检索

信号显示：行业代码遗漏了大多数具有经济可比性的公司：在美国证券交易委员会（SEC）的备案文件中，董事会选定的薪酬对标公司中有66.5%跨越了四位数的SIC（标准工业分类）界限，而并购公平意见对标公司中有56.4%跨越了四位数的SIC界限。关键词：retrieval、alignment、code、fine-tuning。代码/数据可用性需查看原文确认。

### 2. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel (Biao Shi, Zhongxin Huang, Xing Zhang, Ke Sun, Chao Gao, Fengshuo Bai, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.46393">2612.46393</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.46393">PDF</a></p>

中文标题：芯片设计的递归自我改进：从 AI 辅助 EDA 到计算飞轮

信号显示：扩展人工智能需要功能更强大、能效更高的芯片。关键词：agent、workflow、benchmark、code。代码/数据可用性需查看原文确认。

### 3. 让 Agent 更可靠地调用工具和复用技能

<p class="paper-meta-line"><span>AlterVLA: A Vision-Language-Action Model with Latent Temporal Change Prediction for Autonomous Driving (Yihuan Wang, Zhiqi Xia, Zihe Wang, Yuqi Fan, Junjie Yao, Congliang Li, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.46243">2612.46243</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.46243">PDF</a></p>

中文标题：AlterVLA：一种具有潜在时间变化预测功能的视觉-语言-行动模型，用于自动驾驶

信号显示：预测场景演变可以改善自动驾驶，但预测完整的未来表征可能会将建模能力用于当前观测中已有的视觉内容。关键词：inference、safety、vision-language、fine-tuning。代码/数据可用性需查看原文确认。

### 4. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>Weight-Space Programming as Compilation (Ahmed Bahloul)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.46094">2612.46094</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.46094">PDF</a></p>

中文标题：作为编译的权重空间编程

信号显示：最近关于权重空间编程（WSP）的研究要求前沿LLM像处理代码一样直接读取、编辑或写入神经网络权重。关键词：safety、benchmark、code、open-source。代码/数据可用性需查看原文确认。

### 5. 提升 RAG 检索和知识库问答可靠性

<p class="paper-meta-line"><span>Why Do LLM Guardrails Overturn Correct Decisions? Diagnosing and Repairing Late-Layer Errors (Lijia Lv, Mengyang Chen, Yuanshu Zhao, Guan Wang, Xuehai Tang, Jizhong Han, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.45942">2612.45942</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.45942">PDF</a></p>

中文标题：为什么 LLM 防护机制会推翻正确的决策？诊断和修复后层错误

信号显示：基于大语言模型的安全防护机制可以在中间层识别风险，但仍可能做出错误的最终决策。关键词：rag、inference、safety、code。代码/数据可用性需查看原文确认。

### 6. 提升代码生成、执行反馈和自动修复能力

<p class="paper-meta-line"><span>TideSVC: Disentangled Bilingual Singing Voice Conversion with Pitch-Aware Interaction and Unified Streaming (Yingzhe Ma, Yuzhe Liang, Qixi Zheng, Haina Zhu, Kangwen Zhou, Jianwei Yu, et al.)</span> <a class="paper-meta-link" href="https://arxiv.org/abs/2612.45736">2612.45736</a> <a class="paper-meta-link" href="https://arxiv.org/pdf/2612.45736">PDF</a></p>

中文标题：TideSVC：采用音高感知交互和统一流式传输的解耦双语歌声音频转换

信号显示：双语歌声转换（SVC）必须在极端的语音韵律下，将语音内容、旋律和说话人身份区分开来。关键词：inference、alignment、benchmark、code。代码/数据可用性需查看原文确认。

## 其他值得关注
- [Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.46404)
中文标题：容量应该分配到哪里？重新思考混合专家语言模型中的通道剪枝
关注理由：涉及推理与规划中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks](https://arxiv.org/abs/2612.45996)
中文标题：BenchAudit：Auditing Construct Validity 与 Oracle Reliability in App-Generation 基准s
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911)
中文标题：真实回报，误导性教训：金融大语言模型 (LLM) 代理中的幻象体验
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Universal-to-Specific: Dynamic Knowledge-Guided Multiple Instance Learning for Few-Shot Whole Slide Image Classification](https://arxiv.org/abs/2612.45802)
中文标题：从通用到具体：用于小样本全视野切片图像分类的动态知识引导多实例学习
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling](https://arxiv.org/abs/2612.46786)
中文标题：Step-Opt++：Evolutionary Data Synthesis 与 Solver-Verified Learning 面向 基于 LLM 的 Optimization Modeling
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for Omnimodal Video Reasoning](https://arxiv.org/abs/2612.46762)
中文标题：FasterOmni：Training-Free Codec-Aware 与 Pipeline-Accelerated Inference 面向 Omnimodal Video Reasoning
关注理由：涉及推理成本、延迟、吞吐和部署约束，可补充系统优化方向。
- [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525)
中文标题：OmniNWM-fast：Real-Time Interactive 4D World Modeling 面向 Autonomous Driving
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [U3M: Unbiased Multiscale Modal Fusion Model for Multimodal Semantic Segmentation](https://arxiv.org/abs/2612.46215)
中文标题：U3M：用于多模态语义分割的无偏多尺度模态融合模型
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [From Pixels to Sounds -- Towards Native Omni-Modal Understanding](https://arxiv.org/abs/2612.46057)
中文标题：从像素到声音——迈向原生全模态理解
关注理由：涉及语音与音频中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [WorldBind: Surfel-Anchored Memory for Persistent World Generation](https://arxiv.org/abs/2612.47186)
中文标题：WorldBind：Surfel-Anchored Memory 面向 Persistent World Generation
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med](https://arxiv.org/abs/2612.47157)
中文标题：基于LLaVA-Med的多标签胸部疾病分类的联邦多模态学习
关注理由：涉及多模态模型中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](https://arxiv.org/abs/2612.47121)
中文标题：Democratizing AI Safety Training：A 框架 面向 Federated Inference Guardrail Deployed on Language Models
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [On JEPA Isotropy](https://arxiv.org/abs/2612.47036)
中文标题：关于 JEPA 各向同性
关注理由：涉及代码智能中的新任务、数据或系统线索，可作为后续跟进清单的一部分。
- [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](https://arxiv.org/abs/2612.47006)
中文标题：MemResidue：衡量不断演变的智能体记忆中的风险传播
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](https://arxiv.org/abs/2612.46914)
中文标题：MnemBound：多租户代理记忆中的片段忠实、事件虚假回忆
关注理由：涉及检索、知识库问答与证据可靠性，可作为 RAG 评测和企业知识系统的补充线索。
- [Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems](https://arxiv.org/abs/2612.46899)
中文标题：口头安全，而非实际安全：衡量代理系统中的“所言与所行”安全差距
关注理由：涉及模型安全、护栏路由、风险分类或治理评测，可作为安全评测与治理工具链的补充线索。
- [Does Difficulty Survive Rewording? Formulation Sensitivity of LLM Difficulty Representations](https://arxiv.org/abs/2612.46852)
中文标题：难度是否能经受住措辞的改变？LLM难度表述的措辞敏感性
关注理由：涉及任务设置、指标和失效案例，可补充模型评测与回归测试。
- [The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs](https://arxiv.org/abs/2612.46851)
中文标题：萤火虫效应：多智能体大语言模型的新兴时态同步
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [TopoBound: From Pixel Proximity to Path Topology for Vision-Language Reasoning on Dense Maps](https://arxiv.org/abs/2612.46826)
中文标题：TopoBound：来自 Pixel Proximity to Path Topology 面向 Vision-Language Reasoning on Dense Maps
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。
- [Reading Behavior from Frozen Video Tokens via Structured Slot Readouts](https://arxiv.org/abs/2612.46810)
中文标题：通过结构化槽位读出从冻结视频令牌中读取行为
关注理由：涉及工具调用、执行反馈和可复用能力，可作为 Agent 工作流可靠性的补充线索。

## 阅读边界
- 自动排序会偏向有社区信号、代码信号和工程关键词的论文。
- 简报默认基于标题、摘要和公开元数据，不替代全文精读。
- 外部 API 限流或不可用时，相关信号会降级为空并在内部记录中保留说明。
