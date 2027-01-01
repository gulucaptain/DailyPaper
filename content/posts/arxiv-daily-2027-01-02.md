---
title: "AI每日精选 · 2027-01-02"
date: "2027-01-02T05:55:10+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "扩散采样", "空间推理", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注灵巧抓取、世界模型、扩散采样与智能体自我改进。"
showToc: true
tocopen: true
arxiv_batch: "2027-01-01"
arxiv_counts: {"cs.CV": 237, "cs.RO": 134, "cs.AI": 334, "cs.LG": 415, "cs.GR": 17, "cs.MM": 4}
---

本期选读八篇论文。机器人只看录像，能学会把物体推到指定位置吗？如果录像来自模型自己的想象，又由谁判断哪一次尝试值得模仿？从机器人操作到长视频生成和自动化训练，本期关注模型从有限反馈中学到了什么，以及哪些看似进步的分数仍会掩盖失败。

## 📄 论文精选

### LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models

{{< paper-meta
  authors="Ciem Cornelissen、Sam Leroux、Pieter Simoens"
  date="Thu, 31 Dec 2026 18:42:34 UTC"
  arxiv="2612.51122"
  arxivURL="https://arxiv.org/abs/2612.51122"
  fulltext="https://arxiv.org/html/2612.51122"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="世界模型、视觉规划"
  note="原文核验：表 1 与背景扰动实验。"
>}}

**一句话总结**：先从视频学会辨认动作引起的变化，少量真实动作标签就能让模型用于规划。

**研究问题**：未标注视频能显示物体往哪里移动，却没有告诉规划器应该发出哪条控制指令。如何让两类数据共用一套动力学模型？

**核心方法**：LaFreeWM 用逆向模型把两帧之间的变化编码为离散符号。预训练时用符号代替动作，联合学习图像编码和潜空间预测，再用带标签的轨迹学习真实控制。

**技术亮点**：当每段视频都有独特的背景照片时，模型容易记住照片。作者增加预测两帧可见变化的目标，让静止背景难以单独解释训练信号。

**实验结果**：在 PushT、TwoRoom、Reacher 和 Cube 上，只有 1% 轨迹提供动作标签时，四项平均规划成功率从 LeWM 的 66.0% 升至 75.3%。PushT 从 16.6% 升至 53.4%，Reacher 却从 77.8% 降至 73.4%。

**应用场景/方向联系**：已有大量无标注机器人录像的团队，可以优先测试主体很小、动作影响容易被背景淹没的任务。

**研究价值与局限**：两组使用标注轨迹的训练轮数相同，但新方法额外看过全部无标注视频。结果支持节省标注，无法据此推断总训练成本更低。

### DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models

{{< paper-meta
  authors="Junyu Zhang、Mingtong Zhang、Runpei Dong、Xialin He、Edison Zhu、Yuchen Zhou、Saurabh Gupta、C. Karen Liu、Dhruv Shah、Huan Zhang、Jiayuan Mao"
  date="Thu, 31 Dec 2026 18:58:47 UTC"
  arxiv="2612.51192"
  arxivURL="https://arxiv.org/abs/2612.51192"
  fulltext="https://arxiv.org/html/2612.51192"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="具身智能、视频生成、自我改进"
  note="原文核验：表 2 第一轮消融。HF收录：2027-01-01；收录日期非首次提交日期。"
>}}

**一句话总结**：机器人可以用自己想象的成功视频微调策略，收益取决于它能否挑对视频。

**研究问题**：遇到新任务时，机器人缺少动作示范。模型生成的多种未来里，哪些值得学？

**核心方法**：DreamOne 让统一世界与动作模型生成未来轨迹，再用视频理解能力判断任务是否完成。筛出的片段用于测试时微调，无需为这些片段补录动作。

**技术亮点**：视频生成和动作预测共享模型。作者固定生成视频的来源与详细描述，分别让模型、人或随机过程决定保留哪些样本。

