---
title: "AI每日精选 · 2026-11-28"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-28历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-28"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇近期研究，覆盖人类示范转机器人数据、可探索3D世界、流式视频压缩、Agent 蒸馏及 real-to-sim 评测。它们共同关心如何把昂贵的一次性过程变得可复用、可比较。数据扩增、缓存节省和统一评测各有不同口径，不能简单等同于新信息或真实能力的增加。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data

{{< paper-meta
  authors="Wongyun Yu、Honggeun Kim、Donguk Lee、Minchan Kim、Kyoung Whan Choe、Minsu Cho"
  date="Wed, 25 Nov 2026 00:46:23 UTC"
  arxiv="2611.33579"
  arxivURL="https://arxiv.org/abs/2611.33579"
  fulltext="https://arxiv.org/html/2611.33579"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="灵巧操作与数据"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、数据实验及局限节。"
>}}

**一句话总结：** 先满足机器人手臂可达性，再用物理校正把人类示范变成机器人数据。

**研究问题：** 只重定向手指会产生手臂不可达、穿透或接触失效的轨迹。

**核心方法：** DexEngine 从人类手—物序列出发，先求可行放置与手臂逆运动学，再用闭环残差强化学习修正接触。

**技术亮点：** 按运动学可行性到物理可行性的顺序处理，避免先修好手再发现手臂无法跟随。

**实验结果：** 论文汇集九个数据集及四类手，生成约6.5万条、116小时轨迹；增强后的32.5万条对应578小时，不能当作独立采集示范。

**应用场景/方向联系：** 适合人类数据到机器人数据转换、双手学习和训练集构建。

**研究价值与局限：** 闭环物理修正仍昂贵，约三分之一输入片段能转成可用数据；固定躯干与基座限制了可迁移示范范围。

### WorldBridge: Bridging Scattered Views for Coherent 3D World Generation

