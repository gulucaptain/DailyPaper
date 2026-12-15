---
title: "AI每日精选 · 2026-12-16"
date: "2026-12-16T05:56:48+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "灵巧操作", "三维视觉"]
categories: ["ArXiv 每日精选"]
description: "从规则组合、多轮编辑到机器人操作与智能体评测，八篇论文检验模型换条件后的表现。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-15"
arxiv_counts: {"cs.CV": 610, "cs.RO": 273, "cs.AI": 751, "cs.LG": 836, "cs.GR": 23, "cs.MM": 19}
---

本期选读八篇论文，关注模型在测试条件改变后还能做对什么。视频模型学会了两条规则，能把它们组合起来吗？机器人见过十次开工具箱，箱子换个位置还能打开吗？最后两篇把问题带到编程和工具调用中，看看程序通过测试、接口正常返回之后，还需要检查哪些结果。

## 📄 论文精选

### Can Video Generation Models Really Learn to Reason?

{{< paper-meta
  authors="Hongji Chen、Jingqi Tong、Hangcheng Li、Mingzhe Li、Yurong Mou、Yongzhuo Yang、Haowei Zhang、Zile Wang、Zhide Xie、Shenling Qiu、Ke Chen、Xiaomeng Hu、Chenglin Li、Shihan Dou、Hokin Deng、Yining Zheng、Tsung-Yi Ho、Jun Zhao、Xinchi Chen"
  date="Sat, 12 Dec 2026 14:21:14 UTC"
  arxiv="2612.19990"
  arxivURL="https://arxiv.org/abs/2612.19990"
  fulltext="https://arxiv.org/html/2612.19990"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视频生成、视觉推理"
  note="原文核验：表1、表3及附录D.4。"
>}}

**一句话总结**：视频模型能分别演示两条规则，合在一道题里却可能两条都用不好。

**研究问题**：熟悉的动画模式很容易让人高估模型的推理能力。怎样区分复现动作和按规则求解？

**核心方法**：VideoGym 将泛化测试分成七级，先单独训练规则，再把两三条规则串联或同时施加到新问题里。

**技术亮点**：验证器检查整段视频的执行过程。作者还按单项任务的最低准确率分组，排除模型连基础动作都没学会的解释。

**实验结果**：在主测试中，VideoGym-LTX-2.3 有12项组合任务的组成规则全部单测满分，但组合后只通过60题中的1题。扩大测试后，全部34项组合任务共通过9题，分母为680题。

**应用场景/方向联系**：评估视频世界模型时，可以保留相同的物体和规则，只改变规则的组合方式。

**研究价值与局限**：结果揭示了所测模型在这类组合任务上的困难。它无法回答扩大推理预训练规模后能否解决这一问题。

### MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing

{{< paper-meta
  authors="Lovart Research : Haofan Wang、Song Wu、Tianyu Lao、Yichen Gong"
  date="Sat, 12 Dec 2026 18:34:24 UTC"
  arxiv="2612.20174"
  arxivURL="https://arxiv.org/abs/2612.20174"
  fulltext="https://arxiv.org/html/2612.20174"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="多轮视频编辑、音画质量"
  note="原文核验：表3、表4及第6.4节。HF收录：2026-12-15；收录日期非首次提交日期。"
>}}

**一句话总结**：连续修改同一段视频时，最后一轮改对了，也可能已经破坏前面保留的内容。

**研究问题**：多次重新生成与转码会累积误差，单轮测评看不到画质和音轨的逐步变化。

**核心方法**：MTVEdit-Bench 同时记录每轮指令完成情况和音画质量，还反复要求模型保持原样，观察无编辑需求时的漂移。

**技术亮点**：配套方法 MTVEdit 在估计出的修改区域内做蒸馏，用分频监督保护周边内容，并加入音频损失。

**实验结果**：在主基准的8条十轮局部编辑链上，MTVEdit 和 H3–Pika 的末轮成功率同为75%，但全程每轮都成功的比例分别为37.5%和50%。两者的 VQR 质量分从首轮到末轮分别变化了+0.042和−1.003。

**应用场景/方向联系**：做交互式剪辑时，可以同时验收最终修改、历次修改和未指定区域。

**研究价值与局限**：该子集只有8条链，一条就影响12.5个百分点。画面保持较好也可能伴随编辑成功率下降。

### Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

{{< paper-meta
  authors="Jini Yang、Chenglin Cui、Seungryong Kim、Changjae Oh"
  date="Mon, 14 Dec 2026 18:58:06 UTC"
  arxiv="2612.22942"
  arxivURL="https://arxiv.org/abs/2612.22942"
  fulltext="https://arxiv.org/html/2612.22942"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="三维跟踪、机器人操作"
  note="原文核验：表1、表3及第5节。HF收录：2026-12-15；收录日期非首次提交日期。"
>}}

**一句话总结**：Track Action Model 让三维点跟踪器预测场景接下来如何运动，再从运动特征读出机器人动作。

**研究问题**：换一个工具箱位置后，模仿示范里的机械臂轨迹可能够不到把手。