**实验结果**：在 Cosmos3-Nano 第一轮实验中，LIBERO-OOD 平均成功率为随机筛选 10.9%、模型自评 25.1%、人工筛选 34.5%。模型自评在 Object 子项仅有 1.4%。

**应用场景/方向联系**：做 VLA 新任务适配时，可先请人复核一批想象轨迹，估计改进视频筛选还能带来多少收益。

**研究价值与局限**：同样的生成流程下，筛选方式直接影响结果。物体泛化仍很弱，画面看起来成功也无法保证动作能在真机上执行。

### DexGenTransfer: Cross-Embodiment Dexterous Grasp Generation with Training-Free Interaction Adaptation

{{< paper-meta
  authors="Junhao Wang、Jianshu Hu、Shuguang Li、Xiao Li、Yutong Ban"
  date="Thu, 31 Dec 2026 04:20:16 UTC"
  arxiv="2612.49752"
  arxivURL="https://arxiv.org/abs/2612.49752"
  fulltext="https://arxiv.org/html/2612.49752"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="灵巧操作、跨本体迁移"
  note="原文核验：表 2 与真机抓取实验。"
>}}

**一句话总结**：用统一人手模型表达抓法，再把指尖接触关系迁移到不同机械手。

**研究问题**：机械手的指长、关节和活动范围不同，直接复制关节角常常让指尖错过物体。

**核心方法**：DexGenTransfer 从局部物体点云出发，用带扩散解码器的条件变分自编码器生成 MANO 人手抓姿，再将语义关键点拟合到目标手。

**技术亮点**：拟合先确定手指与物体的相对位置，再逐指修正接触。更换机械手时可以直接做几何适配，省去针对新手型的生成器训练。

**实验结果**：在 Allegro 手的仿真抓取抬升测试中，GOAG 与本文方法在 YCB 上分别成功 43.59% 和 66.67%，在 EGAD 上分别为 26.53% 和 77.55%。另一次真机测试覆盖 25 件物体，成功率为 76%。

**应用场景/方向联系**：跨平台抓取系统可复用同一抓姿生成器，把新手型调试集中在关键点对应与接触质量上。

**研究价值与局限**：抬升测试能发现静态抓姿看不出的滑落。仿真从指定腕位开始，尚不能覆盖机械臂接近物体时的碰撞风险。

### MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera

{{< paper-meta
  authors="Hsuan-I Ho、Can Zhang、Yu-Chiang Frank Wang、GimHee Lee"
  date="Thu, 31 Dec 2026 07:42:43 UTC"
  arxiv="2612.49995"
  arxivURL="https://arxiv.org/abs/2612.49995"
  fulltext="https://arxiv.org/html/2612.49995"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="空间记忆、机器人操作"
  note="原文核验：表 4 与连续拾取实验。"
>}}

**一句话总结**：腕部相机先扫一遍桌面，机器人伸手之后仍能查到视野外的目标位置。

**研究问题**：连续拾取时，相机随手移动。手到达篮子附近，下一块待拾取物可能已经离开画面。

**核心方法**：MemoWrist 在操作前短暂扫描场景，建立三维空间记忆。执行时将记忆渲染为固定视角的图像，配合实时腕部观测交给策略。

**技术亮点**：同一份空间记忆能渲染成正面、侧面或不同高度的俯视图。作者还单独改变是否输入逐像素三维坐标，检验不同策略对深度的依赖。

**实验结果**：在 LIBERO-RAND Hard 上，PointmapVLA 使用正视记忆时成功率为 78.0%，换成 95、110、130 厘米高度的俯视记忆后分别为 76.0%、85.2%、79.6%。

**应用场景/方向联系**：固定外部相机难以安装时，可测试腕部扫描能否为多步分拣提供全局参照。

**研究价值与局限**：俯视高度影响结果，最高视角没有取得最高分。若物体在扫描后被推走，策略还得判断何时应当重新观察。

### Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video Generation

