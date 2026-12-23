---
title: "AI每日精选 · 2026-12-24"
date: "2026-12-24T05:56:50+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频理解", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注机器人力控、智能体迁移、视频生成与三维重建。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-23"
arxiv_counts: {"cs.CV": 347, "cs.RO": 161, "cs.AI": 492, "cs.LG": 455, "cs.GR": 13, "cs.MM": 12}
---

本期选读八篇论文。装配齿轮时，机器人该马上调整接触力，还是停下来重新规划？助手学会选对技能，为什么任务仍会失败？视频生成也遇到类似的评估难题：单独测试表现更好的渲染器，接入上游模型后未必占优。今天重点看这些差异是怎样被实验发现的。

## 📄 论文精选

### ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning

{{< paper-meta
  authors="Yuxuan Xiao、Changtong Chen、Yao Li、Shuai Shao、Weikai Shi、Zhimeng Zhao、Meng Wang、Ruoyu Pang、Jianmin Ji、Yanyong Zhang"
  date="Tue, 22 Dec 2026 13:53:08 UTC"
  arxiv="2612.37085"
  arxivURL="https://arxiv.org/abs/2612.37085"
  fulltext="https://arxiv.org/html/2612.37085"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="机器人装配、力控"
  note="原文核验：方法与表 I。"
>}}

**一句话总结**：ForceSteer 让接触力既影响机器人下一段动作的生成，也参与执行中的即时修正。

**研究问题**：齿轮卡住时，等视觉动作模型重新规划可能已经太迟。只凭当前图像也难以看出接触力正在怎样变化。

**核心方法**：策略把近期力和力矩记录与视觉、本体感知一起用于初始化动作噪声。执行时，高频力反馈调节机器人遇到阻力时的顺应程度。

**技术亮点**：将整段动作的高维噪声拆成连续的低维块，依次生成，减少一次探索必须同时决定的变量。

**实验结果**：真机 Install Gear 任务中，相比 ForceVLA，成功率从 80% 提高到 100%，各次试验峰值力的均值从 18.0 N 降到 7.2 N。插入 USB 时，成功率从 40% 提高到 100%，平均峰值力却从 18.6 N 升至 20.1 N。

**应用场景/方向联系**：装配评估需要区分意外碰撞和完成插入所必需的持续施力。

**研究价值与局限**：两类任务使用不同基线，后者为 TA-VLA。单凭峰值力下降无法判断所有接触任务是否改善。

### PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models

{{< paper-meta
  authors="Aleksandar Krnjaic、Guodong Long、Dinh Dang Khoa Le、Dikai Liu"
  date="Tue, 22 Dec 2026 03:29:47 UTC"
  arxiv="2612.36206"
  arxivURL="https://arxiv.org/abs/2612.36206"
  fulltext="https://arxiv.org/html/2612.36206"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="VLA、动作规划"
  note="原文核验：半马尔可夫决策模型与表 II。"
>}}

**一句话总结**：PlanSpan 学习每次执行多少个动作后再向视觉语言动作模型请求新计划。

**研究问题**：动作执行得太短，模型需要频繁推理。执行得太长，物体一旦偏移，机器人就会沿着过时的计划继续走。

**核心方法**：冻结 VLA，用轻量策略读取候选动作序列、视觉特征和机器人自身状态，从序列开头选出一段执行。

**技术亮点**：每次决定占用的时间不同。作者用半马尔可夫决策过程表示这一点，让策略通过实际执行回报学习何时重看环境。

**实验结果**：MetaWorld 仿真覆盖 50 项任务，每项共用 200 个起点。以 π0.5 为骨干，固定执行 5 步的成功率为 67.64%，平均每回合调用 30.12 次。PlanSpan 达到 73.11%，调用 7.71 次。

**应用场景/方向联系**：可以把推理预算留给容易偏离的阶段，并在平稳运动时减少重复规划。

**研究价值与局限**：实验只覆盖一个仿真基准和两个骨干，每项任务仍需在线采样。调用次数也不能直接换算成真机用时。

### RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

{{< paper-meta
  authors="Xingwu Zhang、Jingyi Zhang、Yuxi Wei、Fan Feng、Duanyang Du、Changxu Wei、Zhiyu Zheng、Dongzhou Cheng、Xiaojuan Qi、Jiangning Zhang、Jiaxing Huang"
  date="Tue, 22 Dec 2026 17:18:34 UTC"
  arxiv="2612.37516"
  arxivURL="https://arxiv.org/abs/2612.37516"
  fulltext="https://arxiv.org/html/2612.37516"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="具身智能体、自我改进"
  note="原文核验：练习与迁移协议、表2。HF收录：2026-12-23；收录日期非首次提交日期。"
>}}

**一句话总结**：RUA-Arena 要求机器人智能体先结束练习，再把学到的方法带到陌生场景。

**研究问题**：在同一个房间反复试到成功，究竟学会了可复用的做法，还是记住了物品位置？

