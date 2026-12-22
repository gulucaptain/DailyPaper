---
title: "AI每日精选 · 2026-12-23"
date: "2026-12-23T05:55:26+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频理解", "空间推理", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注智能体记忆、机器人纠错、视频世界模型与空间推理。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-22"
arxiv_counts: {"cs.CV": 689, "cs.RO": 286, "cs.AI": 910, "cs.LG": 950, "cs.GR": 21, "cs.MM": 8}
---

本期选读八篇论文。按钮换了位置，电脑助手为什么还会点向旧坐标？镜头离开一支燃烧的蜡烛，视频模型该保留什么，又该让什么继续变化？从屏幕操作、机器人纠错到音视频生成，我们沿着一个问题读下去：过去的记录怎样帮助模型做出眼前的决定？

## 📄 论文精选

### Clicking the Past: When Screen History Misdirects Computer-Use Agents

{{< paper-meta
  authors="Tianyu Ding、Jinxin Zhou、Luming Liang"
  date="Mon, 21 Dec 2026 03:15:08 UTC"
  arxiv="2612.33907"
  arxivURL="https://arxiv.org/abs/2612.33907"
  fulltext="https://arxiv.org/html/2612.33907"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="电脑操作智能体、视觉定位"
  note="原文核验：表1与注意力遮蔽实验。HF收录：2026-12-22；收录日期非首次提交日期。"
>}}

**一句话总结**：按钮移位后，模型可能准确说出要点什么，却仍然点击旧位置。

**研究问题**：提示消失后，助手需要回看旧画面才能知道目标是谁。怎样避免旧坐标跟着目标名称一起被记住？

**核心方法**：作者用同一个冻结模型分两次处理。先从历史截图识别目标，再开一次只含当前画面的定位请求，传入目标描述。

**技术亮点**：遮蔽注意力的实验把干扰主要定位到输入预处理阶段。模型还没生成坐标，旧图像的信息就已混入当前画面的表示。

**实验结果**：在 100 个提示消失的受控样例中，Qwen3-VL-8B 同一回复里答对全部目标名称，却只点中 2 次。另一次请求仅给名称和末帧，命中 96 次。

**应用场景/方向联系**：界面自动化可以让历史记录负责辨认对象，把点击坐标交给最新截图决定。

**研究价值与局限**：表1的名称传递对照需要目标能用文字区分。多个同名按钮或持续移动的控件仍需单独测试。

### Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents

{{< paper-meta
  authors="Munan Ning、Hao Li、Li Yuan"
  date="Sat, 19 Dec 2026 11:36:52 UTC"
  arxiv="2612.32088"
  arxivURL="https://arxiv.org/abs/2612.32088"
  fulltext="https://arxiv.org/html/2612.32088"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多模态工具调用、经验学习"
  note="原文核验：表2、表3与重复评估消融。"
>}}

**一句话总结**：把一次成功写进智能体记忆前，先验证这条经验能否重复带来收益。

**研究问题**：同一策略重复运行也会产生不同结果。只保留验证分数最高的一次，容易把运气解释成改进。

**核心方法**：EGM 从带标签的执行轨迹中定位失败原因，提出针对性修改，再复测决定是否把经验加入智能体。

**技术亮点**：作者将执行、归因、总结和筛选四步分开。取消复测后，验证分数更高，测试分数反而下降。

**实验结果**：使用 DeepSeek-V4.1-Flash 时，TIR-Bench 测试准确率从 ReAct 的 66.9% 提高到 EGM 的 76.9%，MeasureBench 从 42.8% 到 49.2%。EGM 结果取三次搜索均值。

**应用场景/方向联系**：适合维护会积累工具使用经验的助手，尤其是同一任务可以反复执行的场景。

**研究价值与局限**：复测需要额外预算，也依赖可判分的轨迹。开放式任务还要解决谁来判断经验是否有效。

### Twin-DAgger: Synergizing Digital Twins and Human Corrections for Efficient Robot Manipulation

{{< paper-meta
  authors="Jiahang Li、Zhirui Zhang、Kairan Ding、Fan Fei、Yunkai Tang、Jiaming Liu、Xiao He、Ziyu Chen、Gaohao Zhou、Jieji Ren、Yandong Guo、Shanghang Zhang、Boxin Shi"
  date="Mon, 21 Dec 2026 03:24:04 UTC"
  arxiv="2612.33920"
  arxivURL="https://arxiv.org/abs/2612.33920"
  fulltext="https://arxiv.org/html/2612.33920"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="机器人操作、模仿学习"
  note="原文核验：表1与局限讨论。"
>}}

**一句话总结**：Twin-DAgger 用人接管机器人的位置和时刻，决定在仿真里补哪些示范。

**研究问题**：人工纠正一次动作很费时间。怎样让有限的接管记录覆盖更多容易失败的情况？

**核心方法**：把真实纠正轨迹放到数字孪生环境中回放，优先在经常出错的工作区及发生偏离的时间段合成新轨迹。

