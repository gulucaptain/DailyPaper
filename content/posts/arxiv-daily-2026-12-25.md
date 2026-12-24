---
title: "AI每日精选 · 2026-12-25"
date: "2026-12-25T05:53:32+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频理解", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注机器人预演、跨视角规划、视频生成与视觉记忆。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-24"
arxiv_counts: {"cs.CV": 303, "cs.RO": 155, "cs.AI": 453, "cs.LG": 429, "cs.GR": 14, "cs.MM": 8}
---

本期选读八篇论文。机器人能否先在内部模型里试跑程序，少走几步弯路？同一动作换个随机种子就得到不同结局，规划器又该相信哪次预测？从触觉定位到跨视角规划，再到视频检索与多轮问答，我们重点看模型怎样获取、保留和验证下一步需要的证据。

## 📄 论文精选

### WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

{{< paper-meta
  authors="Guangyang Wu、Zhibin Qin、Wenting Luan、Xiufeng Song、Wenzhen Li、Xinchao Wang、Yongbin Zheng、Xiaohong Liu"
  date="Wed, 23 Dec 2026 04:36:09 UTC"
  arxiv="2612.38306"
  arxivURL="https://arxiv.org/abs/2612.38306"
  fulltext="https://arxiv.org/html/2612.38306"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="机器人智能体、世界模型"
  note="原文核验：方法、表2与成本分析。HF收录：2026-12-24；收录日期非首次提交日期。"
>}}

**一句话总结**：WorldRUA 先在自己维护的场景模型里试跑程序，再把通过检查的步骤交给机器人。

**研究问题**：编程助手可以跑测试、撤销修改，机器人碰倒物体后却很难恢复现场。哪些试错能提前完成？

**核心方法**：智能体只把场景建模到足以判断下一步的程度。如果关键位置仍不确定，就移动相机补充观察，并保留可复用的场景信息。

**技术亮点**：把一次程序调用拆成可预演的动作，让智能体在执行前发现部分路径和物体关系上的冲突。

**实验结果**：在 LIBERO-PRO 仿真中，使用相同 DeepSeek 模型，ORA 与 WorldRUA 每回合平均调用模型 65.7 和 54.9 次，环境步数分别为 2,533 和 1,061。环境步数下降约 58%，模型调用下降约 16%。

**应用场景/方向联系**：评估机器人助手时，可以分别给模型推理和环境交互计费，找出预演真正省下的成本。

**研究价值与局限**：预演依赖场景估计。模型遗漏障碍或误判接触时，虚拟检查通过也不能保证真机执行安全。

### TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

{{< paper-meta
  authors="Xingting Li、Yifan Han、Yue Yuan、Wei Hou、Han Liu、Congsheng Xu、Chuqiao Lyu、Shoujie Li、Wenbo Ding"
  date="Wed, 23 Dec 2026 18:05:30 UTC"
  arxiv="2612.39639"
  arxivURL="https://arxiv.org/abs/2612.39639"
  fulltext="https://arxiv.org/html/2612.39639"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="灵巧操作、视触觉融合"
  note="原文核验：方法与表 III。"
>}}

**一句话总结**：TacSpace 用手指所在的三维位置，把指尖受力和附近物体表面对应起来。

**研究问题**：抓杯子时，手会挡住相机。把所有触觉读数汇总成一个向量，又难以判断是哪根手指碰到了杯沿。

**核心方法**：利用正向运动学在手部表面采样，把这些点加入同一机器人基座坐标系下的 RGB-D 场景点云和指尖触觉点云。

**技术亮点**：以手表面的位置查询局部视触觉特征，再通过门控残差把接触信息送入流匹配动作生成器。

**实验结果**：六项真机任务中，去掉手部查询的版本平均成功率为 58.9%，保留查询的对照为 70.0%，完整模型为 77.8%。完整模型擦板成功率达 93.3%，滴水任务只有 43.3%。

**应用场景/方向联系**：适合研究接触时视线受阻的抓取、抽取和倾倒操作。

**研究价值与局限**：手部几何能补充遮挡区域的信息，但滴水任务仍有过半试验失败。不同手型和触觉传感器还需重新验证对齐效果。

### DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

{{< paper-meta
  authors="Haobo Li、Yanhong Zeng、Zeyu Lou、ZePeng Lin、Haoran Qian、Qin Zhao、Zhihao Xie、Zhipeng Zhang"
  date="Wed, 23 Dec 2026 14:17:24 UTC"
  arxiv="2612.39173"
  arxivURL="https://arxiv.org/abs/2612.39173"
  fulltext="https://arxiv.org/html/2612.39173"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="动作条件世界模型、强化学习"
  note="原文核验：去噪分支实验与表1。"
>}}

**一句话总结**：DreamTamer 关注同一动作反复生成时，最差的一次预测会偏离多少。

**研究问题**：给定相同的观测和动作，换个随机种子就可能改变交互结果。只看一段成功视频，很难判断模型能否用于规划。

