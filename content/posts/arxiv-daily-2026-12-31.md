---
title: "AI每日精选 · 2026-12-31"
date: "2026-12-31T05:56:10+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "触觉感知", "空间推理", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注触觉操作、地图导航、物理视频生成与多模态核验。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-30"
arxiv_counts: {"cs.CV": 277, "cs.RO": 125, "cs.AI": 358, "cs.LG": 386, "cs.GR": 13, "cs.MM": 7}
---

本期选读八篇论文。相机挪了位置，机械臂还能把手伸向正确的地方吗？机器人拿着简图却走不出岔路口，究竟该改进定位还是规划？从抓取、导航到视频生成与推理核验，今天重点看研究者怎样改变一个实验条件，找出系统在哪一步出错，以及修正之后能带来多大收益。

## 📄 论文精选

### MixWorld: Sim-and-Real Co-Training for Robotic World Models

{{< paper-meta
  authors="Lei Huang、Abhay Deshpande、Samuel M. Batema、Edison Zhu、Muhammad Zubair Irshad、Sergey Zakharov、Zhengbo Zou、Dhruv Shah"
  date="Tue, 29 Dec 2026 18:15:25 UTC"
  arxiv="2612.47093"
  arxivURL="https://arxiv.org/abs/2612.47093"
  fulltext="https://arxiv.org/html/2612.47093"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="机器人世界模型、仿真与真机联合训练"
  note="原文核验：图 4 真机搜索与表 2 的 WorldArena 评测。"
>}}

**一句话总结**：MixWorld 让机器人在执行前比较几条候选轨迹，训练时专门加入抓空、碰撞和视角变化等仿真经历。

**研究问题**：真实示范常常集中在成功路径上。机器人一旦偏离示范，世界模型还能预判动作后果吗？

**核心方法**：作者用真实轨迹学习场景外观和动作结果，再用仿真轨迹扩大非理想交互和相机视角的覆盖范围。论文比较了直接混合训练和参数高效适配两种方案。

**技术亮点**：测试时固定基础策略，用不同世界模型预测候选动作的后果并择优执行。这样能直接观察预测能力是否改善了真机选择。

**实验结果**：四项真机任务每项试验 30 次。基础策略成功 40/120 次，用 Ctrl-World 搜索成功 43/120 次，用 MixWorld 搜索成功 63/120 次。后两者相差 16.7 个百分点。

**应用场景/方向联系**：收集训练数据时，可以把真实机器人很少遇到、却会影响动作选择的失败情形列为仿真优先项。

**研究价值与局限**：真机结果支持候选筛选的价值，但四项任务无法覆盖全部接触类型。搜索还需要额外推理时间，且受基础策略能否提出好动作限制。

### TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation

{{< paper-meta
  authors="Shilin Zhu、Xincheng Yang、Haonan Jiang、Hang Sheng、Jingyi Wu、Boyan Li、Qingdong Xu、Chengpeng Quan、Zhengxue Cheng、Daolin Ma"
  date="Tue, 29 Dec 2026 06:45:52 UTC"
  arxiv="2612.46047"
  arxivURL="https://arxiv.org/abs/2612.46047"
  fulltext="https://arxiv.org/html/2612.46047"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="触觉感知、精细操作"
  note="原文核验：表 1 真机任务与触觉路径消融。"
>}}

**一句话总结**：TCR-ARM 把触觉分成持续保留的接触信息和用于即时修正动作的局部细节。

**研究问题**：若控制器总能依靠最后一刻的触觉修正，表征模块会不会忽略此前的接触过程？

**核心方法**：共享编码器把紧凑的触觉特征交给视觉语言模型，用于保留上下文和预测未来表征。另一条路径通过可学习的门控把稠密特征送给动作模块。

**技术亮点**：预训练时交替使用无触觉、只有上下文和完整触觉三种配置。暂时关闭局部修正通路，迫使策略学会单靠上下文利用触觉。

**实验结果**：六项真机任务取三个随机种子的平均值。完整模型平均成功率为 70.3%，去掉预训练后为 64.4%，Dream-Tac 为 54.4%。

