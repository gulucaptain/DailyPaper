---
title: "AI每日精选 · 2026-11-27"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-27历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-27"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，讨论代码求解视觉任务、逆编码生成、推测式世界模型、Agent 与策略交接，以及3D布局编辑记忆。它们提供了不同的计算组织方式：先算后画、分层恢复、提前准备分支和按能力边界接管。阅读时重点判断效率提升来自哪一部分，以及任务范围的限制。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models

{{< paper-meta
  authors="Dezhi Luo、Fengyuan Yu、Haotian Zhang、Zehong Zhao、Ran Ji、Siyuan An、Huayi Qin、Qingying Gao、Zhongang Cai、Lei Yang、Ziqi Huang、Ruisi Wang、Maijunxian Wang、Hokin Deng"
  date="Wed, 25 Nov 2026 18:01:22 UTC"
  arxiv="2611.34813"
  arxivURL="https://arxiv.org/abs/2611.34813"
  fulltext="https://arxiv.org/html/2611.34813"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视觉推理与代码Agent"
  note="历史补遗；HF日榜：2026-11-27；原文核验：实验协议及主要结果。"
>}}

**一句话总结：** 把视觉任务转为可执行程序，检验视频生成是否是必要求解路径。

**研究问题：** 当解答能由首帧和指令计算时，直接生成视频可能不如先推理再渲染。

**核心方法：** Solve Vision with Code 给编码 Agent 相同首帧、提示和评分器，限制为一次尝试，由生成程序输出符合任务要求的视频。

**技术亮点：** 区分依赖视觉结构的程序与硬编码数值程序，分析求解策略，而不只看最终分数。

**实验结果：** 500项 VBVR 任务中，三个闭源编码 Agent 得分0.923、0.894、0.893，均高于最强视频模型超过0.22；还测试了可运行的开放权重模型。

**应用场景/方向联系：** 适合视觉推理、程序合成和视频模型评测。

**研究价值与局限：** 适用范围是能从首帧与提示计算解答的任务；不能据此断言程序在开放物理世界或未知动力学中普遍优于生成模型。

### Generation as Reverse Encoding

{{< paper-meta
  authors="Cheng Shi、Sibei Yang、Hanzhong Guo、Yipeng Qin、Pietro Lio、Yizhou Yu"
  date="Wed, 25 Nov 2026 17:40:56 UTC"
  arxiv="2611.34782"
  arxivURL="https://arxiv.org/abs/2611.34782"
  fulltext="https://arxiv.org/html/2611.34782"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="生成模型与表征"
  note="历史补遗；HF日榜：2026-11-27；原文核验：第3节、表1。"
>}}

**一句话总结：** 沿语义编码器的信息层次逆向生成图像。

**研究问题：** 从单一潜空间一次解码，可能没有利用编码器逐层丢弃信息的结构。

**核心方法：** RevFlow 从深层语义表征逐阶段恢复浅层特征直至像素，使用阶段条件与共享 HyC-DiT 骨干，以干净目标预测稳定参数共享。

**技术亮点：** 生成路径对应语义到细节的层级；“一步”指每阶段一步，不是整幅图像只调用一次网络。

**实验结果：** ImageNet 256×256 类条件设置，五轮训练的 RevFlow-XL FID为1.96，对照 RAE为2.16，论文报告累计前向计算约低11倍。

**应用场景/方向联系：** 适合 flow matching、语义 tokenizer 及生成—表征联合研究。

**研究价值与局限：** 计算比较依赖所选模型和训练预算，还需计入冻结编码器准备成本；单一分辨率结果不能自动推广到高分辨率视频。

### ShowNow: Fine-Grained Speculative Streaming for Responsive World Models

{{< paper-meta
  authors="Yiren Song、Guian Fang、Mike Zheng Shou"
  date="Wed, 25 Nov 2026 16:52:46 UTC"
  arxiv="2611.34693"
  arxivURL="https://arxiv.org/abs/2611.34693"
  fulltext="https://arxiv.org/html/2611.34693"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="交互世界模型"
  note="历史补遗；HF日榜：2026-11-27；原文核验：第3节、表1。"
>}}

**一句话总结：** 提前生成多种可能动作的未来，用户输入到来后立即选择分支。

**研究问题：** 实时视频的平均FPS足够，仍可能因等待下一次生成造成明显交互延迟。