**核心方法**：作者从不同去噪阶段分支采样，发现交互结果主要在早期分化，于是把强化学习更新集中到早期步骤。

**技术亮点**：只奖励画面相似度时，模型可能让机械臂少动来规避误差。训练加入运动奖励，并对低质量样本施加额外惩罚。

**实验结果**：在 Genie Envisioner 的 750 个长时条件下，每个条件采样四次。按四次中最差表现统计，主视角 PSNR 从 21.94 升到 23.64，LPIPS 从 0.117 降到 0.095。

**应用场景/方向联系**：比较世界模型时，可以固定动作重采样，同时报告平均表现和较差样本的误差。

**研究价值与局限**：四次采样只能覆盖有限的随机变化，图像指标改善也不能直接证明下游机器人成功率提高。

### MV-JEPA: A World Model for Planning across Observation Conditions

{{< paper-meta
  authors="Kaibo Xiang、Qingfeng Liu"
  date="Wed, 23 Dec 2026 14:52:27 UTC"
  arxiv="2612.39254"
  arxivURL="https://arxiv.org/abs/2612.39254"
  fulltext="https://arxiv.org/html/2612.39254"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="潜在世界模型、跨视角规划"
  note="原文核验：损失分解、表1与表3。"
>}}

**一句话总结**：MV-JEPA 让模型从一个视角预测下一时刻多个视角都能识别的状态。

**研究问题**：当目标照片和当前画面来自不同相机时，规划器容易把视角差异当成物体还没有到位。

**核心方法**：训练时使用同步拍摄的轨迹。每个视角根据动作预测一次，再与下一时刻所有视角的潜在表示比较。

**技术亮点**：作者把预测损失分解成对共同目标的预测误差和视角间的对齐项。规划时只需当前单视图和目标图像。

**实验结果**：在三个模拟环境的 18 组配置中，观测条件不匹配时，相比用双视图各自预测的 Aug，MV-JEPA 平均多成功 28.00 个百分点，18 组均有提升。相比显式对齐的 Align，平均提高 7.44 个百分点，14 组胜出。

**应用场景/方向联系**：适合从不同机位拍摄的示范图指定目标状态。

**研究价值与局限**：主实验每种环境和容量组合只用三个训练种子。同步多视图数据的采集成本也需要计入训练预算。

### Active Spatial Reasoning Beyond Local Perception

{{< paper-meta
  authors="Zihang Lin、Aditi Tiwari、Zhenhailong Wang、Heng Ji"
  date="Wed, 23 Dec 2026 10:07:53 UTC"
  arxiv="2612.38762"
  arxivURL="https://arxiv.org/abs/2612.38762"
  fulltext="https://arxiv.org/html/2612.38762"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="主动感知、空间推理"
  note="原文核验：BeyondSight 任务设计与表3。"
>}}

**一句话总结**：BeyondSight 把没有找到证据和找到证据仍然答错分开统计。

**研究问题**：比较两个房间里物体的距离时，单张图可能根本拍不到所有条件。智能体需要主动移动，再把分散的观察拼起来。

**核心方法**：研究者在 763 个 ProcTHOR 模拟住宅中设计 2,000 个回合，区分局部与全局问题，以及当前状态和变化后的状态。

**技术亮点**：按最早出现的结果给每回合分类，依次检查能否行动、是否到达证据位置，以及到达后答对还是答错。

**实验结果**：InternVL3.5-14B 在局部题中有 34.7% 的回合到达证据位置却答错。全局题中有 84.5% 的回合没到达所需位置，只有 0.6% 既到达又答对。

**应用场景/方向联系**：排查具身问答系统时，可以先查探索轨迹是否覆盖必要视角，再决定是否优化几何推理。

**研究价值与局限**：这些比例以全部对应回合为分母。模拟住宅中的导航障碍与真实建筑仍有差异。

### PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation

{{< paper-meta
  authors="Tianyi Li (1), Zhengyu Fang (1), Xiaoge Zhang (1), Kaiyu Tang (1), Huiyuan Chen (1), Yuzhong Chen (2), Zhimeng Jiang (3), Yuanxi Li (1), Jing Li (1) ((1) Department of Computer and Data Sciences, Case Western Reserve University, (2) Independent Researcher, (3) Department of Computer Science and Engineering, Texas A&M University)"
  date="Wed, 23 Dec 2026 08:03:59 UTC"
  arxiv="2612.38532"
  arxivURL="https://arxiv.org/abs/2612.38532"
  fulltext="https://arxiv.org/html/2612.38532"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="物理视频生成、检索增强"
  note="原文核验：记忆接口、表2与参考视频消融。"
>}}

**一句话总结**：PhyMem 从真实视频检索运动线索，帮助冻结的视频生成器表现物理过程。

**研究问题**：提示词可以说明物体是什么，却很难完整描述碰撞或形变发生时每一帧应该怎样变化。

**核心方法**：先按文字匹配参考视频的描述，再用冻结的 V-JEPA2 提取特征。小型接口把每段参考片压成记忆标记。