**应用场景/方向联系**：插接、旋拧与表面擦拭可分别测试接触前后的动作变化，检查触觉到底改善了状态判断还是最后的动作修正。

**研究价值与局限**：不同任务的难度相差很大。完整模型擦盘子的成功率为 60.0%，拧灯泡为 70.0%，平均分不能代表任一具体工序的可靠性。

### DuoFrame: Steering Vision-Language-Action Models Towards Robust Spatial Grounding

{{< paper-meta
  authors="Yanyan Zhang、Xinpeng Li、Wang Yang、Chaoda Song、Shouren Wang、Mohsen Hariri、Debargha Ganguly、Kai Ye、Vipin Chaudhary、Yu Yin"
  date="Tue, 29 Dec 2026 12:49:16 UTC"
  arxiv="2612.46521"
  arxivURL="https://arxiv.org/abs/2612.46521"
  fulltext="https://arxiv.org/html/2612.46521"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视觉语言动作模型、空间定位"
  note="原文核验：表 3 的 xArm6 配对真机实验。"
>}}

**一句话总结**：DuoFrame 让机器人坐标系中的控制器决定大方向，保留原有视觉策略处理精细动作。

**研究问题**：物体没动，相机挪了位置，图像中的目标就会移动。如何让已经训练好的策略少受这种偏移干扰？

**核心方法**：引导分支从机器人坐标系中的物体状态估计末端执行器的运动方向，操作分支仍接收原来的视觉输入，生成细粒度位姿调整。

**技术亮点**：两个分支在动作层融合，原 VLA 无需重新训练。机器人坐标提供相对稳定的位置参照，视觉分支保留已有抓放技能。

**实验结果**：xArm6 的三项抓放任务各设五种布局。在相机偏移条件下，π0.5 成功 1/15 次，加入 DuoFrame 后为 12/15 次。无扰动时两者为 13/15 和 14/15。

**应用场景/方向联系**：部署前可以固定物体布局，只改变机位或遮挡，测出策略对视觉变化的敏感程度。

**研究价值与局限**：每个条件只有 15 次配对试验。引导分支还依赖物体状态估计，不能直接推断严重遮挡下仍有同等收益。

### MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps

{{< paper-meta
  authors="Muxin Zhou、Lechen Zhang、Dezhen Song"
  date="Mon, 28 Dec 2026 21:28:45 UTC"
  arxiv="2612.45578"
  arxivURL="https://arxiv.org/abs/2612.45578"
  fulltext="https://arxiv.org/html/2612.45578"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="空间推理、具身导航"
  note="原文核验：地图层级实验及表 IV 位姿对照。HF收录：2026-12-30；收录日期非首次提交日期。"
>}}

**一句话总结**：MapNavBench 发现，给机器人一张简图后，能否把眼前位置对应到图上，直接影响它能否到达终点。

**研究问题**：机器人在岔路口走错，是因为不会规划路线，还是因为根本不知道自己位于地图上的哪个路口？

**核心方法**：作者把同一环境的地图从等比例俯视图逐步简化成地标连线图，又用同一建筑不同时期的状态测试旧地图。各模型使用相同的观察和移动工具。

**技术亮点**：通过在每一步提供地图位姿，研究者把自行定位的难度从其余导航任务中分离出来。

**实验结果**：两款视觉语言模型共运行 1120 次。等比例地图 M1 的成功率为 90%，简图 M5 为 52%，无地图为 47%。每步告知位姿时，M5 达到 98%。

**应用场景/方向联系**：排查导航失败时，可以先注入准确位姿重跑，再检查路径规划是否还会出错。

**研究价值与局限**：持续提供位姿是一种理想条件。旧地图上的道路变化仍可能导致绕路，单看是否到达会漏掉这类成本。

### PixelWorld: Physically Consistent Video Generation with Pixel Programming