**核心方法**：模型从单帧 RGB-D 和指令出发，在物体、目的地和夹爪上选取三维点，以初始位置为参照预测运动，并输出完整位姿和夹爪指令序列。

**技术亮点**：训练动作头时保留稠密点轨迹监督，使动作和场景运动共享特征。作者另外比较了仅用动作训练和分阶段训练。

**实验结果**：真机打开工具箱任务中，使用10条多样化示范，在大幅改变摆放位姿后，TAM 完整成功4次，另有1次部分成功。表1中其他方法均为5次中完整成功0次。

**应用场景/方向联系**：可以用来研究有限示范下的空间迁移，并通过预测点轨迹检查机器人瞄准的位置。

**研究价值与局限**：每种摆放条件只试5次。当前系统依赖深度输入并开环执行，遇到中途滑动还需另行验证。

### SuperDexGen: Generating Dexterous Manipulation Demonstrations from Egocentric Human Videos via Hand-Object Tracking and Contact-Guided Curriculum Learning

{{< paper-meta
  authors="Yixuan Li、Huangrui Li、Yongxin Liang、Yuhui Chen、Shengqian Chen、Ziheng Wang、Jian Su、Haoran Li、Dongbin Zhao"
  date="Mon, 14 Dec 2026 14:31:43 UTC"
  arxiv="2612.22349"
  arxivURL="https://arxiv.org/abs/2612.22349"
  fulltext="https://arxiv.org/html/2612.22349"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="灵巧操作、人手示范"
  note="原文核验：表II、图5及第IV-E节。"
>}}

**一句话总结**：SuperDexGen 将第一人称视频中的手物接触过程转成仿真示范，再用它训练真实机器人。

**研究问题**：手指接触物体时经常遮住关键区域，跟踪误差会使仿真中的手指穿过物体或错过抓取。

**核心方法**：系统结合 RGB-D 几何对齐与时序补全修正手和物体轨迹，再按接触状态分段，优化每段的仿真初始状态。

**技术亮点**：先练习靠近任务结束的片段，逐步向前延长控制区间，同时根据表现撤除辅助，让策略学会独立完成动作。

**实验结果**：在八类真机任务中，用生成示范微调的策略零样本部署成功59/160次，FlashDexRetarget 为53/160，ConTrack 为23/160。

**应用场景/方向联系**：构建灵巧手数据集时，可分开评估视觉跟踪精度、仿真可执行性和真机迁移。

**研究价值与局限**：相对较强对照多成功6次，整体成功率仍只有36.88%。上游人类示范的质量和多样性限制了可学动作。

### AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models

{{< paper-meta
  authors="ZhiYuan Feng、Zhenhua Liu、Yu Deng、Jianfeng Xiang、Sicheng Xu、Qixiu Li、Sen Ye、Chengbo Yuan、Zelong Lv、Lin Luo、Jiaolong Yang、Baining Guo"
  date="Mon, 14 Dec 2026 08:15:50 UTC"
  arxiv="2612.21728"
  arxivURL="https://arxiv.org/abs/2612.21728"
  fulltext="https://arxiv.org/html/2612.21728"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界动作模型、几何监督"
  note="原文核验：表5及图5c。HF收录：2026-12-15；收录日期非首次提交日期。"
>}}

**一句话总结**：AuxGeoWAM 让模型训练时练习恢复三维几何，部署时可以去掉这条支路。

**研究问题**：物体看似只偏了一点，夹爪就可能抓空。用估计深度训练还会混入深度模型自身的误差。

**核心方法**：仿真中从真实深度构建 XYZ 点图，单独的扩散模块读取视频特征，学习对当前和未来的点图去噪。

**技术亮点**：单向注意力允许几何模块读取视频特征，策略无法直接读取几何词元。几何损失通过梯度改变共享特征，移除支路后策略仍能运行。

**实验结果**：RoboTwin 2.0 的10任务对照固定三路 RGB 输入并训练7000步。干净与随机环境的平均成功率从 Fast-WAM 的64.75%升到单头相机几何监督的70.25%，三路几何监督达到73.20%。

**应用场景/方向联系**：适合训练阶段能获取仿真深度、部署端又要控制计算量的操作策略。

**研究价值与局限**：这组消融使用仿真真值。真实深度的空洞与标定误差会改变监督质量，不能直接套用上述增幅。

### ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling

{{< paper-meta
  authors="Dongxu Wei、Minqing Huang、Tingguang Zhou、Hangning Zhou、Feiyang Tan、Mu Yang、Peidong Liu"
  date="Mon, 14 Dec 2026 17:29:26 UTC"
  arxiv="2612.22746"
  arxivURL="https://arxiv.org/abs/2612.22746"
  fulltext="https://arxiv.org/html/2612.22746"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界动作模型、轨迹规划"
  note="原文核验：表4与世界模型交互实验。HF收录：2026-12-15；收录日期非首次提交日期。"
>}}

**一句话总结**：ReWAM 比较了两种使用未来场景的办法，训练时提供监督，或规划时也生成未来。