{{< paper-meta
  authors="Weilong Yan、Jingyu Hu、Hongli Xu、Yifan Zhan、Beibei Lin、Anbang Wang、Qinqian Lei、Jingwei Huang、Robby T. Tan"
  date="Wed, 25 Nov 2026 09:48:50 UTC"
  arxiv="2611.34079"
  arxivURL="https://arxiv.org/abs/2611.34079"
  fulltext="https://arxiv.org/html/2611.34079"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="世界模型与3D生成"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 把分散的空间参考与连续时间历史共同用于场景生成。

**研究问题：** 自由探索时，相关参考图不一定在时间上相邻；仅依靠最近帧会遗忘已见场景。

**核心方法：** WorldBridge 在联合外观—几何潜空间中融合全局场景上下文，将空间参考与时间参考分开处理，并用重投影一致性约束潜变量。

**技术亮点：** 不给空间参考强加虚构的时间位置，使非连续观察也能指导目标视角。

**实验结果：** RealEstate10K双视图输入下，表1的PSNR为20.88、SSIM为0.756、LPIPS为0.219；同表报告单视图及DL3DV-10K结果。

**应用场景/方向联系：** 适合可探索3D世界、多视图生成与长期几何一致性。

**研究价值与局限：** 参考与目标重叠小时约束变弱，细节与结构几何仍可能出错；合理补全的不可见区域不等于真实重建。

### LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE

{{< paper-meta
  authors="Jiachen An、Sijie Zhao、Le Li、Hongyu Liu、Zhiyuan Li、Tianyu Yang、Xiaoyu Kong、Xunliang Cai、Yong Zhang、Chi-Man Pun、Xiaoming Wei、Xiaodong Cun"
  date="Wed, 25 Nov 2026 18:57:14 UTC"
  arxiv="2611.34912"
  arxivURL="https://arxiv.org/abs/2611.34912"
  fulltext="https://arxiv.org/html/2611.34912"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视频生成系统"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1。"
>}}

**一句话总结：** 把现有视频 VAE 蒸馏成有界缓存的流式编码器和解码器。

**研究问题：** 视频生成主干加速后，VAE仍可能成为高分辨率流式推理的瓶颈。

**核心方法：** LiveVAE 用因果窗口注意力限制历史依赖，分阶段蒸馏，并保持与原有扩散潜空间兼容。

**技术亮点：** 编码和解码两端都支持流式处理，将架构收益与底层推理优化分开报告。

**实验结果：** MiniMax相关设置中报告编码约5.2—6.2倍、解码约3.0—3.3倍加速；更高的优化结果还包含专用推理基础设施，不能混作纯网络收益。

**应用场景/方向联系：** 适合实时视频、长序列生成与压缩模型部署。

**研究价值与局限：** 局部窗口可能损失长程信息，重建质量与速度需同时看；高分辨率优化使用的精度和硬件条件也影响可复现性。

### Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents

{{< paper-meta
  authors="Haowen Hou、Gen Li、Ruilin Li、Yicheng Liu、Zhen Huang、Shuai Dong、Congcong Wang、Kaiwen Tuo、Hongrui Wu、Zelin Peng、Kanghui Tian、Ji Zhao、Dianyi Wang、Jiaqi Wang"
  date="Wed, 25 Nov 2026 17:27:31 UTC"
  arxiv="2611.34756"
  arxivURL="https://arxiv.org/abs/2611.34756"
  fulltext="https://arxiv.org/html/2611.34756"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent蒸馏"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 用可靠性控制和事后回放分配，减少长程 Agent 蒸馏的交互成本。

**研究问题：** 完整在线轨迹蒸馏代价高，固定前缀回放又无法覆盖学生真实会遇到的历史。

**核心方法：** CARE-OPD 让初始学生产生历史、教师续写，以置信度过滤并对更有价值的回合分配回放预算。

**技术亮点：** 分别处理历史覆盖和训练信号分配，避免每一轮交互都重新执行完整环境。

**实验结果：** 作者报告 SWE-bench Verified 达到59.5%，并相对所比较在线蒸馏方案降低训练及动作开销；表1还比较不同模型族与 BrowseComp-Plus。

**应用场景/方向联系：** 适合编码 Agent、搜索 Agent 和低成本后训练。

**研究价值与局限：** 教师置信度不是正确性；回放响应并未实际执行，环境后果未知，且冻结学生收集的历史会随训练逐渐过时。

### Real2SimLab: A Unified Platform for Real-to-Simulation Transfer

{{< paper-meta
  authors="Yongchang Zhang、Jie Huang、Yunhe Ni、Ningyu Zhou、Guangyu Zhao、Ruixun Liu、Rui Huang、Yidi Wu、TianZe Zhang、Zixiang Jiang、Xiang Li、Kevin Shen、Yiwu Zhong"
  date="Wed, 25 Nov 2026 18:23:41 UTC"
  arxiv="2611.34849"
  arxivURL="https://arxiv.org/abs/2611.34849"
  fulltext="https://arxiv.org/html/2611.34849"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent与物理评测"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节及跨方法评估。"
>}}

**一句话总结：** 用统一任务接口评价从真实观察生成可运行模拟程序的能力。

**研究问题：** real-to-sim 方法的输入、输出和评分方式不同，使系统间结果难比较。

**核心方法：** Real2SimLab 将观察材料与隐藏评分材料分离，让方法提交模拟程序，再调用各任务原有评分器评估。

**技术亮点：** 隐藏数据不挂载到方法沙箱，并保留基准原评分语义，减少通过接口差异获得不公平优势。

**实验结果：** 平台比较47个编码 Agent 配置及五类非 Agent 方法，覆盖六组基准，展示统一接口下跨方法评价的可行性。

**应用场景/方向联系：** 适合物理建模 Agent、仿真构建和可执行世界模型评测。

**研究价值与局限：** 统一接口不能修复原评分器的全部盲点；程序得分高也不意味着在未评估干预下的物理行为正确。

## 📊 今日研究趋势

可复用基础设施成为重要贡献：机器人数据流水线、兼容旧潜空间的VAE和统一模拟评测都有这一特点。

更大数据量和更少环境调用均有条件：增强样本并非独立示范，未经执行的回放也不能验证环境后果。

## 🏆 最值得关注的 3 篇

1. **[DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data](https://arxiv.org/abs/2611.33579)**：先满足机器人手臂可达性，再用物理校正把人类示范变成机器人数据。
2. **[WorldBridge: Bridging Scattered Views for Coherent 3D World Generation](https://arxiv.org/abs/2611.34079)**：把分散的空间参考与连续时间历史共同用于场景生成。
3. **[LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](https://arxiv.org/abs/2611.34912)**：把现有视频 VAE 蒸馏成有界缓存的流式编码器和解码器。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