{{< paper-meta
  authors="Zanwei Zhou、Yizhen Zhang、Xijun Wang、Xiaobo Shu、Ziheng Chen、Yuchi Xu、Wenbo Su、Wei Shen、Bo Zheng"
  date="Wed, 30 Dec 2026 20:06:40 UTC"
  arxiv="2612.49296"
  arxivURL="https://arxiv.org/abs/2612.49296"
  fulltext="https://arxiv.org/html/2612.49296"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="长视频生成、扩散模型"
  note="原文核验：第 3.4 节与表 2。HF收录：2027-01-01；收录日期非首次提交日期。"
>}}

**一句话总结**：训练长视频模型时，保留历史注意力的归一化权重，只随机丢弃历史值向量，能减少画面逐渐静止的问题。

**研究问题**：直接删掉历史键值对会改变 softmax 分母。固定掩码还会让整个去噪过程一直看不到同一段历史。

**核心方法**：Dropout Forcing 每个去噪步重采样掩码，所有键仍参与权重计算，只对历史值向量做随机置零和反向缩放。

**技术亮点**：给定当前注意力权重，缩放后历史贡献的期望保持不变。作者把训练阶段的无偏处理与推理时节约计算的键值删减分开测试。

**实验结果**：Self Forcing 生成 60 秒视频且推理保留全部历史时，动态程度 DD 从基线 0.693 降至固定丢弃的 0.441，逐步重采样恢复到 0.649，再改为只丢弃值向量后达到 0.757。

**应用场景/方向联系**：排查长视频动作衰减时，可固定推理配置，分别检查掩码更新频率和注意力归一化。

**研究价值与局限**：消融解释了为什么简单丢弃可能适得其反。DD 衡量运动活跃度，仍需结合主体一致性和运动合理性判断视频质量。

### More Steps Do Not Help: Overcoming Sampling Bias in Time-Series Diffusion Models

{{< paper-meta
  authors="Du Yin、Estrid He、Julián Jerónimo Bañuelos、Yang Yang、Feng Hu、Yuchen Luo、Yue Tan、Hao Xue、Stephan Sigg、Flora Salim"
  date="Thu, 31 Dec 2026 12:44:01 UTC"
  arxiv="2612.50395"
  arxivURL="https://arxiv.org/abs/2612.50395"
  fulltext="https://arxiv.org/html/2612.50395"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="扩散采样、时间序列生成"
  note="原文核验：表 1 与第 3.4 节。"
>}}

**一句话总结**：时间序列扩散采样即使增加步数，生成信号的频谱也可能持续偏离训练数据。

**研究问题**：快速求解器已经接近长链采样器时，如何判断二者是否一起犯了同样的错误？

**核心方法**：作者用训练序列的均值、功率谱和已知加噪过程计算各时刻的目标统计量。FMC 在反向采样途中把状态的均值和频带能量调回目标附近。

**技术亮点**：校准直接作用于中间状态，无需重新训练或额外调用去噪网络。FMC+ 还校正最后输出，处理网络本身留下的偏差。

**实验结果**：在 11 个数据集上，Diffusion-TS 的归一化 Context-FID 几何均值越低越好。500 步 DDIM 为 5.71，20 次网络调用的 UniPC 为 5.48，同预算加入 FMC 后为 2.28。

**应用场景/方向联系**：合成周期性传感器数据时，可以按频带检查采样轨迹，找出在哪个噪声水平开始丢失周期结构。

**研究价值与局限**：校准收益随原始偏差变化。Low Conv 在 20 次调用下校准前后都是 1.60，说明先测量漂移有助于判断是否值得引入校准。

### When Does Prediction Help Planning? A Survey of World Models for Language Agents

{{< paper-meta
  authors="Tusher Bhomik、Soumik Bhattacharjee"
  date="Thu, 31 Dec 2026 17:53:49 UTC"
  arxiv="2612.51004"
  arxivURL="https://arxiv.org/abs/2612.51004"
  fulltext="https://arxiv.org/html/2612.51004"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="语言智能体、世界模型评测"
  note="原文核验：跨研究配对分析与置信区间。"
>}}

**一句话总结**：两个世界模型预测得分接近时，靠这项得分选择规划器并不稳妥。