**核心方法：** ShowNow 共享历史计算，维护动作条件分支树，命中候选动作时提交对应潜变量，再继续生成。

**技术亮点：** 直接优化输入到显示的延迟，区分模型、注意力实现及播放提前量的贡献。

**实验结果：** 单H100、1857次输入的协议中，SolarWM-FT 自动提前量设置P50为620ms，ShowNow优化设置约208ms；同表还给出匹配提前量和运行时对照。

**应用场景/方向联系：** 适合交互式世界模拟、游戏视频与推测生成。

**研究价值与局限：** 不同实现共同影响端到端数字，不能把全部加速归于模型；未命中分支或动作空间扩大时会增加浪费与延迟。

### Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation

{{< paper-meta
  authors="Kaipeng Fang、Yuhao Wang、Ji Zhang、Yunsong Zhou、Jingkuan Song、Lianli Gao"
  date="Tue, 24 Nov 2026 09:15:56 UTC"
  arxiv="2611.32238"
  arxivURL="https://arxiv.org/abs/2611.32238"
  fulltext="https://arxiv.org/html/2611.32238"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="VLA与Agent协作"
  note="历史补遗；HF日榜：2026-11-27；原文核验：第3节、表1。"
>}}

**一句话总结：** 显式学习 Agent 何时把任务交给低层策略。

**研究问题：** 高层规划正确，交接时的机器人状态仍可能落在策略能力范围之外。

**核心方法：** Boundary-Aware Policy Learning 用带起始状态边界的策略片段训练可靠交接，再从成功 rollout 扩展可接管范围。

**技术亮点：** 同时学习交接边界与扩大边界，减少高层 Agent 必须亲自处理的步骤。

**实验结果：** RoboTwin 2.0 表1中，clean训练到randomized测试的C2R成功率为98.4%；RoboDojo任务加权平均69.2%，两者不可互换。

**应用场景/方向联系：** 适合分层控制、VLA与工具型具身 Agent 的组合。

**研究价值与局限：** 成绩取决于数据收集和任务边界定义；仿真高成功率尚不足以证明现实长任务中的交接安全与泛化。

### LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing

{{< paper-meta
  authors="Yankuan Chi、Xin Lin、Baihan Yang、Yuheng Liu、Jason Li、Truong Nguyen"
  date="Wed, 25 Nov 2026 07:00:51 UTC"
  arxiv="2611.33885"
  arxivURL="https://arxiv.org/abs/2611.33885"
  fulltext="https://arxiv.org/html/2611.33885"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="3D可控编辑与记忆"
  note="历史补遗；HF日榜：2026-11-27；原文核验：第3节、表1—2及局限节。"
>}}

**一句话总结：** 把对象外观存入3D盒表面，减少多轮编辑中的遗忘。

**研究问题：** 连续移动、删除物体或切换视角，会让模型丢失此前观察到的外观。

**核心方法：** LayoutRecall 根据相机射线把潜变量写入对象盒表面单元，再按目标布局检索，以几何对齐条件注入 FLUX.2 编辑器。

**技术亮点：** 对象与背景分别维护记忆，并用对象条件注意力和对应损失强化身份保持。

**实验结果：** 真实场景单轮评测中，编辑成功率0.900、未编辑对象保留指标0.916；这些指标由 Grounding DINO 检测定义，另有多轮 LayoutLoop 测试。

**应用场景/方向联系：** 适合多轮可控生成、场景编辑和空间记忆。

**研究价值与局限：** 盒表面只是粗几何，邻近检索可能把外观带入空区域；背景恢复依赖已有视角，检测器分数也不等同完整编辑质量。

## 📊 今日研究趋势

计算路径本身是研究变量：程序求解、逆编码和推测分支都改变了从输入到结果的步骤。

跨轮一致性需要显式设计；控制交接边界和3D外观记忆分别处理动作与图像中的状态延续。

## 🏆 最值得关注的 3 篇

1. **[Generation as Reverse Encoding](https://arxiv.org/abs/2611.34782)**：沿语义编码器的信息层次逆向生成图像。
2. **[ShowNow: Fine-Grained Speculative Streaming for Responsive World Models](https://arxiv.org/abs/2611.34693)**：提前生成多种可能动作的未来，用户输入到来后立即选择分支。
3. **[Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation](https://arxiv.org/abs/2611.32238)**：显式学习 Agent 何时把任务交给低层策略。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
