---
title: "AI每日精选 · 2026-11-26"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-26历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-26"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，连接程序化灵巧操作、长期视频记忆、连续表面表示、一步生成策略和视频创作 Agent。共同目标是在明确的中间结构上提高效率：程序、实体记忆、射线表面和局部预览都承担了这一角色。需要区分部署端的轻量化与训练、辅助进程承担的成本。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents

{{< paper-meta
  authors="Feixiang Ruan、Guodong Lv、Kewei Zhang、Wenbo Huang、Yintianrun Zhang、Qiang Wang、Ruiyang Si、Shunyu Yang、Shulong Jiang、Weicheng Duan、Rui Ni、Jianxin Bi、Lekai Wang、Yuze Fan、Haobo Li、Zeliang Fu、Jiankun Zhang、Duomin Wang、Enze Xie、Daquan Zhou"
  date="Tue, 24 Nov 2026 18:56:44 UTC"
  arxiv="2611.33144"
  arxivURL="https://arxiv.org/abs/2611.33144"
  fulltext="https://arxiv.org/html/2611.33144"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="灵巧操作与Agent"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 让编码 Agent 在仿真中探索并提炼可直接执行的灵巧操作程序。

**研究问题：** 在线反复调用大模型慢且不稳定，能否提前把任务经验写成可靠程序？

**核心方法：** PyRUA-Dex 先由多个探索 Agent 共享记忆，再蒸馏任务程序，通过分阶段失败分析和随机布局细化，最终冻结程序部署。

**技术亮点：** 大模型参与的是程序开发；执行端依赖明确目标、状态检测与控制流程，不需要持续语言推理。

**实验结果：** Bench2Dex 的26项任务按四种观测通道分别评估，并扩展到22自由度手的真机键盘、书写等演示；不同通道分数不能混为统一成功率。

**应用场景/方向联系：** 适合程序化控制、灵巧手与仿真到现实迁移。

**研究价值与局限：** 作者指出持续力控制和滑动接触仍弱；几何与时序规则难以替代细腻触觉反馈，物体随机化下装配成功率仅34.0%。

### Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation

{{< paper-meta
  authors="Shaoteng Liu、Shuai Yang、Wei Huang、Luozhou Wang、Song Han、Yukang Chen"
  date="Wed, 25 Nov 2026 18:54:03 UTC"
  arxiv="2611.34907"
  arxivURL="https://arxiv.org/abs/2611.34907"
  fulltext="https://arxiv.org/html/2611.34907"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视频生成与长期记忆"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 给流式视频生成器增加实体与场景记忆，以跨镜头保持状态。

**研究问题：** 长故事会忘记人物外观、地点及已经发生的变化，短上下文缓存难以保存这些信息。

**核心方法：** Agentic LongLive 使用独立的记忆与预填充工作进程，维护实体卡片并路由场景信息，异步为视频主模型提供条件。

**技术亮点：** 评测按镜头在线给提示，不读取未来提示，也不允许多次生成后择优。

**实验结果：** LongStory-Online 含25个故事、857镜头，分别测试状态、身份、地点和重访一致性；论文显示记忆机制改善长程一致性。

**应用场景/方向联系：** 适合叙事视频、持久世界状态和生成系统中的 Agent 记忆。

**研究价值与局限：** 需要额外GPU承担 Agent 与 prefill；LongLive-H3 的人评单镜头视觉质量并未优于独立生成，一致性收益不等于画质提升。

### FoundSurface: Feedforward Ray-Based 3D Scene Surface Reconstruction from Unposed Images

{{< paper-meta
  authors="Shenxing Wei、Jinxi Li、Zihui Zhang、Ajay Kumar、Wei Wang、Bo Yang"
  date="Wed, 25 Nov 2026 10:30:24 UTC"
  arxiv="2611.34128"
  arxivURL="https://arxiv.org/abs/2611.34128"
  fulltext="https://arxiv.org/html/2611.34128"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="3D表面表示"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1。"
>}}

**一句话总结：** 从几何基础模型的点图先验，预测可查询的连续表面。

**研究问题：** 点图易有噪声和空洞，怎样利用预训练几何知识重建更平滑且精细的表面？

**核心方法：** FoundSurface 从 VGGT 点图与相机预测出发，按查询射线选择视图及局部 surfel 特征，再用 Raylet 模块细化射线—表面距离。

**技术亮点：** 将全局拓扑定位与局部表面细化分开，既利用跨视图信息，也保留细节。

**实验结果：** 表1中 ScanNet++ 的距离 ADE 为0.132m，PriorDA为0.198m；去掉细化模块则为0.162m。其他域外数据集也分别报告。

**应用场景/方向联系：** 适合多视图重建、隐式表面与几何基础模型。

**研究价值与局限：** 上游点图和姿态误差会影响结果；距离误差改善不能直接证明纹理、薄结构和所有表面拓扑都正确。

### iMFPO: Improving Mean Flow Policy Optimization with Drift-Aware Velocity Alignment for Embodied Control

{{< paper-meta
  authors="Lisiyu Pan、Ting Huang、Zeyu Zhang、Hao Tang"
  date="Wed, 25 Nov 2026 07:43:15 UTC"
  arxiv="2611.33922"
  arxivURL="https://arxiv.org/abs/2611.33922"
  fulltext="https://arxiv.org/html/2611.33922"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Flow Matching与控制"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及效率实验。"
>}}

**一句话总结：** 用共享速度场学习一步生成动作的策略。

**研究问题：** 多步 flow 策略延迟高，但简单减少积分步数可能破坏控制质量。

**核心方法：** iMFPO 将瞬时速度与区间平均速度学习连接，在共享 actor 上配合分布漂移感知对齐和训练期动作指导。

**技术亮点：** 把单步有限区间生成作为训练目标，而非推理时直接截短原有积分过程。

**实验结果：** 表1比较 Go2、G1、H1、Spot 四种形态，并分别报告零潜变量和随机潜变量。Go2效率设置中，一步推理约0.41ms，对比64步方法15.57ms。

**应用场景/方向联系：** 适合低延迟生成策略、mean flow 和机器人强化学习。

**研究价值与局限：** 不同潜变量设置性能不同；训练指导和环境交互有成本，单步速度不能替代真实部署鲁棒性评估。

### VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation

{{< paper-meta
  authors="Xuanyu Zheng、Luoyuan Zhang、Yancheng Long、Haoyang Xu、Muxi Diao、Yuzhe Chen、Kaiyu Jiang、Bin Wen、Tingting Gao"
  date="Wed, 25 Nov 2026 11:59:44 UTC"
  arxiv="2611.34237"
  arxivURL="https://arxiv.org/abs/2611.34237"
  fulltext="https://arxiv.org/html/2611.34237"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视频创作Agent"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1。"
>}}

**一句话总结：** 让编码 Agent 能定位、预览和检查自己的视频草稿。

**研究问题：** 只检查代码是否运行，无法发现画面、节奏、声音和需求之间的偏差。

**核心方法：** VibeVideoAgent 用三种时间坐标组织媒体，提供七类跨渲染栈工具，把短上下文感知结果写入可追溯记录，并按需生成局部预览。

**技术亮点：** 将“看成品”变成有位置、有证据的反馈，降低全片重复渲染和上下文堆积。

**实验结果：** 239项任务中，Claude Opus 5.5 的 L3 平均评分从4.03到4.43；L2从98.87%到99.35%，但L1从99.92%降到98.59%，并非所有指标同时提高。

**应用场景/方向联系：** 适合视频自动化、工具型 Agent 与多模态自检。

**研究价值与局限：** 主评价含模型 judge，画质评分不等于人类满意度；感知、渲染和工具调用的额外成本需要计入。

## 📊 今日研究趋势

程序、实体记忆和连续几何为模型提供了可检查的中间结构，但也引入相应误差来源。

一步推理与流式生成把计算移到了训练或辅助工作进程，比较系统效率时必须计算全流程成本。

## 🏆 最值得关注的 3 篇

1. **[iMFPO: Improving Mean Flow Policy Optimization with Drift-Aware Velocity Alignment for Embodied Control](https://arxiv.org/abs/2611.33922)**：用共享速度场学习一步生成动作的策略。
2. **[PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents](https://arxiv.org/abs/2611.33144)**：让编码 Agent 在仿真中探索并提炼可直接执行的灵巧操作程序。
3. **[Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907)**：给流式视频生成器增加实体与场景记忆，以跨镜头保持状态。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
