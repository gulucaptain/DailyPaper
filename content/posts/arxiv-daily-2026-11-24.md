---
title: "AI每日精选 · 2026-11-24"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-24历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-24"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，从长时人形运动、潜动作预训练、第一视角手部重建，到自动工具库与双手灵巧操作。共同主题是把已有视频和交互经验转成可执行能力。建议重点比较几何重建、行为表征与物理控制之间的距离，以及不同论文如何检验长程约束、接触和迁移。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control

{{< paper-meta
  authors="Yue Huang、Tianshan Zhang、Zeyu Zhang、Jayeon Kang、Akide Liu、Sungjoon Choi、Dacheng Tao、Hao Tang"
  date="Mon, 23 Nov 2026 01:51:57 UTC"
  arxiv="2611.29897"
  arxivURL="https://arxiv.org/abs/2611.29897"
  fulltext="https://arxiv.org/html/2611.29897"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="机器人与运动生成"
  note="历史补遗；HF日榜：2026-11-24；原文核验：消融表、效率实验及结论。"
>}}

**一句话总结：** 把可恢复递归状态引入动作扩散，保持长时运动的空间约束。

**研究问题：** 滑窗生成容易忘记远处目标，单纯增加上下文又提高计算成本。

**核心方法：** Motion Mamba 2.0 结合局部注意力、可续接 Mamba 状态和持久内容记忆，并分解根部与身体运动生成。

**技术亮点：** 跨窗口传递状态，同时用缓存与算子优化减少重复计算；架构贡献和运行优化分别分析。

**实验结果：** 39.52秒 retargeted HiPHI 测试的 Root CE 为7.55cm、End CE 为13.64cm；4090上同一模型优化后延迟从1685.35降至276.14ms。

**应用场景/方向联系：** 适合人形机器人、长程动作生成与可控扩散。

**研究价值与局限：** 速度对比是同模型优化前后；工作主要处理运动控制，尚未解决需要接触力协调的物体操作。

### World Models as Native Latent Action Models

{{< paper-meta
  authors="Qinyue Li、Weijie Qiao、Qingyi Tao、Zerui Gong、Zhe Yang、Quanzhou Li、Taolin Zhang、Jinglin He、Zhonghua Wu、Chen Change Loy"
  date="Mon, 23 Nov 2026 16:01:06 UTC"
  arxiv="2611.30898"
  arxivURL="https://arxiv.org/abs/2611.30898"
  fulltext="https://arxiv.org/html/2611.30898"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="VLA与世界模型"
  note="历史补遗；HF日榜：2026-11-24；原文核验：第3节及策略实验。"
>}}

**一句话总结：** 让视频世界模型同时承担逆动力学和正动力学，产生更有物理含义的潜动作。

**研究问题：** 从人类及机器人视频学习动作时，潜变量可能混入外观变化，难以迁移控制。

**核心方法：** Native LAM 用共享预训练视频 DiT 的两种运行模式，经 dynamics registers 连接前后状态；冻结后给混合视频标注潜动作，再预训练 PAWlicy。

**技术亮点：** 以反事实运动对和运动学信息约束潜动作，策略部署时无需生成视频。

**实验结果：** 3.8B PAWlicy 在论文 RoboTwin 设置达到93.6%成功率，并进行了两项真机任务验证。

**应用场景/方向联系：** 适合 VLA 预训练、跨形态视频学习与动作表征。

**研究价值与局限：** 模拟成绩和两项真机测试不能证明广泛迁移；潜动作质量仍依赖视频教师与运动学监督。

### ViDiHand2: Unifying Video Diffusion Priors and Hand Geometry for 3D Hand Motion Reconstruction in the Wild