{{< paper-meta
  authors="Siyuan Ma、Ruotian Peng、Yuntian Wang、YuAn Wang、Yu Qi、Wenqian Zhang、Feiyang Liu、Cheng Ye、Yixuan Ye、Yatian Pang、Siyuan Wang、Zhen Liu、Yandong Wen、Weiyang Liu"
  date="Tue, 29 Dec 2026 18:44:12 UTC"
  arxiv="2612.47147"
  arxivURL="https://arxiv.org/abs/2612.47147"
  fulltext="https://arxiv.org/html/2612.47147"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="物理视频生成、代码生成"
  note="原文核验：表 1 物理视频与编辑实验。HF收录：2026-12-30；收录日期非首次提交日期。"
>}}

**一句话总结**：PixelWorld 让语言模型编写并执行程序，直接计算视频中每一帧的像素。

**研究问题**：对于运动规则清晰的画面，怎样让物体在连续帧之间遵循同一组运动约束？

**核心方法**：语言模型根据输入写出 Python 程序，用计算得到的场景状态生成画面，不依赖外部物理引擎、三维渲染器或扩散模型。

**技术亮点**：生成过程保留了可检查的程序。研究者可以追踪状态如何随时间变化，并替换语言模型，比较同一生成方式对不同骨干的依赖。

**实验结果**：在 Physics-IQ 的 Verified 指标上，PixelWorld 配合 GPT-6.3-Astra 得到 60.46，配合 Gemini Hydrogen 得到 54.93。表中 FLUX 3 Large 为 51.11。

**应用场景/方向联系**：适合把规则明确的运动案例做成生成模型的对照实验，逐帧检查预测轨迹偏离真实运动的位置。

**研究价值与局限**：该指标比较预测运动与记录到的后续画面。较高得分不能说明复杂材质、光照或开放场景中的写实程度同样领先。

### Compile, Don't Render: Direct Code-to-Video Generation Without 3D Proxy

{{< paper-meta
  authors="Yanwei Huang、Mingxuan Zhu、Minghui Guo、Xinyu Liu、Shujie Li、Shiyuan Liu、Arpit Narechania、Yuanxing Zhang"
  date="Tue, 29 Dec 2026 02:46:40 UTC"
  arxiv="2612.45812"
  arxivURL="https://arxiv.org/abs/2612.45812"
  fulltext="https://arxiv.org/html/2612.45812"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="可控视频生成、三维条件编码"
  note="原文核验：表 2 的 Blender 脚本测试。"
>}}

**一句话总结**：PROFIT 直接把三维场景脚本编码为视频模型需要的条件，省去先渲染代理视频再编码的步骤。

**研究问题**：当用户反复修改轨迹和物体位置时，能否减少每次生成前为准备条件付出的时间？

**核心方法**：系统提取逐帧几何、场景属性和三维地面网格，用三维编码器将它们映射到冻结的视频扩散 Transformer 所使用的参考潜空间。

**技术亮点**：训练时用真实视频继续调整编码器，让预测的条件适应固定主干。推理时可以跳过外部三维渲染和参考视频的 VAE 编码。

**实验结果**：在 Easy-Tier 的 Blender 脚本测试中，两种骨干的单 GPU 条件处理加速约 240 倍。按每段视频的完整生成时间计算，加速为 1.24 至 1.57 倍。

**应用场景/方向联系**：交互式镜头设计可以分别记录条件更新时间和成片时间，估算反复调整脚本时的收益。

**研究价值与局限**：条件处理只是完整流程的一部分。视频生成主干仍要执行，不能把前端加速倍数当成整段视频的加速倍数。

### RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents

{{< paper-meta
  authors="Zixing Lei、Pei Lin、Haoyang Li、Anzhe Chen、Yichen Li、Gengze Zhou、Ye Wang、Chenxi Xiao、Ziyuan Jiao、Weixin Li、Siheng Chen"
  date="Tue, 29 Dec 2026 16:38:38 UTC"
  arxiv="2612.46910"
  arxivURL="https://arxiv.org/abs/2612.46910"
  fulltext="https://arxiv.org/html/2612.46910"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="机器人智能体、强化学习"
  note="原文核验：表 3 的四模拟器系统对照。"
>}}