**技术亮点**：固定人工纠错数量和合成轨迹数量，分别去掉空间或时间选择，检查两类信息各自的作用。

**实验结果**：用 6 条人工纠正轨迹合成 100 条训练轨迹后，π0 的任务成功率为 85.0%。去掉空间选择后为 68.3%，去掉时间选择后为 76.7%。

**应用场景/方向联系**：真机采集时可以同时保存干预位置和偏离时刻，供下一轮定向补采。

**研究价值与局限**：回放依赖可重建的物体状态。布料、绳索等形变物体很难在孪生环境中准确复现。

### Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence

{{< paper-meta
  authors="Haoxiang Ren、Yifei Sheng、Haonan Wang、Runjie Xu、Nan Tang、Botao Zhang、Junyin Ye、Xiang Yang、Suyao Shou、Ning Lv、Yirui Chen、Bowen Lu、Kaiqiang Tang、Fan-Ming Luo、Haoxin Lin、Yang Yu"
  date="Mon, 21 Dec 2026 08:12:24 UTC"
  arxiv="2612.34257"
  arxivURL="https://arxiv.org/abs/2612.34257"
  fulltext="https://arxiv.org/html/2612.34257"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="世界模型、机器人强化学习"
  note="原文核验：Saros 与 RIMPO 方法、表3和表5。"
>}}

**一句话总结**：Rehearsal 从已有机器人经历的关键决策点出发，让策略在世界模型里尝试其他动作。

**研究问题**：一段示范只记录实际做过的动作，机器人怎样知道当时换个动作是否更好？

**核心方法**：框架协调分布式轨迹生成与策略更新。动作条件世界模型 Saros 预测后续变化，RIMPO 从关键状态分支，按任务评分规则评估短轨迹。

**技术亮点**：论文分开比较更换世界模型和更换优化算法的影响，便于追查收益来自预测质量还是策略更新。

**实验结果**：在 RoboCasa 仿真中，固定 VLA-MBPO，使用 Cosmos3-Edge 和 Saros 的成功率分别为 50.72% 和 56.96%。另一组算法对照中，初始监督策略为 39.4%，RIMPO 为 59.7%。

**应用场景/方向联系**：可以在昂贵的真机测试前，先比较抓取、移动或放置时的局部动作选择。

**研究价值与局限**：分支越依赖模型预测，越需要排查评分规则会不会奖励仿真误差。这里列出的是仿真成绩。

### StateFlow: Modeling Out-of-Sight State Evolution of Video World Model

{{< paper-meta
  authors="Sihui Ji、Tianyu Wang、Shaoteng Liu、Chongjian GE、Zonglin Di、Zhe Lin、Hengshuang Zhao"
  date="Fri, 18 Dec 2026 19:21:50 UTC"
  arxiv="2612.31529"
  arxivURL="https://arxiv.org/abs/2612.31529"
  fulltext="https://arxiv.org/html/2612.31529"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="视频世界模型、时空记忆"
  note="原文核验：训练方法与表1。HF收录：2026-12-22；收录日期非首次提交日期。"
>}}

**一句话总结**：StateFlow 要让镜头转回来时，场景布局仍然一致，正在发生的事情也继续向前。

**研究问题**：例如镜头暂时离开一支燃烧的蜡烛，再转回来时，烛台应当留在原位，蜡烛却应更短。

**核心方法**：用相机位姿和时间共同索引历史帧，每次生成新片段时选择能覆盖不同位置与时刻的参考画面。

**技术亮点**：预训练时插入无关视频片段模拟视线离开，再用相机回访序列微调，迫使模型从混合历史中找到有关的变化。

**实验结果**：在 StateFlowBench 的 30 秒回访轨迹上，StateFlow 的回访状态一致性为 0.597，HY-World 1.5 为 0.389。但相机跟随得分为 0.315，低于 LiveWorld 的 0.601。

**应用场景/方向联系**：交互式视频评估可以分别检查物体位置、事件进度和相机轨迹。

**研究价值与局限**：离开画面后可能出现多种合理后续。回访得分不能证明模型恢复了唯一真实的过程。

### KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models

{{< paper-meta
  authors="Quanhui Tang、Daiguo Zhou、Peng Zhang、Fei Wang、Jian Luan、Siyu Zhu"
  date="Mon, 21 Dec 2026 06:45:27 UTC"
  arxiv="2612.34143"
  arxivURL="https://arxiv.org/abs/2612.34143"
  fulltext="https://arxiv.org/html/2612.34143"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="四维生成、部件控制"
  note="原文核验：运动部件表示与表2。"
>}}

**一句话总结**：KinePart 让用户分别指定物体各部件的运动以及相机轨迹。

**研究问题**：只指定人物整体向前移动，无法说明手臂怎样摆动。逐点指定又需要提供大量控制信号。

**核心方法**：作者按三维点轨迹之间的刚性关系做谱聚类，用带朝向的椭球表示部件，并把部件和静态背景放在统一坐标系中。

