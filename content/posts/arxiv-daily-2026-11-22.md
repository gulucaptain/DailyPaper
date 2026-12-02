---
title: "AI每日精选 · 2026-11-22"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-22历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-22"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，分别讨论扩散蒸馏、视频深度、世界模型评测、统一视觉理解与 Agent 自我改进。共同问题是：模型压缩或能力整合之后，究竟保住了哪些信息？阅读时可以对照分布多样性、几何一致性和组合任务成功率，区分一个指标的进步与完整系统能力的提升。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### Posterior Matching Distillation

{{< paper-meta
  authors="Hidir Yesiltepe、Julius Berner、Arash Vahdat、Pinar Yanardag"
  date="Thu, 19 Nov 2026 18:59:57 UTC"
  arxiv="2611.26629"
  arxivURL="https://arxiv.org/abs/2611.26629"
  fulltext="https://arxiv.org/html/2611.26629"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="生成模型理论"
  note="历史补遗；HF日榜：2026-11-20；原文核验：第3节及主要生成结果表。"
>}}

**一句话总结：** 用一族后验均值约束，蒸馏可变步数的随机扩散学生。

**研究问题：** 少步蒸馏容易牺牲样本多样性，怎样保留教师的条件分布？

**核心方法：** 对固定噪声状态下的学生样本作指数重加权，再匹配教师在偏移输入处给出的后验均值。高斯加噪使这些目标能由教师直接计算。

**技术亮点：** 开放邻域内的倾斜均值约束可唯一确定后验，因而无需另训学生 score 网络；采样预算可在训练时间网格内变化。

**实验结果：** SDXL 和 FLUX.2 [klein] 4B 的实验中，作者报告四步方案在所比较方法中取得最低 FID，同时检查提示对齐和感知质量。

**应用场景/方向联系：** 适合关注扩散蒸馏、条件分布识别及效率—多样性权衡的读者。

**研究价值与局限：** 理论依赖总体损失为零和足够丰富的约束；有限样本训练并不自动满足这些条件，“任意步数”也受训练网格限制。

### Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth

{{< paper-meta
  authors="Peiyun Hu、Marko Mihajlovic、Lyndon Duong、Lahav Lipson、Wei Dong、Amaël Delaunoy、Stephan R. Richter、Vladlen Koltun"
  date="Thu, 19 Nov 2026 18:55:41 UTC"
  arxiv="2611.26603"
  arxivURL="https://arxiv.org/abs/2611.26603"
  fulltext="https://arxiv.org/html/2611.26603"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视觉与3D"
  note="历史补遗；HF日榜：2026-11-20；原文核验：方法节、深度与视频评估。"
>}}

**一句话总结：** 把清晰的单帧度量深度扩展为更稳定的多帧几何估计。

**研究问题：** 深度边缘锐利与跨帧一致性往往难以兼顾，焦距变化又会干扰绝对尺度。

**核心方法：** Depth Pro2 使用多视图 Transformer，围绕按焦距归一化的逆深度建模；已知内参时直接利用，未知时使用视场角估计模块。

**技术亮点：** 将尺度处理与多帧特征融合结合，减少把相机差异误当场景深度变化的风险，并提供不同规模的模型。

**实验结果：** 论文通过单图及视频深度实验比较精度、边界细节和时间一致性，展示多帧建模的收益；不同模型的速度和精度存在取舍。

**应用场景/方向联系：** 可作为空间智能、场景重建与视频几何感知的基础模块。

**研究价值与局限：** 绝对深度仍受相机参数估计和域外场景影响；预测深度的稳定性不能替代闭环机器人上的验证。

### Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation

{{< paper-meta
  authors="Yuzhi Huang、Jie Wu、Fanding Huang、Junchao Lin、Weichen Zhang、Ziyi Xiong 等"
  date="Thu, 19 Nov 2026 17:15:38 UTC"
  arxiv="2611.26444"
  arxivURL="https://arxiv.org/abs/2611.26444"
  fulltext="https://arxiv.org/html/2611.26444"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="世界模型与机器人"
  note="历史补遗；HF日榜：2026-11-20；原文核验：基准设计及主结果。"
>}}

**一句话总结：** 用“会想、会做、能否组合”三个层次检验世界模型。

**研究问题：** 视觉合理的视频是否真的包含任务规划与执行能力？

**核心方法：** Mind2Act World 将任务拆成 Mind、Act 及二者组合，以30项任务、180种配置分别测量推理、动作生成与联合完成。

**技术亮点：** 让分项能力与组合能力接受独立检查，避免用漂亮画面或单步成功替代任务成功。