**一句话总结**：RoboX 把几何查询和动作反馈组织成机器人可反复调用的工具，让同一个视觉语言模型负责从观察到动作的决策。

**研究问题**：通用编程助手可以写出控制程序，但反复调试会产生很长的操作记录，增加强化学习收集和利用轨迹的难度。

**核心方法**：系统结合闭环规划、批量几何查询和带执行反馈的技能。模型根据执行结果调整下一步，工具负责几何计算。

**技术亮点**：长轨迹在任务交接的位置切分，让训练片段对应有明确上下文的操作阶段。论文也固定模型比较不同工具配置。

**实验结果**：在四个模拟器上使用 GPT-6-Astra，Codex 与 RoboX 的零样本成功率按模拟器等权平均分别为 75.8% 和 90.0%，每回合输出约 1.67 万和 1.49 万 token。

**应用场景/方向联系**：搭建操作智能体时，可先固定模型比较工具能否减少无效回合，再决定哪些技能值得继续训练。

**研究价值与局限**：这是完整系统对照，无法把提升归给某一个工具。四个模拟器的均值也不代表真机操作成功率。

### VISPO: Verification-State-Aware Policy Optimization for Reliable Multimodal Reasoning

{{< paper-meta
  authors="Yanhui Zhang、Yuchen Zhang、Yue Zhuo、Cangqi Zhou"
  date="Tue, 29 Dec 2026 08:03:58 UTC"
  arxiv="2612.46157"
  arxivURL="https://arxiv.org/abs/2612.46157"
  fulltext="https://arxiv.org/html/2612.46157"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多模态推理、工具核验"
  note="原文核验：表 1 的未再训练推理器对照。"
>}}

**一句话总结**：VISPO 学习区分证据支持、证据不足和证据矛盾，让核验模型在信息不够时继续查证。

**研究问题**：把所有未获支持的推理步骤判成错误，容易让模型在需要补看图像时反而改掉正确结论。

**核心方法**：核验器通过工具收集证据，给推理步骤分配三种状态并解释判断。训练数据由两个智能体挖掘难例、核查步骤并筛选轨迹。

**技术亮点**：策略优化时按核验状态重新分配训练信号，让获取证据和依据证据做判断的行为得到更有针对性的反馈。

**实验结果**：固定 Qwen3-VL-8B 推理器，搭配同规模 GRPO 核验器和 VISPO 核验器时，MathVista 得分分别为 77.1 和 78.5，WeMath 为 55.8 和 61.1。

**应用场景/方向联系**：图表和几何问答可以保留每次判断的配套证据，区分模型读图遗漏与推理冲突。

**研究价值与局限**：增益并不一致。相同设置下 MathVision 得分从 47.5 变为 47.0，实际使用还要衡量额外工具调用成本。

## 📊 今日研究趋势

**换个参照系，有助于定位失败原因。** DuoFrame 固定物体布局再移动相机，MapNavBench 固定简图再补充位姿。前者检验机械臂能否摆脱对机位的依赖，后者检验机器人知道自身位置后能否走到终点。两组实验都把空间定位从整体成功率里单独拿出来检查。

**代码可以处在生成流程的不同位置。** PixelWorld 用程序直接计算每一帧，适合追踪运动规则。PROFIT 则把脚本转换成视频模型的输入，让生成器完成画面合成。评估前者要看轨迹是否符合观测，后者还要分别计算准备条件和整段生成的耗时。

## 🏆 最值得关注的 3 篇

1. **MixWorld** 用同一个基础策略比较两种世界模型，让预测质量落实到真机任务的成功次数上。
2. **MapNavBench** 通过逐步提供位姿，测出了简图导航中定位环节的影响。
3. **TCR-ARM** 训练时暂时关闭即时修正，检验机器人能否真正用上之前的触觉信息。

---

来源为 Hugging Face Daily Papers 与 arXiv 原文。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-31T06:06:10+08:00（Asia/Singapore）。
