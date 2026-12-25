---
title: "AI每日精选 · 2026-12-26"
date: "2026-12-26T05:50:37+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "Flow Matching", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注双手操作、视频编辑、流匹配采样与多模态智能体。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-25"
arxiv_counts: {"cs.CV": 301, "cs.RO": 134, "cs.AI": 401, "cs.LG": 365, "cs.GR": 17, "cs.MM": 11}
---

本期选读八篇论文。机械手把一件事做成一次，换个起始位置还能再做成吗？视频编辑器先改衣服再换背景，调换顺序后还能得到相同结果吗？今天从这两个问题出发，看研究者怎样用重复试验、成对指令和可检查的中间读数，辨认平均分掩盖的失败。

## 📄 论文精选

### WAM Beats VLA on Most Tasks in a Controlled Comparison

{{< paper-meta
  authors="Ying Wu、Boxuan Dong、Heshuai Li、Xuanchen Liu、Yuanhao Guo、Junyi Hu、Weijia Wu、Zhenxiong Tan、Weihao Yu"
  date="Thu, 24 Dec 2026 18:59:52 UTC"
  arxiv="2612.41454"
  arxivURL="https://arxiv.org/abs/2612.41454"
  fulltext="https://arxiv.org/html/2612.41454"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="具身智能、世界动作模型"
  note="原文核验：表 1 与训练设置。HF收录：2026-12-25；收录日期非首次提交日期。"
>}}

**一句话总结**：在相同的动作头设计和演示数据下，视频骨干在 114 项任务中赢了 62 项。

**研究问题**：视频预训练能否改善动作选择？如果两套策略的动作头和训练预算也不同，很难判断收益来自哪里。

**核心方法**：作者分别为 Qwen3-VL 和 Wan 视频骨干配备独立训练的 638M 参数 Flow Matching 动作专家，保持演示数据和训练日程一致。

**技术亮点**：W-WAM 只在训练时预测未来帧。测试时两者都从当前观测直接输出动作，排除了在线生成未来视频带来的额外计算。

**实验结果**：LIBERO 每项任务测试 50 个初始状态。W-WAM 与 Q-VLA 的平均成功率分别为 97.30% 和 96.25%。长程任务差距扩大到 95.80% 对 91.20%，目标类任务则为 96.60% 对 97.20%。

**应用场景/方向联系**：选机器人策略时，可按任务时长和目标类型拆开比较，再决定是否值得引入未来帧监督。

**研究价值与局限**：对照缩小了训练流程差异，但骨干规模、预训练数据和文本编码器仍有区别，无法把全部差距归因于视频监督。

### WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?

{{< paper-meta
  authors="WorldEngine AI Inc. : Boqian Li、Changhao Song、Jieyu Zhao、Haonan Chang、Jiawei Yang、Di Huang、Yue Wang"
  date="Thu, 24 Dec 2026 07:56:50 UTC"
  arxiv="2612.40532"
  arxivURL="https://arxiv.org/abs/2612.40532"
  fulltext="https://arxiv.org/html/2612.40532"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="双臂灵巧操作、工具调用"
  note="原文核验：第 3 节与表 2。HF收录：2026-12-25；收录日期非首次提交日期。"
>}}

**一句话总结**：最好的模型在 33 项真机任务中有 22 项至少成功一次，只有 5 项十次全成。

**研究问题**：一次成功的双手操作演示，能在多大程度上代表模型再次执行同一指令的能力？

**核心方法**：WEDex 给模型三路相机图像和文字状态，允许它调用工具定位目标、移动双臂并调整两只五指手的姿势。

**技术亮点**：人工评审按操作步骤逐项打分。即使整项失败，也能区分模型从未完成第一步和临近结束才失误。

**实验结果**：完整工具配置下，GPT-6.3 Astra 在 330 次尝试中成功 149 次，成功率 45.2%，自助法估计的 95% 置信区间为 31.5% 至 58.5%。

**应用场景/方向联系**：双手操作评测可以同时报告至少一次成功、连续十次成功和失败所处步骤。

**研究价值与局限**：这套评测揭示了反复执行时的波动。分数同时受相机视角和控制工具影响，难以单独衡量模型的运动控制能力。

### VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their Instructions?

{{< paper-meta
  authors="Tafheem Ul Islam Malik (1), Iram Naseer (1), Tajamul Ashraf (1 and 2), Janibul Bashir (1) ((1) Gaash Research Lab, National Institute of Technology Srinagar, India, (2) Johns Hopkins University, USA)"
  date="Thu, 24 Dec 2026 18:50:09 UTC"
  arxiv="2612.41416"
  arxivURL="https://arxiv.org/abs/2612.41416"
  fulltext="https://arxiv.org/html/2612.41416"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视频生成、可控编辑"
  note="原文核验：六类指令关系与表 3。"
>}}

**一句话总结**：把两次独立编辑的顺序对调，可以检验模型是否保留了先前的修改。

**研究问题**：单段视频看起来符合指令，为什么重复编辑或撤销时仍会破坏场景？