**实验结果：** 作者报告最强结果在三个层次分别为52.7%、39.0%和12.0%；组合任务明显更难，暴露了推理与执行之间的缺口。

**应用场景/方向联系：** 适合世界模型、具身推理与评测设计，尤其有助于判断生成质量指标之外还缺什么。

**研究价值与局限：** 这是特定任务与配置下的诊断，不是现实机器人成功率；三项最强成绩也不意味着由同一系统同时取得。

### HiUni: Harmonizing Understanding and Generation in Shared Visual Space

{{< paper-meta
  authors="Jiahao Hu、Jingdong Du、Yichen Zhang、Yi Song、Zhenyu Zhang、Jiaxin Niu、Ruihang Li、Xiangzhao Hao、Yiqian Zhang、Yong Huang、Zefeng Zhang、Zheyuan Gu、Shuohuan Wang"
  date="Thu, 19 Nov 2026 13:37:47 UTC"
  arxiv="2611.26107"
  arxivURL="https://arxiv.org/abs/2611.26107"
  fulltext="https://arxiv.org/html/2611.26107"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="多模态与视觉"
  note="历史补遗；HF日榜：2026-11-20；原文核验：模型设计、表1。"
>}}

**一句话总结：** 在共享视觉语言骨干上增加密集预测，并尽量保留原有理解能力。

**研究问题：** 像素级任务需要细节，而通用 VLM 更重语义，怎样让同一模型兼顾两者？

**核心方法：** HiUni 复用视觉编码器与 Transformer，增加像素预测路径，并通过 HiGate 将细粒度信息送入密集输出。

**技术亮点：** 重点不是为每项任务建立独立大模型，而是控制高分辨率细节与共享语义表征之间的信息交换。

**实验结果：** 表1的七项越高越好指标均值为75.56，官方基线为75.61；各任务有升有降，说明保留能力的结论需要按任务查看。

**应用场景/方向联系：** 连接 VLM、统一视觉建模和密集理解，适合研究共享表征的能力冲突。

**研究价值与局限：** 均值接近不能证明完全没有遗忘；新增预测头、训练数据与计算量也应计入比较。

### AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher

{{< paper-meta
  authors="Guoxin Chen、Shuang Sun、Fanzhe Meng、Xinyu Tang、Ruihua Song、Wayne Xin Zhao"
  date="Thu, 19 Nov 2026 17:57:59 UTC"
  arxiv="2611.26510"
  arxivURL="https://arxiv.org/abs/2611.26510"
  fulltext="https://arxiv.org/html/2611.26510"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent与自我改进"
  note="历史补遗；HF日榜：2026-11-20；原文核验：Skill-FT流程及对照实验。"
>}}

**一句话总结：** 让 Agent 自动整理行为技能，并用其指导教师生产训练轨迹。

**研究问题：** 仅模仿成功轨迹可能复制低效行为，怎样让训练数据更有针对性？

**核心方法：** AutoMaster 分析任务轨迹，形成自然语言技能，再进行数据选择、教师引导与评估闭环；学生通过 Skill-FT 学习这些轨迹。

**技术亮点：** 技能用于改变教师的决策过程，而不只是给最终答案增加说明；测试时不必保留训练时的技能提示。

**实验结果：** 在控制教师、任务、数据规模和 SFT 设置的比较中，4B/9B 学生在 Terminal、Search、Doc2Repo 上相对无引导成功轨迹 SFT 提高1.42—8.99个百分点。

**应用场景/方向联系：** 可用于工具调用、编码 Agent 和自动化训练数据建设。

**研究价值与局限：** 收益依赖教师质量及技能提炼；成功筛选也可能遗漏有价值的失败经验，跨环境效果仍需检验。

## 📊 今日研究趋势

分布、几何和组合能力需要分开检验。少步采样的FID、深度稳定性与任务成功率回答的是不同问题。

共享骨干与自动技能整理都在复用已有知识，但保留旧能力和筛选新数据仍需独立对照。

## 🏆 最值得关注的 3 篇

1. **[Posterior Matching Distillation](https://arxiv.org/abs/2611.26629)**：用一族后验均值约束，蒸馏可变步数的随机扩散学生。
2. **[Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://arxiv.org/abs/2611.26603)**：把清晰的单帧度量深度扩展为更稳定的多帧几何估计。
3. **[HiUni: Harmonizing Understanding and Generation in Shared Visual Space](https://arxiv.org/abs/2611.26107)**：在共享视觉语言骨干上增加密集预测，并尽量保留原有理解能力。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