**核心方法**：作者让七套智能体系统在三个基础模型上运行。练习后冻结系统，分别改变场景、物品、规则、指令和机器人本体，另设组合变化。

**技术亮点**：每种模型与系统组合都在 180 个留出回合上评估迁移，同时记录限时表现，能观察多试几次的时间成本。

**实验结果**：以 Gemini 4 Neon 为基础模型，零样本系统的分布外宏平均成功率为 24.4%，ENPIRE 为 48.3%，ASPIRE 为 18.3%。同一模型上的两种改进方案给出了相反方向的变化。

**应用场景/方向联系**：评估自动积累技能的机器人时，应把练习成绩与冻结后的迁移成绩分开报告。

**研究价值与局限**：结果取决于基础模型和运行时间预算，表中的单组排名不能推广到所有机器人。

### Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve

{{< paper-meta
  authors="Wenhao Dong、Huashuo Lei、Yudi Zhang、Xiao-Ping Zhang"
  date="Tue, 22 Dec 2026 15:39:06 UTC"
  arxiv="2612.37318"
  arxivURL="https://arxiv.org/abs/2612.37318"
  fulltext="https://arxiv.org/html/2612.37318"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="智能体技能、失败恢复"
  note="原文核验：方法、表3与恢复实验。"
>}}

**一句话总结**：SPIRE 先判断助手是选错了技能，还是选对技能却执行失败，再修改对应的知识。

**研究问题**：工具调用失败后，把整段轨迹存起来可能留下错误步骤，也没有告诉下次检索该怎样选。

**核心方法**：系统从恢复过程提取可复用案例。选择出错时改写技能描述，执行出错时修订操作说明。

**技术亮点**：训练时借助技能标签与验证器反馈，分别评价选择、反思和各次尝试。冻结案例库后还可单独测试其他模型能否受益。

**实验结果**：不继续训练 Qwen2.5-1.5B-Instruct，仅加入冻结的案例和技能库，技能命中率从 22.26% 升至 61.48%，任务成功率从 10.95% 升至 17.31%。

**应用场景/方向联系**：排查工具助手时，可以先看检索是否正确，再查调用参数和步骤。

**研究价值与局限**：技能命中提高了 39.22 个百分点，任务成功只增加 6.36 个百分点。检索改善仍留下大量执行问题。

### States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

{{< paper-meta
  authors="Tianxing Wu、Yuanzheng Ci、Kaixin Ding、Xin Tao、Pengfei Wan、Ziwei Liu"
  date="Mon, 21 Dec 2026 18:59:51 UTC"
  arxiv="2612.35523"
  arxivURL="https://arxiv.org/abs/2612.35523"
  fulltext="https://arxiv.org/html/2612.35523"
  fulltextLabel="论文全文"
  source="hf"
  directions="视频生成、Flow Matching"
  note="原文核验：两阶段生成方法与表4。HF收录：2026-12-23；收录日期非首次提交日期。"
>}}

**一句话总结**：WorldFlow 先生成场景和运动的高层表示，再把它们渲染成视频。

**研究问题**：从真实视频提取的特征很干净，但推理时渲染器收到的是上游模型预测的特征。训练时怎样让它适应这种差异？

**核心方法**：第一阶段用文本条件流模型直接生成 V-JEPA 表征，第二阶段在 VAE 潜空间中恢复外观和纹理。

**技术亮点**：作者分别给渲染器输入真实视频编码与模型生成的状态，检查训练时向状态加噪是否有助于应对上游误差。

**实验结果**：表4中，使用生成状态时，噪声增强使 FVD 从 85.36 降到 83.57。换成真实视频编码，FVD 从 14.59 升到 15.12。该指标越低越好。

**应用场景/方向联系**：比较分阶段视频系统时，既要测渲染器的独立性能，也要测完整生成链路。

**研究价值与局限**：两种输入下增强效果方向相反。这里的 FVD 也不能单独验证生成场景是否符合物理规律。

### Make Room for the Text: Self-Evolving Agentic Text-Scene Co-Design for Informative Video Generation

{{< paper-meta
  authors="Zhenbang Du、Yang Jiao、Manan Biyani、Wenke Lee、Yan Gao"
  date="Tue, 22 Dec 2026 07:15:58 UTC"
  arxiv="2612.36434"
  arxivURL="https://arxiv.org/abs/2612.36434"
  fulltext="https://arxiv.org/html/2612.36434"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="可控视频生成、文字排版"
  note="原文核验：ACT 方法与表3。"
>}}

**一句话总结**：ACT 在生成场景前先为文字留出空间，让画面主体和字幕少打架。

**研究问题**：直接让视频模型画字容易拼错，后期叠字又可能挡住主体。怎样让两者从构图阶段就相互配合？

**核心方法**：先制定文字位置和主体布局的共同约束，再生成场景。系统根据实际画面微调文字位置，单独渲染指定字符串。

**技术亮点**：验证器定位错误后再做局部修正。把预留空间和后续修正拆开，可以检验布局规划是否独立有效。