**研究问题**：不同论文往往同时改变场景表示、训练方式和规划器，很难判断额外生成未来画面的收益。

**核心方法**：作者在统一框架中比较九种表示，依次检查动作恢复、预测世界与动作的一致性，以及最终轨迹规划。

**技术亮点**：ETI-cache 在训练时用模型自身推出的动作给世界预测提供条件，让预测损失影响动作生成。推理时只计算动作轨迹。

**实验结果**：在 NAVSIM v1 的 navtest 上，ETI-cache 和推理时生成未来的 IWE 都得到91.6 PDMS，延迟分别为59和214毫秒。但在 navhard 上，前者 EPDMS 为37.8，后者为39.3。

**应用场景/方向联系**：部署前可以把困难场景单列，衡量缩短规划时间的代价。

**研究价值与局限**：常规集同分掩盖了困难集的差距。这些是基准测试结果，无法直接推断实际道路表现。

### Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation

{{< paper-meta
  authors="Mingzhe Du、Anh Tuan Luu、Dong Huang、See-Kiong Ng"
  date="Sun, 13 Dec 2026 18:21:00 UTC"
  arxiv="2612.21036"
  arxivURL="https://arxiv.org/abs/2612.21036"
  fulltext="https://arxiv.org/html/2612.21036"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="编程智能体、GPU 优化"
  note="原文核验：表1及局限讨论。HF收录：2026-12-15；收录日期非首次提交日期。"
>}}

**一句话总结**：Dragstrip 在程序通过正确性测试之后，继续统计有多少任务真的快了十倍。

**研究问题**：当多个助手都能写出可运行的程序时，通过率很难帮助用户选择优化工具。

**核心方法**：作者要求智能体把258个 OpenMP C++ 程序移植到 CUDA，用隐藏输入检查输出，再与直接移植的 CUDA 版本比较。

**技术亮点**：计时覆盖主机计算、数据传输和 GPU 内核。加速覆盖率的分母是全部任务，失败样本不会因筛选而消失。

**实验结果**：在 Codex 框架下，Astra 6.2 和 Astra 6 的通过率分别为96.9%和96.5%，超过十倍加速的任务占比却分别为59.3%和38.0%。

**应用场景/方向联系**：选择自动优化助手时，可先设定实际需要的加速倍数，再比较达到目标的任务比例。

**研究价值与局限**：每个配置在每个任务上只记录一个结果。模型、预算和提示等因素可能同时变化，排名适用于测试配置。

### RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?

{{< paper-meta
  authors="Xianyang Liu、Shangding Gu"
  date="Mon, 14 Dec 2026 08:45:36 UTC"
  arxiv="2612.21771"
  arxivURL="https://arxiv.org/abs/2612.21771"
  fulltext="https://arxiv.org/html/2612.21771"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="智能体自我改进、环境变化"
  note="原文核验：第5.2节、表4及局限讨论。"
>}}

**一句话总结**：RSI-Drift 检查智能体积累的经验在平台悄悄改变规则后是否仍然可靠。

**研究问题**：旧工具仍返回看似合理的结果时，助手可能继续沿用过去的操作，并把错误任务标为完成。

**核心方法**：基准包含电商、软件部署和机器学习流水线三类模拟平台，共165项多轮任务。智能体可以维护技能、笔记和自己的改进程序。

**技术亮点**：前三轮后复制同一检查点，只在一条分支中改变平台约定。两边处理相同工单，从而分离环境变化的影响。

**实验结果**：第四轮前引入静默变化后，受测闭源模型在稳定分支上达91%至100%的准确率，在变化分支降至41%至60%。DeepSeek-V4.1-Flash 从99.7%降到61.5%。

**应用场景/方向联系**：长期运行的助手可以定期复查旧技能的关键假设，尤其要检查接口成功返回后实际状态是否符合预期。

**研究价值与局限**：三个模拟平台的变化来自真实记录或文档，仍难覆盖线上服务中多项规则同时变更的情形。

## 📊 今日研究趋势

**把整段过程纳入评分。** VideoGym 检查规则在视频中如何执行，MTVEdit-Bench 则逐轮检查每一次修改。两种测试都能发现只看最后一帧或最后一轮容易遗漏的错误。

**训练时多学一个任务，部署时可以少算一步。** AuxGeoWAM 在训练中恢复三维点图，ReWAM 的 ETI-cache 借助未来场景预测来学习规划。两者都可以在推理时去掉辅助计算，ReWAM 在困难集上的分差也提示了这样做的代价。

**给成功信号再加一次检查。** Dragstrip 对通过测试的程序做端到端计时，RSI-Drift 对助手宣称完成的工单检查实际状态。前者关心加速是否达标，后者关心旧经验何时失效。

## 🏆 最值得关注的 3 篇

1. **VideoGym** 把单项规则全部答对的情况单列出来，直接检验组合能力。
2. **Track Action Model** 用不同摆放位置检验三维运动预测对少样本操作的帮助。
3. **RSI-Drift** 从同一检查点分出两条测试路径，适合评估长期运行的智能体。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-16T06:06:48+08:00（Asia/Singapore）。