**核心方法**：VideoGEAR 把恒等、幂等、逆操作、可交换、不可交换和最后写入生效六种关系，均匀分配到六类任务，共 1080 个样本。

**技术亮点**：评审模型先分别回答每段视频里的中性问题，程序再检查答案是否满足指定关系。360 个样本专门比较只改变操作顺序的两次调用。

**实验结果**：人工复核中，自动评分与人工评分的 Spearman 相关系数在文生视频的 48 个评测单元上为 0.761，在 RVE 的 36 个单元上为 0.451。

**应用场景/方向联系**：适合为多轮视频编辑器设计回归测试，例如检查更换背景后人物衣服的颜色是否仍正确。

**研究价值与局限**：关系测试能发现单次评分遗漏的错误。不同任务上的人机一致性相差较大，较低相关性的子项仍需人工复查。

### Correcting Stochastic Sampling in Coupled Flow Matching

{{< paper-meta
  authors="Yingzhen Zhang"
  date="Thu, 24 Dec 2026 13:46:36 UTC"
  arxiv="2612.40989"
  arxivURL="https://arxiv.org/abs/2612.40989"
  fulltext="https://arxiv.org/html/2612.40989"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="Flow Matching、随机采样"
  note="原文核验：第 3 至 4 节及表 3。"
>}}

**一句话总结**：把噪声和数据配得更近能拉直生成路径，也可能让常用的随机采样公式失效。

**研究问题**：从速度场反推分数函数时，如果噪声和数据已有关联，采样过程还能保持训练时的边缘分布吗？

**核心方法**：作者分析高斯噪声与数据之间的线性插值，证明相较独立配对，严格降低均方配对成本就会违反标准转换的适用条件。

**技术亮点**：PAIRADD 从流在不同尺度上的矩估计漂移修正项，冻结已有模型，每个样本只多计算一次速度。

**实验结果**：在六种采样器均有可见输出的 4329 个 COCO 样本上，标准 SDE 的 FID 为 54.86，PAIRADD 为 26.49，分别评估速度场 256 和 257 次。中点 ODE 用 256 次得到更低的 21.84。

**应用场景/方向联系**：为已有 reflow 文生图模型更换采样器时，可先检查训练配对方式，再比较随机与确定性基线。

**研究价值与局限**：修正显著缩小了该实验中的差距。原计划三组共有可见率仅 92.68%，低于预设的 95%，子集结果不宜外推到全部请求。

### DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy

{{< paper-meta
  authors="Yuxiao Cheng、Xinxin Song、Zhao Yang、Kaidi Yang、Shiyu Zhang、Jingduo Pan、Yinan Shi、Yawei Jueluo"
  date="Thu, 24 Dec 2026 12:08:19 UTC"
  arxiv="2612.40869"
  arxivURL="https://arxiv.org/abs/2612.40869"
  fulltext="https://arxiv.org/html/2612.40869"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多模态 Agent、全双工语音"
  note="原文核验：训练流程与表 4。"
>}}

**一句话总结**：DuplexOne 将用户语音、屏幕变化和工具调用放到一条时间线上，让用户能在操作中途纠正指令。

**研究问题**：用户在操作完成前改变主意时，语音助手如何同时跟踪新指令和当前界面？

**核心方法**：一个 9.5B 参数模型统一处理语音、屏幕、工具与界面动作。训练从带推理的操作示范开始，再学习全双工轮次切换和打断，最后进行闭环强化学习。

**技术亮点**：这套设计允许在同一策略上分别考察调用工具、填写参数和口头回应，观察这些能力是否同步改善。

**实验结果**：在 FDB v3 的 100 个回放会话中，监督微调版与强化学习版的 Reply 得分为 74.2 和 75.8，整段会话 Pass@1 则为 56% 和 55%。

**应用场景/方向联系**：语音桌面助手可分别记录口头确认和实际执行结果，尤其要检查中途改口后的最终状态。

**研究价值与局限**：回复分数上升没有带来更高的整段通过率。模拟接口和回放无法覆盖真实网络延迟，单个会话的差距也不足以判断优劣。

### PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction

{{< paper-meta
  authors="Jing Ou、Zidong Cao、Liaoyuan Fan、Shuai Zhang、Mengrui Yin、Dongli Wu、Zhuoxiao Li、Tongyan Hua、Haoang Li、Wufan Zhao"
  date="Thu, 24 Dec 2026 09:18:34 UTC"
  arxiv="2612.40650"
  arxivURL="https://arxiv.org/abs/2612.40650"
  fulltext="https://arxiv.org/html/2612.40650"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="空间智能、全景三维重建"
  note="原文核验：表 4、表 5 与图 5。"
>}}

**一句话总结**：PanoDPG 用较低分辨率估计相机位姿，把高分辨率计算留给几何细节。

**研究问题**：全景图像分辨率提高后，点云能获得更多细节，相机定位是否也需要同样多的像素？

**核心方法**：双分支架构在低分辨率经纬展开图上进行全局相机推理，在高分辨率分支重建稠密几何。