**实验结果**：固定 200 条 IVBench 样本，在两组均关闭修复时，保留布局约束的文字与主体分离得分为 0.766，移除约束后为 0.588。完整基础版 ACT 为 0.813。

**应用场景/方向联系**：适合教学短片、带标题的产品演示等必须准确展示文字的视频。

**研究价值与局限**：分离得分只反映文字和主体的空间关系，字形、出现时间和可读性还需分别检查。

### EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

{{< paper-meta
  authors="Kyungwon Cho、Byungjun Kim、Shengze Wang、Taeksoo Kim、Hyunsoo Cha、Alex Trevithick、Shalini De Mello、Hanbyul Joo"
  date="Tue, 22 Dec 2026 18:59:59 UTC"
  arxiv="2612.37754"
  arxivURL="https://arxiv.org/abs/2612.37754"
  fulltext="https://arxiv.org/html/2612.37754"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="第一视角世界模型、人体运动"
  note="原文核验：身体表示、表2及局限讨论。HF收录：2026-12-23；收录日期非首次提交日期。"
>}}

**一句话总结**：EgoUniVerse 把相机和身体姿态编码成类似视频的二维图，让模型同时推断看到了什么、身体怎样移动。

**研究问题**：头戴相机拍不到大部分身体。只看画面变化，很难区分转头、身体平移和手臂运动。

**核心方法**：统一身体图记录视野内外的身体部位，专门的网络分支处理姿态图，并与预训练视频 Transformer 交换信息。

**技术亮点**：在相机和人体姿态所在的流形上进行流匹配，使同一系统既能由视频恢复动作，也能由指定动作生成画面。

**实验结果**：NymeriaPlus 模拟生成实验中，EgoUniVerse 的 PSNR 为 16.38 dB，重训的 EgoControl 为 14.70 dB。但越低越好的 FVD 分别为 79 和 74。

**应用场景/方向联系**：适合研究第一视角画面与身体动作之间的对应关系。

**研究价值与局限**：模型每次生成 53 帧，手指姿势固定。精细抓握和长时间交互仍超出这组实验的验证范围。

### VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction

{{< paper-meta
  authors="Heyue Qian、Jinhao You、Zhenze Wang、Zhuohang Lyu、Junwei Li"
  date="Tue, 22 Dec 2026 12:43:43 UTC"
  arxiv="2612.36944"
  arxivURL="https://arxiv.org/abs/2612.36944"
  fulltext="https://arxiv.org/html/2612.36944"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="长序列三维重建、稀疏注意力"
  note="原文核验：跨窗口通信方法、表3与局限讨论。"
>}}

**一句话总结**：VGGT-Confluence 利用少数被频繁关注的参考标记，把分段重建的场景连接起来。

**研究问题**：长视频分窗口处理可以节省显存，但相邻窗口对相机轨迹和物体尺度的估计容易逐渐偏离。

**核心方法**：作者发现参考帧的相机标记和寄存器标记聚集了大量跨帧注意力。方法为各窗口选择互补的参考窗口，按注意力头调节远程信息访问。

**技术亮点**：再用稀疏抽帧建立多层参考重建，逐步约束更长时间跨度内的相对尺度，整个过程无需重新训练。

**实验结果**：ScanNet-50 的 1,000 帧设置下，W48 配置的绝对轨迹误差为 0.131 米，VGGT-Long 为 0.185 米。缩短到 100 帧时，两者的 Chamfer 距离分别为 0.361 米和 0.359 米。

**应用场景/方向联系**：适合长距离室内扫描，尤其是分段重建后需要统一相机轨迹的场景。

**研究价值与局限**：短序列上的点云距离没有同步改善，参考帧本身的几何误差也会影响跨窗口对齐。

## 📊 今日研究趋势

**机器人需要不同速度的反馈。** ForceSteer 在一次动作执行中持续读力，PlanSpan 决定何时重新调用大模型。评估两种设计时，可以同时记录接触峰值、模型调用次数和整体耗时，避免漏掉控制延迟。

**把经验带到新环境再测。** SPIRE 把技能库换给其他模型，RUA-Arena 让冻结后的系统面对新房间和新规则。一个检验知识能否被读取，另一个检验读到的知识能否支持任务完成。

**使用真实的上游输出来评估下游。** WorldFlow 在两种状态输入下得到相反的增强结果。ACT 则根据实际生成的画面调整排版。两项工作都说明，设计中间表示时还需要观察它在推理阶段会出现什么偏差。

## 🏆 最值得关注的 3 篇

1. **ForceSteer** 的齿轮和 USB 实验说明，任务目标决定了怎样解读接触力。
2. **RUA-Arena** 将练习和迁移分开，适合检查智能体的改进能否带到新任务。
3. **WorldFlow** 的表4用两种输入明确展示了为什么要把渲染器放回完整系统中测试。

---

来源为 arXiv 原文与 Hugging Face Daily Papers。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-24T06:06:50+08:00（Asia/Singapore）。