**技术亮点**：不同片段分别处理，随后把记忆作为额外的键和值供生成器自注意力读取。打乱参考片的对照用来检验检索内容是否真的有用。

**实验结果**：在相同推理设置下，Wan2.1 加入 PhyMem 后，PhyGenBench 综合分从 0.483 升至 0.546。在 VideoPhy2 的 120 条提示子集上，物理常识通过率从 51.7% 升至 61.7%，语义通过率保持 24.2%。

**应用场景/方向联系**：适合有真实动作素材库、希望复用现有视频骨干的生成任务。

**研究价值与局限**：文字相近的参考视频仍可能有不同的运动方式。物理评分改善并没有同时解决语义对齐问题。

### BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models

{{< paper-meta
  authors="Xiyao Wang、Peijiang Yuan、Haoran Wang、Feng Su"
  date="Wed, 23 Dec 2026 16:23:43 UTC"
  arxiv="2612.39449"
  arxivURL="https://arxiv.org/abs/2612.39449"
  fulltext="https://arxiv.org/html/2612.39449"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多模态推理、KV 缓存"
  note="原文核验：离线分组方法与表1。"
>}}

**一句话总结**：BatonKV 在部分注意力组里保留整个画面，给尚未提出的追问留下视觉细节。

**研究问题**：第一轮问图表标题，第二轮可能问角落的数字。如果按第一问删除视觉位置，后面很难找回这些信息。

**核心方法**：作者使用界面和文档样例离线选择键值缓存组。入选组保留全部视觉位置，其余组保留四个均匀分布的空间锚点，文本缓存全部保留。

**技术亮点**：部署时复用固定选择结果，避免每次提问重新评估哪些图像位置重要。锚点也占空间，因此保留组比例与实际视觉缓存比例不同。

**实验结果**：在 Qwen3-VL-32B-Instruct 的四项追问综合评测中，单轮选择版本保留 128/512 个全视野组，实际视觉缓存约为原来的 25.5%，综合分 83.75，完整缓存为 83.78。

**应用场景/方向联系**：适合反复查看同一份文档或界面的视觉助手。

**研究价值与局限**：综合分是四项任务的等权平均。节省的比例针对视觉缓存，不能直接当成整机显存降幅。

### GRACE: Generalizable Camera-Agnostic Ray Encoding for 3D Reconstruction

{{< paper-meta
  authors="Jaehun Kim、Jungwoon Kang、Jongyoo Kim"
  date="Wed, 23 Dec 2026 03:24:02 UTC"
  arxiv="2612.38240"
  arxivURL="https://arxiv.org/abs/2612.38240"
  fulltext="https://arxiv.org/html/2612.38240"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="三维重建、相机几何"
  note="原文核验：射线适配器与表4。"
>}}

**一句话总结**：GRACE 从图像预测每个位置对应的观察方向，让重建模型适应不同镜头。

**研究问题**：鱼眼和全景图里的像素位置与普通透视图含义不同，手头又不一定有相机内参。

**核心方法**：从每张 RGB 图像预测相机局部坐标系下的射线场，在跨视图注意力中用并行适配器同时编码射线和像素位置。

**技术亮点**：对应点匹配可以同时利用画面坐标和估计的空间方向。作者还单列普通针孔相机实验，检查适配后是否损害常见输入的表现。

**实验结果**：在 ScanNet++ 仅含针孔相机的子集上，GRACE 的重建准确度误差为 0.066 米，π3 为 0.114 米。法向一致性分别为 0.834 和 0.795。

**应用场景/方向联系**：适合研究缺少相机元数据时的多视图重建。

**研究价值与局限**：这里的数字只对应针孔子集。判断鱼眼或全景输入的收益时，需要分别查看相应投影协议下的结果。

## 📊 今日研究趋势

**预演是否省事，取决于预测是否稳定。** WorldRUA 分别统计模型调用和环境步数，DreamTamer 则比较相同动作的多次采样结果。把两种评估放在一起，可以检查节省的交互是否以更大的预测波动为代价。

**先确认信息够不够。** BeyondSight 显示有些问题在到达观察位置前就已失败。TacSpace 用手部几何补充遮挡，MV-JEPA 用同步视角训练共同表示。三种方法分别对应主动寻找、利用已知结构和跨视角学习。

**有些细节要提前保留，有些可以临时检索。** BatonKV 面对尚未提出的追问，保留分布在整幅图上的信息。PhyMem 已经知道要生成什么，因而可以按提示挑选参考片段。两种设计的分界在于何时能确定任务需要的细节。

## 🏆 最值得关注的 3 篇

1. **WorldRUA** 对环境步数和推理调用分别计量，便于估算预演的实际价值。
2. **DreamTamer** 展示了只奖励画面相似度为何会让机械臂少动。
3. **BatonKV** 给出了多轮追问场景里保留全图信息的一种低成本方法。

---

来源为 arXiv 原文与 Hugging Face Daily Papers。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-25T06:03:32+08:00（Asia/Singapore）。
