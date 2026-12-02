---
title: "AI每日精选 · 2026-11-25"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-25历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-25"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，涵盖多机器人异步协作、空间表征、高分辨率图像生成、扩散强化学习和证据驱动的 Agent 决策。它们在不同层面处理计算与信息分配：哪些工作可以并行，哪些上下文必须保留，哪些奖励会误导更新。阅读时应同时看效果、预算和理论假设。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### ACAP: Asynchronous Coding Agents for Efficient Robot Control

{{< paper-meta
  authors="Zexin He、Rui Li、Yushi Lan、Chengkai Jin、Zhi Hou、Xingang Pan"
  date="Mon, 23 Nov 2026 18:52:19 UTC"
  arxiv="2611.31205"
  arxivURL="https://arxiv.org/abs/2611.31205"
  fulltext="https://arxiv.org/html/2611.31205"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="机器人与多Agent"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节、表1。"
>}}

**一句话总结：** 让多个机器人 Agent 异步思考和执行，减少彼此等待。

**研究问题：** 串行调用模型会浪费可并行的物理执行时间，但任务依赖又需要协调。

**核心方法：** ACAP 为不同机器人或控制组维护持久编码 Agent，由 hyper-agent 管理依赖和协作，允许推理与执行交叠。

**技术亮点：** 明确区分完全并行、并行—串行和协作任务，检验加速是否来自真正的并行空间。

**实验结果：** 25种任务/平台设置中，任务均衡平均耗时从19.04降到13.67分钟，约降低28.2%；30分钟进度 AUC 从62.3升到72.9。

**应用场景/方向联系：** 适合多机器人编排、具身 Agent 和异步工具系统。

**研究价值与局限：** 未完成任务按至少30分钟处理，不能当成全部成功的平均耗时；并行控制仍需要处理资源冲突与物理约束。

### S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence

{{< paper-meta
  authors="Muxin Fu、Peike Yu、Guibin Zhang、Wenrui Zhou、Runze Liu、Lang Feng、Fuchao Yang、Feng Chen、Yixuan Li、Mengao Zhang、Shiying Zhang、Wen Shen、Ling Pan、Shuicheng Yan、Bo An"
  date="Sat, 21 Nov 2026 08:22:21 UTC"
  arxiv="2611.28649"
  arxivURL="https://arxiv.org/abs/2611.28649"
  fulltext="https://arxiv.org/html/2611.28649"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="多模态与空间推理"
  note="历史补遗；HF日榜：2026-11-25；原文核验：空间能力分析、表1。"
>}}

**一句话总结：** 用少量空间 token 支持多视图融合和视角变换。

**研究问题：** 反复调用外部几何工具代价高，直接 VLM 问答又容易混淆观察视角。

**核心方法：** S-Mind 学习紧凑空间表征，将不同视图的信息融合，并在目标视角下重表达，再用于问题回答。

**技术亮点：** 通过几何探针和对空间 token 的干预，检查中间表征是否实际影响答案。

**实验结果：** 同为 Qwen3.5-4B、单H100并发八题时，MindCube-Tiny 耗时从 SpatialClaw 的111.74秒降至1.38秒，准确率56.95%升到88.00%；ViewSpatial 也单独报告。

**应用场景/方向联系：** 适合多视角问答、空间智能和低调用成本的 VLM。

**研究价值与局限：** 速度收益对应特定工具基线和并发设置；紧凑表征可能丢失细节，不能据此推断任意空间任务均有百倍加速。

### Qwen-Image-HD: Autoregressive Diffusion for High Definition Image Generation

{{< paper-meta
  authors="Zihao Liu、Zekai Zhang、Shengming Yin、Zikai Zhou、Donghao Zhou、Chenyang Zhu 等"
  date="Tue, 24 Nov 2026 14:52:10 UTC"
  arxiv="2611.32736"
  arxivURL="https://arxiv.org/abs/2611.32736"
  fulltext="https://arxiv.org/html/2611.32736"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="高分辨率图像生成"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节、表1。"
>}}

**一句话总结：** 用邻接细节和全局缩略图逐块生成高分辨率图像。

**研究问题：** 整幅4K图像直接做全局注意力成本高，独立分块又会造成接缝和布局不一致。