**技术亮点**：位姿分支可以跨帧整合整体布局，无需让全部高分辨率像素都参与同等规模的全局交互。

**实验结果**：单张 80 GB A800 上进行 2K 训练时，PanoDPG 最多输入 10 帧，PanoVGGT 为 4 帧。另在 200 帧推理测试中，前者耗时减少 33.3%，峰值显存却更高。

**应用场景/方向联系**：室内全景建图可分别调节轨迹估计与表面重建的分辨率，为更长序列保留训练空间。

**研究价值与局限**：训练时能容纳更多帧，并不能保证长序列推理也省显存。部署前还需按目标序列长度实测峰值。

### Measure, Then Decide: Small Vision-Language Models for Reading Charts

{{< paper-meta
  authors="Rishabh Upadhyay"
  date="Thu, 24 Dec 2026 07:34:32 UTC"
  arxiv="2612.40490"
  arxivURL="https://arxiv.org/abs/2612.40490"
  fulltext="https://arxiv.org/html/2612.40490"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视觉语言模型、图表推理"
  note="原文核验：表 5 与表 6。"
>}}

**一句话总结**：让小型视觉语言模型读出图中的相对位置，再用程序执行规则，比直接预测标签更准确。

**研究问题**：图表分类出错时，如何分清模型读错了位置，还是没有正确应用判定规则？

**核心方法**：每个样本展示同一时段的三种时间尺度，隐藏代码和价格标签。模型读出 16 个价位相对当前价格的距离，固定程序据此计算任务标签。

**技术亮点**：多个读图器可以先对每个距离取中位数，再应用同一规则。这样还能逐项检查是哪条线读偏了。

**实验结果**：在 2018 至 2019 年数据上微调并用 2020 年选取检查点后，Qwen3.5-9B 在 2021 年测试集上的形态分类宏平均 F1 从直接预测的 0.576 提高到分步方案的 0.784。

**应用场景/方向联系**：同样的分工可用于仪表盘读数与阈值检查，前提是判定规则可以明确写出。

**研究价值与局限**：中间读数便于定位错误。评测衡量的是复现既定标签的能力，没有检验未来走势或投资收益。

### World2Code: Rethinking the Role of Video Diffusion in Code World Models

{{< paper-meta
  authors="Xuechen Wang、Yangguang Zhang、Yanming Yang、Bingshan Hu、Wenguan Wang、Weiwei Xu、Chi Zhang"
  date="Thu, 24 Dec 2026 14:54:24 UTC"
  arxiv="2612.41084"
  arxivURL="https://arxiv.org/abs/2612.41084"
  fulltext="https://arxiv.org/html/2612.41084"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界模型、视频扩散"
  note="原文核验：第 4.2 节与图 4。HF收录：2026-12-25；收录日期非首次提交日期。"
>}}

**一句话总结**：World2Code 用可执行代码记录物体状态，让视频生成模型补足一次交互中的动作细节。

**研究问题**：视频中的冰箱门打开后，如何让下一次交互知道门已经打开，同时保留自然的伸手动作？

**核心方法**：系统从单目视频恢复可交互的三维场景，为物体编写交互机制。代码维护持续状态，视频模型按事件生成局部动作。

**技术亮点**：不同粒度的代理表示指定关键物体运动和人物粗略轨迹，给身体姿态和动作细节留下生成空间。

**实验结果**：图 4 在五个室内外场景中展示该分工。公园案例由代理约束自行车运动，生成模型补出踩踏动作。厨房案例展示开门时手臂的运动。

**应用场景/方向联系**：在交互式场景原型中，开发者可以分别修改物体行为规则和画面表现。

**研究价值与局限**：这些案例说明了状态与外观如何分工。论文以定性展示为主，尚不能据此估计多轮交互后的状态错误率。

## 📊 今日研究趋势

**把一次成功拆成两个问题。** WAM 与 VLA 的比较回答了哪种策略在更多任务上胜出。WEDex 则追问同一项任务能否反复做成。挑选真机策略时，可以先按任务挑选骨干，再对常用动作做重复测试。

**把可判断的关系交给程序。** VideoGEAR 先让模型观察每段视频，再由程序判断操作顺序是否影响结果。图表研究先读取距离，再执行分类规则。两者都保留了可以单独核对的观测结果。

**计算预算要分环节看。** PanoDPG 的训练帧数优势没有延伸到长序列推理的峰值显存。PAIRADD 只增加一次速度计算就改善了随机采样，但同预算下仍值得保留确定性基线。

## 🏆 最值得关注的 3 篇

1. **WEDex** 展示了如何用十次重复试验区分偶尔成功和稳定操作。
2. **VideoGEAR** 提供了可以直接改写成编辑器测试用例的六种指令关系。
3. **Correcting Stochastic Sampling in Coupled Flow Matching** 解释了训练时的噪声配对为何会影响推理时的采样公式。

---

来源为 arXiv 原文与 Hugging Face Daily Papers。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-26T06:00:37+08:00（Asia/Singapore）。