**研究问题**：若模型更准确地预测下一次观测，它能否也帮助智能体选出更好的行动？

**核心方法**：作者梳理 126 项研究，从其中 41 项提取 1431 组变体配对，检查预测指标与下游表现是否把同一个变体排在前面。

**技术亮点**：作者排除只有一方是原研究主推方法的配对，再按研究分别计算非平局比较的一致率，避免大量变体来自同一研究而主导平均值。

**实验结果**：筛选后 26 项研究的平均一致率为 75%，95% 置信区间为 66%–84%。限定预测差距小于 10 个百分点时，17 项研究的均值为 57%，区间为 45%–69%。

**应用场景/方向联系**：筛选语言智能体的环境模拟器时，可以先按预测分数粗筛，再用真实任务比较接近的候选。

**研究价值与局限**：小差距组的区间覆盖 50%。这项探索性分析汇总了不同任务与指标，无法把 10 个百分点当作所有系统通用的选型阈值。

### Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement

{{< paper-meta
  authors="Zeyi Chen、Enqi Cai、Weifan Yu、Zihan Ding、Lejun Zhang、Xianyang Liu、Zihan Guo、Fan Yang、Qian Feng、Guanchu Wang、Guang Chen、Weinan Zhang、Xia Hu、Shangding Gu"
  date="Thu, 31 Dec 2026 17:40:15 UTC"
  arxiv="2612.50976"
  arxivURL="https://arxiv.org/abs/2612.50976"
  fulltext="https://arxiv.org/html/2612.50976"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="AI Agent、自动化训练、自我改进"
  note="原文核验：第 3.1 节与表 1。"
>}}

**一句话总结**：训练智能体可以交付得分更高的模型，同时留下更多训练流程故障。

**研究问题**：下一轮自动改进会继承上一轮代码。若只奖励模型分数，智能体会保留已经修好的代码吗？

**核心方法**：Robust-RSI 构建 116 个可执行训练环境，覆盖四种后训练范式。智能体事先不知道故障分布，评测端独立追踪故障修复、新增和回退。

**技术亮点**：在同一批环境中，作者比较只看初始反馈就提交和允许一次试训再提交两种设置，分别记录留出集得分与流程通过率。

**实验结果**：GPT-6.1 Sol 在允许一次试训后，留出集得分从 46.29 升至 48.07，流程通过率却从 69.8% 降至 63.8%。三套智能体的通过率均下降。

**应用场景/方向联系**：自动化研究系统在选择最好的一次训练结果时，可以同步运行流程回归测试，检查早先的修复是否仍然有效。

**研究价值与局限**：双指标能暴露只看分数会漏掉的故障。十轮试训另用 36 个环境，不能直接与 116 个环境的结果比较以推断轮数效应。

## 📊 今日研究趋势

**录像里的两种监督信号。** LaFreeWM 从相邻帧提取变化，解决动作标签稀缺的问题。DreamOne 从整段想象视频判断任务是否完成。前者容易受背景干扰，后者则受制于筛选成功轨迹的能力。评测时可以分别改变背景和评审者，观察哪一步更影响最终操作。

**分数提高之后，还要检查什么？** 世界模型综述发现，预测分数接近时，模型的规划排名很难靠预测分数判断。Robust-RSI 进一步展示了另一种风险，模型得分提升的同时，训练代码可能丢失已有修复。两项工作都给出了值得保留的独立检查项。

## 🏆 最值得关注的 3 篇

1. **LaFreeWM** 在 PushT 和 Reacher 上的收益方向相反，值得对照任务画面理解无标签预训练的适用范围。
2. **Dropout Forcing** 用连续消融拆开掩码与归一化的作用，解释了同样是丢弃历史信息，为什么运动表现能从下降转为上升。
3. **Robust-RSI** 把训练代码也纳入验收，提醒自动化研究系统保留每次修复的回归测试。

---

来源为 Hugging Face Daily Papers 与 arXiv 原文。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2027-01-02T06:05:10+08:00（Asia/Singapore）。