**技术亮点**：用多项式与傅里叶基共同描述连续时间下的旋转和平移，减少逐帧跟踪抖动，也能在遮挡期间插值。

**实验结果**：表2中，KinePart 的运动端点误差 EPE 为 12.03，GWTT 为 13.75。但在对齐后的 PA-EPE 上，前者为 0.016，略高于后者的 0.015。两项指标均越低越好。

**应用场景/方向联系**：适合把镜头运动和人物关节动作分开编辑。

**研究价值与局限**：分段刚性近似对肢体有用，遇到衣物褶皱等连续形变时，椭球难以描述局部细节。

### DragAV: Motion-Controllable Joint Audio-Video Generation

{{< paper-meta
  authors="Guangzhao Li、Jiaming Wang、Huayu Zheng、Qingyan Wei、Xiufeng Song、Yunan Ding、Chaoyang Zhang、Xiaohong Liu"
  date="Mon, 21 Dec 2026 05:52:06 UTC"
  arxiv="2612.34078"
  arxivURL="https://arxiv.org/abs/2612.34078"
  fulltext="https://arxiv.org/html/2612.34078"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="音视频生成、轨迹控制"
  note="原文核验：轨迹编码方法、表2及局限讨论。HF收录：2026-12-22；收录日期非首次提交日期。"
>}}

**一句话总结**：DragAV 把同一条拖动轨迹分别翻译成画面运动和发声时机。

**研究问题**：给出鼓槌下落的路线，生成器既要让它准确落到鼓面，也要在接触的瞬间发声。

**核心方法**：视频分支把轨迹压缩成少量运动标记，并用轨迹对应损失引导注意力。音频分支按音频帧率编码运动变化。

**技术亮点**：音频专用的运动标记只对声音分支可见，让两种模态共享动作来源，同时保留不同的时间分辨率。

**实验结果**：在 DragAV-Bench 上，与 AVControl 相比，视频运动端点误差从 39.70 降至 7.65 像素，声音事件时间误差从 204 降至 101 毫秒。

**应用场景/方向联系**：适合需要同步调整动作与音效的短视频编辑。

**研究价值与局限**：文中生成片段为 124 帧、约 5.2 秒。长镜头中连续多个声源的同步表现仍待检验。

### FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models

{{< paper-meta
  authors="Wahid Faisal、Azmine Toushik Wasi、Mohammed Eunus Ali、Md Rizwan Parvez"
  date="Sun, 20 Dec 2026 17:54:40 UTC"
  arxiv="2612.33522"
  arxivURL="https://arxiv.org/abs/2612.33522"
  fulltext="https://arxiv.org/html/2612.33522"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多模态评测、空间推理"
  note="原文核验：数据整理流程与表2。"
>}}

**一句话总结**：FrontierSpatial 把空间推理拆成具体技能，检查工具在哪些题上真正帮得上忙。

**研究问题**：同样是空间题，比较物体大小、判断因果关系和预测运动可能依赖不同能力。一个平均分会掩盖哪些差异？

**核心方法**：作者从 22 个数据集整理出 7,838 道题，按 7 个大类、19 个子类和 65 项细分任务组织，并统一评估开放式回答。

**技术亮点**：再从每个大类抽取 25 道难题，比较多智能体系统 SpatioXolver 与基于 Claude Code 的助手。

**实验结果**：在时间与动态推理组，SpatioXolver 答对 24%，另一系统为 4%。在数量与比较组，两者分别为 0% 和 8%。物理推理组均为 0%。

**应用场景/方向联系**：选用视觉助手时，可以根据真实任务所需的空间技能挑选测试子集。

**研究价值与局限**：每组 25 题，答对一题就相差 4 个百分点。难题子集的排序不能直接外推到完整题库。

## 📊 今日研究趋势

**先确定历史信息的用途。** 屏幕助手需要记住目标名称，却要重新寻找坐标。StateFlow 需要保留静态布局，同时推算事件进度。设计记忆模块时，可以先列出哪些信息会过期，再决定查询时要带回什么。

**从失败附近开始补数据。** Twin-DAgger 用人的接管时刻选择合成轨迹，Rehearsal 在关键决策点尝试不同动作。前者需要准确重建出错环境，后者需要判断预测轨迹是否可信。

**把控制精度拆开测。** KinePart 的两种运动误差给出不同排序，DragAV 分开测量位置和声音时机。选择生成工具前，先确认作品更怕物体跑偏、姿态失真，还是声音与动作错开。

## 🏆 最值得关注的 3 篇

1. **Clicking the Past** 把识别目标和定位目标分开测试，适合排查界面助手点错位置的原因。
2. **Twin-DAgger** 在固定数据量下移除不同增强策略，能看清一条人工纠正记录提供了哪些信息。
3. **StateFlow** 把镜头离开后的事件进展纳入评测，适合研究视频模型的长期记忆。

---

来源为 arXiv 原文与 Hugging Face Daily Papers。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-23T06:05:26+08:00（Asia/Singapore）。
