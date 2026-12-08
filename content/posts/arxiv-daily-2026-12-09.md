---
title: "AI每日精选 · 2026-12-09"
date: "2026-12-09T05:56:33+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "生成模型理论"]
categories: ["ArXiv 每日精选"]
description: "八篇精选：可学习DiT循环、可检查空间任务图、多人物动作编排、触觉操作、紧凑世界模型、主动视频理解、Agent记忆与离散扩散理论。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-08"
arxiv_counts: {"cs.CV": 781, "cs.RO": 335, "cs.AI": 901, "cs.LG": 927, "cs.GR": 42, "cs.MM": 22}
---

本期精选八篇，围绕模型如何分配计算、保留关键状态并可靠使用经验展开：DiT循环能否学出来，空间任务图为何需要节点检查，多人物视频如何分离身份与动作？机器人部分关注触觉统一表示和小型潜空间策略，另有主动视频助手、超长周期Agent记忆评测，以及解释离散扩散并行边界的理论工作。

## 📄 论文精选

### JELLO: Learning to Loop Diffusion Transformers for Reward Alignment

{{< paper-meta
  authors="Leo Zhu、Abhinav Shrivastava、Anirud Aggarwal"
  date="Sat, 5 Dec 2026 16:35:28 UTC"
  arxiv="2612.09015"
  arxivURL="https://arxiv.org/abs/2612.09015"
  fulltext="https://arxiv.org/html/2612.09015"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="Diffusion、推理效率"
  note="原文核验：第3节、表1/2、第5节。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：把预训练DiT中哪些层重复、在哪个去噪步骤重复，变成可学习的计算分配问题。

**研究问题**：增加去噪步数之外，能否通过复用Transformer层提升生成质量，同时控制计算预算？

**核心方法**：JELLO用进化搜索选择循环日程，并为每个候选训练轻量NoRA适配器；后代继承父代适配权重，使结构搜索与权重适应共同推进。

**技术亮点**：日程优化后直接固定用于推理，不必每次生成重新搜索。论文同时比较只训练适配器、手工循环和测试时采样扩展，区分收益来自哪里。

**实验结果**：表1中Scale-RAE DiT-9.8B的DPG分数为83.85，Loop Guidance为82.55；对应35.3与143.7 TMACs，约减少75%推理计算。这里是运算量比较，不是端到端延迟或训练总成本减少75%。

**应用场景/方向联系**：适合生成模型推理预算分配及奖励对齐研究，也可与奖励微调组合。

**研究价值与局限**：需为每个骨干—奖励组合支付一次优化成本，且依赖可微奖励。作者观察到过度锐化、重复物体和奖励投机；更高偏好分数不能直接视为真实性或所有视觉质量提升。

### SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning

{{< paper-meta
  authors="Yuxin Wang、Zhenxing Mi、Tianyuan Qu、Dan Xu"
  date="Sat, 5 Dec 2026 16:40:51 UTC"
  arxiv="2612.09018"
  arxivURL="https://arxiv.org/abs/2612.09018"
  fulltext="https://arxiv.org/html/2612.09018"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="空间推理、工具Agent"
  note="原文核验：第3节、表1—3、第5节。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：先声明可检查的中间证据，再执行工具，让空间推理错误在节点边界暴露。

**研究问题**：长工具链容易把早期分割、测量错误一路传到最终答案，中间输出又难以核查。

**核心方法**：SpaDAG把问题转为DAG，节点声明输入和输出契约，执行器按拓扑顺序调用重建、分割和几何工具。返回值形式检查及工具使用检查触发重试；规划器可单独学习执行验证过的计划。

**技术亮点**：图本身不包含代码：它约束需要交付什么证据，节点内仍允许自由编程。隔离节点上下文，也避免上游试错过程挤占下游推理空间。

**实验结果**：相同Qwen3.6-27B、工具及步骤预算下，五个基准平均分72.3，对比SpatialClaw的65.2。表1中只有任务图时为63.0，加检查到67.9，再学习规划器到72.3，说明收益不是画出DAG就能获得。

**应用场景/方向联系**：适用于多视角空间问答、测量工具链，以及需要可审计中间产物的Agent设计。

**研究价值与局限**：检查不依赖真值，并不保证几何结果正确；细粒度距离仍受重建和分割误差限制。节点检查增加模型调用，实验主要集中于27B级Qwen骨干。

### MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

{{< paper-meta
  authors="Agneet Chatterjee、Chitta Baral、Yezhou Yang、Radomír Měch、Kevin Blackburn-Matzen、Matheus Gadelha、Oindrila Saha"
  date="Sun, 6 Dec 2026 22:31:19 UTC"
  arxiv="2612.10066"
  arxivURL="https://arxiv.org/abs/2612.10066"
  fulltext="https://arxiv.org/html/2612.10066"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="视频生成、可控生成"
  note="原文核验：第3.3节、表2/3、第4.6与5节。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：把人物身份、场景轨迹和身体动作分开控制，让参考动作可跨人物、位置与时间复用。

**研究问题**：像素对齐的动作控制常把姿态、位置和视角绑在一起，难以组成多人物表演。

**核心方法**：MoTIF从自然视频抽取因子化控制，将身份图、框轨迹和姿态视频编码为无噪声条件token。身份与动作索引分别绑定目标区域，区域注意力限制每个目标token读取对应人物与动作片段。

**技术亮点**：同一人物能沿时间轴切换动作参考、插入关键帧或留出无动作控制区间；动作参考无需与输出保持同一空间朝向。

**实验结果**：表3从2人扩展到6人、共同执行指定动作时，PA-MPJPE由89.3增至91.8毫米，身份准确率由97.4%降至93.9%。消融显示去掉区域注意力会明显增加身份互换，支持显式绑定的作用。

**应用场景/方向联系**：适合多角色视频编排、表演迁移与可编辑生成工作流。

**研究价值与局限**：多人物扩展实验并不代表任意复杂互动都可靠。作者把人物重叠、更细的面部表情、3D框轨迹与更高效控制表示列为后续方向；当前控制仍依赖预处理得到的姿态和轨迹质量。

### TouchWAM: Unification Unlocks Scale for Tactile Dexterous World Action Models

{{< paper-meta
  authors="Jianyi Zhou、Yunhao Li、Jiangbo Pei、Feiyang Hong、Maosheng Sun、Kai Tang、Junyu Qu、Daoxuan Zhang、Yujie Wei、Yongjue Cen、Xushi Wang、Weisheng Dai、Ziteng Gao、Kaiyu Hu、Weili Guan、Shuo Yang"
  date="Sun, 6 Dec 2026 11:55:08 UTC"
  arxiv="2612.09653"
  arxivURL="https://arxiv.org/abs/2612.09653"
  fulltext="https://arxiv.org/html/2612.09653"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="灵巧操作、触觉、世界动作模型"
  note="原文核验：第3—4节、第6节、表6/7。"
>}}

**一句话总结**：先统一手、触觉和手臂坐标表示，再把触觉预测与动作纠偏接入世界动作模型。

**研究问题**：不同机器人手和传感器的数据难以直接混合，而大量人类视频没有触觉测量。

**核心方法**：TouchWAM用共享触觉潜变量、手部槽位和手臂动作坐标统一数据；视觉触觉估计器把人类视频中的接触估计接入相同表示。视频—动作扩散骨干增加触觉流，并利用预测与实测触觉的差异纠正动作或提前重规划。

**技术亮点**：方法同时处理数据兼容性和在线反馈，视觉推断的触觉用于扩大预训练覆盖，真实传感器则用于执行时反馈，两者不能混为真实触觉标注。

**实验结果**：预训练语料共8048小时。表7的HandsOn Core-50宏平均成功率为43.0%，OpenWAM为29.1%；表6的UniVTAC为93.0%，PhysWord为90.3%。部分基线引用已发表报告，比较需保留各自训练与评估条件。

**应用场景/方向联系**：适合跨手型迁移、触觉世界模型和接触丰富的灵巧操作研究。

**研究价值与局限**：统一表示仍需要手型与传感器映射；从视频估计接触不能消除遮挡和力不可观测性。较强基准成绩也不意味着任意新传感器可直接零样本部署，预训练规模及系统工程成本不低。

### JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

{{< paper-meta
  authors="Yanxu Meng、Yibin Yan、Ya Zhang、Weidi Xie"
  date="Fri, 4 Dec 2026 17:50:36 UTC"
  arxiv="2612.10944"
  arxivURL="https://arxiv.org/abs/2612.10944"
  fulltext="https://arxiv.org/html/2612.10944"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="机器人控制、潜空间世界模型"
  note="原文核验：第3节、表1—3、第5节。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：在一个共同学习的潜空间里同时预测动态和动作，用很小的策略完成闭环控制。

**研究问题**：固定视觉表示未必保留控制所需变化，而视频生成或采样式规划会增加执行成本。

**核心方法**：JAM将每次多视角观测压成一个状态token，共享因果预测器既能按动作预测状态变化，也能按语言直接生成动作块。视觉编码器与转移、动作目标联合训练。

**技术亮点**：分布正则抑制表示坍缩，运动对齐避免潜状态只保留容易预测的静态外观；部署每个动作块只需一次前向，无需本体感觉输入。

**实验结果**：表1中0.09B模型在LIBERO平均成功率98.4%，A100查询延迟25.7毫秒；pi0.5与Fast-WAM分别为259.1和515.7毫秒。表2中0.37B版RoboTwin平均84.64%，低于Fast-WAM的91.83%，因此优势应理解为效率与性能的取舍。

**应用场景/方向联系**：适合低延迟机器人策略、JEPA式表示学习及紧凑世界模型。

**研究价值与局限**：单token压缩可能丢失接触处的细微几何；运动目标受腕部相机运动干扰。成功示范对失误与恢复覆盖不足，预测示范动态不等于已经学会所有纠错动作。

### MIRAGE: Unlocking Proactive Video Understanding from Image Streams

{{< paper-meta
  authors="Moritz Böhle、Hedi Ben Younes、Hala Chafik、Amélie Royer"
  date="Mon, 7 Dec 2026 18:06:52 UTC"
  arxiv="2612.11602"
  arxivURL="https://arxiv.org/abs/2612.11602"
  fulltext="https://arxiv.org/html/2612.11602"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="流式VLM、主动视频理解"
  note="原文核验：第3节、表1—3、图5。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：用静态图像构造带精确回应时机的训练流，让视频助手学习何时说话、何时保持沉默。

**研究问题**：流式助手既需主动捕捉事件，又要记住历史；密集时序标注昂贵，长期保存图像token也消耗显存。

**核心方法**：MIRAPIX将图文样本转为合成图像流，按构造给出回答和时间；MIRAVID对真实视频先叙述再生成对话。模型通过跨注意力逐帧读图，不把图像token存入KV缓存。

**技术亮点**：历史视觉信息可保留在帧标记、时间戳等文本token中。表3通过阻断这些token的读取观察性能下降，揭示低内存处理仍依赖可访问的历史载体。

**实验结果**：表1中0.8B版主动任务平均分40.3，高于该表最佳基线37.2；表2显示加入预微调阶段后各骨干主动分数提升4.1—16.1。图5在单H100上比较长流准确率与峰值显存，而非宣称所有内存开销恒定。

**应用场景/方向联系**：适合实时视觉助手、事件提醒和长期视频监测，也为训练小型流式VLM提供数据构造思路。

**研究价值与局限**：合成图像流与真实连续运动仍有差异；文本标记承载历史并不等于无损保存视觉细节。部分回答质量由LLM裁判评估，基准优势不能直接替代实际部署的误报率检验。

### DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?

{{< paper-meta
  authors="Dongyang Fan、Alex Gronskiy、JP Vasseur、Besmira Nushi"
  date="Mon, 7 Dec 2026 11:44:52 UTC"
  arxiv="2612.10884"
  arxivURL="https://arxiv.org/abs/2612.10884"
  fulltext="https://arxiv.org/html/2612.10884"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="Agent记忆、持续学习、自我改进"
  note="原文核验：第3—5节、表2、图3—8。HF收录：2026-12-08；收录日期非首次提交日期。"
>}}

**一句话总结**：把省下探索token和真正提高成功率分开评估，揭示长周期Agent记忆的不稳定性。

**研究问题**：保存经验是否真的让后续任务更好，还是只减少重复搜索，甚至把错误规则长期固化？

**核心方法**：DejaVuBench覆盖六个任务套件，区分跨任务持续学习和同任务重复尝试；比较上下文记忆、文件记忆和外部记忆，并设置政策变化、无关干扰及不同验证反馈。

**技术亮点**：每轮跨任务运行处理约600万—3500万新token，报告多个随机种子的均值与波动；重复尝试还与独立采样比较，避免把更多计算误当成学习。

**实验结果**：表2中GPT-6.1-Sol在APIArch的无记忆成功率为72.2±1.1%，文件记忆为32.4±41.0%，上下文学习为79.9±0.5%。这展示同一任务中记忆形式与种子波动的重要性，不代表所有模型或任务都因记忆退步。

**应用场景/方向联系**：适合设计长期运行的编码Agent、业务流程助手及经验库评测。

**研究价值与局限**：受控套件无法覆盖全部真实工作流；图3的Mem0 token统计未计入记忆提取模型开销。结论是经验复用需要校验适用条件和更新旧规则，而不是记忆普遍无效。

### Finite-Round Theory of Discrete Diffusion: Dependency Depth and Space-Time Information Bounds

{{< paper-meta
  authors="Zheng Chen、Bin Zheng、Haohao Huang、Anlong Chen"
  date="Sun, 6 Dec 2026 14:42:36 UTC"
  arxiv="2612.09773"
  arxivURL="https://arxiv.org/abs/2612.09773"
  fulltext="https://arxiv.org/html/2612.09773"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="离散Diffusion、生成模型理论"
  note="原文核验：表1、定理1/5/6/7及证明。"
>}}

**一句话总结**：并行去噪能减少多少顺序轮次，取决于依赖深度以及信息跨图传播的容量。

**研究问题**：连续时间长度、网络求值次数和同步生成轮次并非同一概念，直接用去噪步数比较并行性容易混淆。

**核心方法**：论文对严格正条件概率的分层DAG分布构造逐层并行刷新过程；对独立噪声初始化的同步图局部采样器，分析跨割信息容量及消息到达远端所需时间。

**技术亮点**：下界把传播延迟与传输必要信息的时间相加，而不只是取两者最大值；在满足整数边带宽约束的树上，用分包流水传输匹配相应尺度。

**实验结果**：这是一篇理论论文，主要结果不是模型榜单。定理1给出随依赖深度h线性、随维度d、最小条件质量α和误差ε对数变化的轮次上界；定理5给出N至少为r_C加J/B_C的必要条件，树上复制任务取得匹配量级。

**应用场景/方向联系**：适合分析离散扩散语言模型的并行上限、局部注意力和量化通信设计。

**研究价值与局限**：构造上界依赖可用的条件分布，不能直接视为训练所得网络的实际加速保证。图局部性、独立初始化及带宽假设限定下界适用范围；本文未独立复核全部证明，也不把理论轮次换算为GPU耗时。

## 📊 今日研究趋势

**显式结构让控制更容易检查。** SpaDAG把中间证据写成契约，MoTIF把人物和动作的对应关系写进注意力，TouchWAM统一跨手型表示；结构的价值需要通过消融确认，并非形式更复杂就自然更准确。

**紧凑状态是效率来源，也可能成为信息瓶颈。** JAM的一状态token与MIRAGE的文本历史载体都节省计算或内存，但接触细节与历史视觉细节可能丢失。应同时测成功率、延迟及失败类型。

**更多计算和更多记忆都不保证更好。** JELLO展示计算分配可以学习，DejaVuBench提醒经验需要更新和校验；离散扩散理论则说明，即便并行执行，依赖传播仍有不可忽略的顺序成本。

## 🏆 最值得关注的 3 篇

1. **TouchWAM**：关注触觉表示统一、跨手型数据扩展与在线反射如何协同。
2. **SpaDAG**：任务图本身不够，节点检查和规划学习的消融更值得阅读。
3. **DejaVuBench**：为长期Agent提供反例与评估方法，尤其应关注种子方差及陈旧经验。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-09T06:06:33+08:00（Asia/Singapore）。