{{< paper-meta
  authors="Yuxi Wang、Yufei Liu、Chengkai Jin、Qingyue Chen、Wenqi Ouyang、Tianyi Wei、Kerui Ren、Siyuan Huang、Zhiqi Shen、Hongsheng Li、Xingang Pan"
  date="Mon, 23 Nov 2026 12:33:36 UTC"
  arxiv="2611.30597"
  arxivURL="https://arxiv.org/abs/2611.30597"
  fulltext="https://arxiv.org/html/2611.30597"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视觉与手部重建"
  note="历史补遗；HF日榜：2026-11-24；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 用几何约束与视频先验恢复单目第一视角双手的度量轨迹。

**研究问题：** 遮挡、尺度和检测失败会使手部重建在真实视频中不稳定。

**核心方法：** ViDiHand2 预测二维关节及 MANO 手形，再结合相机射线、置信度门控和视频生成先验，求解手腕深度与轨迹。

**技术亮点：** 将深度估计从直接回归转为受几何约束的求解，并把检测失败计入误差。

**实验结果：** 主表比较18种重新训练的基线，覆盖六个域内划分和一个野外数据集，同时报告绝对姿态、相对姿态、检测及抖动指标。

**应用场景/方向联系：** 适合人类动作数据提取、灵巧操作示范和第一视角理解。

**研究价值与局限：** 需要相机内参，而且采用离线处理；吞吐量高并不代表能直接用于在线闭环控制。

### ToolSmith: An Automatic Tool-Generation Framework for Multimodal Search Agents

{{< paper-meta
  authors="Rui Sun、Junhua Huang、Luca Zancato、Md Mofijul Islam、Kai-Wei Chang"
  date="Mon, 23 Nov 2026 18:48:02 UTC"
  arxiv="2611.31198"
  arxivURL="https://arxiv.org/abs/2611.31198"
  fulltext="https://arxiv.org/html/2611.31198"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent与工具学习"
  note="历史补遗；HF日榜：2026-11-24；原文核验：第3节及域内/域外实验。"
>}}

**一句话总结：** 从失败轨迹发现能力缺口，自动生成经过验证的可复用工具。

**研究问题：** 给搜索 Agent 更多工具不一定有效，重复和脆弱工具还会增加选择成本。

**核心方法：** ToolSmith 从基础工具库出发，挖掘缺口，先判断复用还是扩充，再生成 Python 工具并通过验证门禁，失败时反馈重试。

**技术亮点：** 将工具库增长作为独立学习过程，而不是在每道题中临时写一次代码。

**实验结果：** 实验使用三个域内和十个域外数据集，比较基础库、扩充库与不同规模模型，支持复用工具改善知识型多模态搜索的结论。

**应用场景/方向联系：** 适合多模态检索、工具调用和自动化能力积累。

**研究价值与局限：** 工具验证不能覆盖所有运行条件；评价涉及模型判分，应警惕 judge 偏差及跨模型迁移成本。

### DexDuet: Learning Contact-Preserving Bimanual Dexterity from Human Demonstrations

{{< paper-meta
  authors="Haoran Zhang、Haokai Ding、Han Zhou、Zuxing Lu、Heng Zhang、Xingxing Zuo"
  date="Mon, 23 Nov 2026 11:13:23 UTC"
  arxiv="2611.30495"
  arxivURL="https://arxiv.org/abs/2611.30495"
  fulltext="https://arxiv.org/html/2611.30495"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="双手灵巧操作"
  note="历史补遗；HF日榜：2026-11-24；原文核验：第3节、表1。"
>}}

**一句话总结：** 从单段人类示范中学习两只机器手的协调接触。

**研究问题：** 照搬手部关节轨迹，往往无法在不同机器人形态上保持物体运动和接触。

**核心方法：** DexDuet 让两个手策略共享网络并条件化对方观测，以手形图结构和手—物接触奖励约束动作，结合辅助初始化课程。

**技术亮点：** 将“像人的动作”转成相对几何与接触关系，而非只匹配关节角。

**实验结果：** 论文在四组基准、三种模拟器、五种形态中比较；报告 ADD-AUC 增益为11—41个百分点，并分别检查接触与轨迹误差。

**应用场景/方向联系：** 适合双手操作、示范迁移与接触感知模仿学习。

**研究价值与局限：** 主要证据来自仿真；各基准的 ADD-AUC 不能直接横向排名，接触奖励也依赖可靠的示范几何。

## 📊 今日研究趋势

从视频到控制不是单一转换：手部几何、潜动作和接触奖励分别解决不同层面的信息缺口。

长程可用性依赖状态与经验的持续保存；运动递归状态和可复用工具体现了两种不同实现。

## 🏆 最值得关注的 3 篇

1. **[World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898)**：让视频世界模型同时承担逆动力学和正动力学，产生更有物理含义的潜动作。
2. **[ViDiHand2: Unifying Video Diffusion Priors and Hand Geometry for 3D Hand Motion Reconstruction in the Wild](https://arxiv.org/abs/2611.30597)**：用几何约束与视频先验恢复单目第一视角双手的度量轨迹。
3. **[DexDuet: Learning Contact-Preserving Bimanual Dexterity from Human Demonstrations](https://arxiv.org/abs/2611.30495)**：从单段人类示范中学习两只机器手的协调接触。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