**核心方法：** Qwen-Image-HD 以约1K局部块为预测单元，结合左/上邻接潜变量和历史画布缩略图，并用共享画布坐标对齐。

**技术亮点：** 推理沿反对角线并行推进，在保持局部依赖的同时利用多GPU，兼顾粗布局与边界细节。

**实验结果：** 论文在 Qwen-Image-Bench 的4K设置比较质量、美学、文本对齐及真实感，并给出与全幅微调和其他高分辨率方法的效率比较。

**应用场景/方向联系：** 适合可扩展图像生成、局部—全局条件建模与分布式采样。

**研究价值与局限：** 分块顺序限制了信息传播；跨远距离对象一致性和画布接缝仍需检查，多GPU吞吐不等于单卡延迟。

### Reinforcing Diffusion Models by Instantaneous Trajectory Distribution Matching

{{< paper-meta
  authors="Yihong Luo"
  date="Mon, 23 Nov 2026 16:42:40 UTC"
  arxiv="2611.30986"
  arxivURL="https://arxiv.org/abs/2611.30986"
  fulltext="https://arxiv.org/html/2611.30986"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="生成模型理论与RL"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节及强化学习实验。"
>}}

**一句话总结：** 纠正行为分布与策略不一致时，扩散强化学习的梯度偏差。

**研究问题：** CFG、离策略样本和粗粒度 rollout 会破坏带符号奖励加权回归的基线不变性。

**核心方法：** iTDM 从轨迹分布匹配的无穷小极限构造更新，以辅助去噪器估计行为分布速度，再建立时间局部的奖励引导目标。

**技术亮点：** 把行为—策略不匹配显式纳入推导，而非默认策略速度等于采样分布速度。

**实验结果：** 论文用生成奖励优化及消融比较不同更新规则，并检查基线、行为分布与辅助模型的作用；核心证据同时包括理论推导和实证。

**应用场景/方向联系：** 适合 diffusion/flow 后训练、奖励优化和离策略学习。

**研究价值与局限：** 理论校正依赖辅助估计达到相应条件；有限容量去噪器仍会引入误差，不能把推导中的不变性写成无条件保证。

### Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe

{{< paper-meta
  authors="Richmond Sin Jing Xuan、Peilin Feng、Wenbin Wang、Soujanya Poria"
  date="Tue, 24 Nov 2026 16:17:51 UTC"
  arxiv="2611.32884"
  arxivURL="https://arxiv.org/abs/2611.32884"
  fulltext="https://arxiv.org/html/2611.32884"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent与主动感知"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节、表1。"
>}}

**一句话总结：** 根据 Agent 已掌握的证据奖励行动，而非只奖励猜对答案。

**研究问题：** 模型有时在信息不足时作答，也会在证据充分后仍然无效探索。

**核心方法：** RLVB 在可计算真实后验的训练环境中，用后验信念提供过程奖励，判断继续获取信息还是结束回答。

**技术亮点：** 把“知道多少”锚定于可观测证据，区别于让 LLM 自报置信度或用知道答案的 judge 判每一步。

**实验结果：** 三种 VLM 在 HiddenGames、Pro-Worlds、RoboQuest 上与模仿、结果奖励及 judge 奖励比较；后两者为训练外评测，结果支持证据感知训练的迁移。

**应用场景/方向联系：** 适合主动视觉、部分可观测规划及 Agent 停止决策。

**研究价值与局限：** 精确后验只在特定训练环境可得，真实机器人并无这一 oracle；跨域改进不意味着后验校准已解决。

## 📊 今日研究趋势

效率并不只是缩小模型：异步执行、紧凑空间token和局部分块都利用了任务结构。

奖励正确性需要更细的假设：扩散更新要考虑行为分布，主动感知则要考虑模型实际取得的证据。

## 🏆 最值得关注的 3 篇

1. **[Reinforcing Diffusion Models by Instantaneous Trajectory Distribution Matching](https://arxiv.org/abs/2611.30986)**：纠正行为分布与策略不一致时，扩散强化学习的梯度偏差。
2. **[Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe](https://arxiv.org/abs/2611.32884)**：根据 Agent 已掌握的证据奖励行动，而非只奖励猜对答案。
3. **[S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence](https://arxiv.org/abs/2611.28649)**：用少量空间 token 支持多视图融合和视角变换。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
