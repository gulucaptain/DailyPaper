---
title: "AI每日精选 · 2026-12-03"
date: "2026-12-03T05:51:32+08:00"
draft: false
tags: ["ArXiv", "论文精选", "世界模型", "机器人", "Agent", "Flow Matching", "3D视觉"]
categories: ["ArXiv 每日精选"]
description: "八篇精选：触觉世界动作模型、物理视频规划、空间记忆、双目几何、自主管理Agent、方向性随机探索及流式像素渲染。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-02"
arxiv_counts: {"cs.CV": 487, "cs.RO": 223, "cs.AI": 581, "cs.LG": 509, "cs.GR": 12, "cs.MM": 5}
---

本期精选八篇，围绕模型怎样保存证据、执行计划和分配计算展开：触觉补足接触信息，代码工具显式处理物理因果，空间记忆支持跨视角查询，方向性噪声改善生成搜索。另有全分辨率双目匹配、自主管理 Agent 与流式像素渲染。阅读时重点看能力提升依赖的输入、预算和评价口径，避免把局部速度或综合分误当成完整系统能力。

## 📄 论文精选

### Contact-WAM: Unifying Geometry and Touch in World Action Models

{{< paper-meta
  authors="Arman Akbari、Fan Zhang、Christopher Hazard、Haoming Li、Mahimana Bhatt、Cheng Fei、Yu Ding、Jian Zheng"
  date="Tue, 1 Dec 2026 06:30:27 UTC"
  arxiv="2612.01086"
  arxivURL="https://arxiv.org/abs/2612.01086"
  fulltext="https://arxiv.org/html/2612.01086"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="机器人、触觉、VLA"
  note="HF日榜：2026-12-02；原文核验：第3节、表1—3、附录F。"
>}}

**一句话总结：** 把视觉、几何与触觉未来一起预测，让世界动作模型处理接触密集操作。

**研究问题：** 摄像头能看到夹爪位置，却未必能判断插头是否顶住边缘、接触是否稳定。只预测未来图像的 WAM 缺少这部分约束。

**核心方法：** Contact-WAM 将 RGB、点图、语义特征、可选触觉与机器人状态作为条件，联合生成各模态未来和动作块。专门的触觉专家通过 Mixture of Transformers 接入共享骨干，让触觉既是当前观测，也是需要预测的未来。

**技术亮点：** 模型在1,354小时多形态数据上中训练，再学习接触密集任务。ODE decoder 只需一次大骨干前向，再由小网络逐控制步推进动作；“单次前向”不代表内部没有逐步动作解码。

**实验结果：** 单检查点在 UniVTAC 和 OpenViTac 的平均成功率分别为90.3%和77.1%。真机每方法每任务30次试验，USB/网线插入为90%/80%，去掉触觉降至30%/27%。但 UniVTAC 的 HDMI 插入仅46%，低于 N0-TWAM 的68%，并非逐任务全面领先。

**应用场景/方向联系：** 对触觉 VLA、动作条件世界模型和精密装配有直接参考价值，尤其值得看预测多种未来是否真正帮助接触纠错。

**研究价值与局限：** 作者指出跨多次抓取比较物体的任务仍难；10.4B可训练参数使骨干成为推理主要开销。两项真机插入结果不足以证明所有传感器、物体和接触任务上的泛化。

### DominoPlanner: Making Physical Dynamics Programmable in Video Generation

{{< paper-meta
  authors="Jinfa Huang、Yusheng Xie、Yipeng Gao、Junzhe Sun、Tianyi Xiong、Chenxi Liu、Tan Wang、Quanzeng You、Mubarak Shah、Ali Thabet、Jiebo Luo"
  date="Tue, 1 Dec 2026 18:46:16 UTC"
  arxiv="2612.02403"
  arxivURL="https://arxiv.org/abs/2612.02403"
  fulltext="https://arxiv.org/html/2612.02403"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="物理推理、可控视频、Agent"
  note="HF日榜：2026-12-02；原文核验：第3节、表1—4。"
>}}

**一句话总结：** 先用可执行代码计算物理因果链，再让冻结视频模型生成外观。

**研究问题：** 复杂碰撞、热变化或多阶段事件，不仅需要合理运动，还需要正确的先后依赖；直接用文字提示难以稳定满足这些条件。

**核心方法：** DominoPlanner 先预测生成器可能犯的错误，选择物理求解器、场景程序与关键帧工具，写出事件规范。PhyHarness 执行和检查计划，再把数值、结构及外观控制路由到视频生成器。

**技术亮点：** 用已验证工具轨迹构建 DominoPlanner-100K，先做监督学习，再结合快速求解器反馈和少量昂贵视频 rollout 的 LazyRL；把因果规划与视觉合成分开优化。

**实验结果：** LTX-2.5 上 PhyGenBench 从0.44升至0.62，VideoPhy-2联合通过率从25.76%到29.49%。消融中 LazyRL 的因果链 CCS 为0.33、每步33 GPU小时；全部渲染八个计划为0.36、112 GPU小时，展示明确的质量—成本取舍。

**应用场景/方向联系：** 适合物理可控生成、工具增强世界模型和基于执行反馈的 Agent 训练。

**研究价值与局限：** 代码通过事件检查，不保证视频严格遵守控制。结果受工具覆盖、物理参数和生成器接口限制；低频视频奖励节省成本，也会遗漏部分视觉失败，不能把可执行计划等同于正确物理视频。

### OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding

{{< paper-meta
  authors="Jaeyoon Lee、Hojoon Jung、Woohyeon Kim、Jihyong Oh、Jongwon Choi"
  date="Tue, 1 Dec 2026 09:32:56 UTC"
  arxiv="2612.01380"
  arxivURL="https://arxiv.org/abs/2612.01380"
  fulltext="https://arxiv.org/pdf/2612.01380"
  fulltextLabel="论文PDF"
  source="arXiv / Hugging Face Daily Papers"
  directions="空间智能、3DGS、Agent记忆"
  note="HF日榜：2026-12-02；原文核验：PDF第3—5节、表1—2。"
>}}

**一句话总结：** 长期保存几何与外观，查询到来时再临时构建语义图。

**研究问题：** 预先给所有3D区域维护详细语义，既耗存储，也可能与未来问题需要的物体粒度和关系不匹配。

**核心方法：** OnQue 的持久空间记忆保存增量 Gaussian 地图及关键帧姿态、内参与图像级 CLIP 特征，不保留原始 RGB。查询时渲染相关视角，Node Agent 对齐物体/部件与 Gaussian 区域，Edge Agent 判断空间关系，Review Agent 检查并定向修正。

**技术亮点：** Q-Release 在回答后释放查询专属语义图，避免语义结构随问题数量累积。持久证据与临时推理结构承担不同职责。

**实验结果：** 在共享同一 Gaussian 地图的 ScanRefer 比较中，3D mIoU为29.41、Acc@10为62.17；移除关系和复核模块的 Node-only 为27.12、56.89。表1的持久附加存储为3.84MB，明确不包含所有方法共用的地图。

**应用场景/方向联系：** 适合具身空间问答、开放词汇3D定位与长期视觉记忆，提供了按需生成语义而非永久存储全部语义的路线。

**研究价值与局限：** 主评测在完整观察序列处理完后发问，不能据此宣称已充分验证边移动边回答。地图与渲染误差会影响后续推理；增加复核次数也不必然提高精度，论文消融中一次纠正已优于更多尝试。

### Stereo Geometry Transformer

{{< paper-meta
  authors="Junpeng Jing、Yihan Wang、Zhelun Shen、Rolandos Alexandros Potamias、Stefanos Zafeiriou、Jiankang Deng"
  date="Tue, 1 Dec 2026 10:40:23 UTC"
  arxiv="2612.01501"
  arxivURL="https://arxiv.org/abs/2612.01501"
  fulltext="https://arxiv.org/html/2612.01501"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视觉几何、双目匹配"
  note="HF日榜：2026-12-02；原文核验：第3节、表1—3及结论。"
>}}

**一句话总结：** 在全分辨率上用 Transformer 反复细化视差，并用更稳定的损失支持模型扩展。

**研究问题：** 双目模型增加容量后，不一定稳定变好：低分辨率细化会损伤边界，不确定性预测还可能使优化失稳。

**核心方法：** Stereo Geometry Transformer 用共享编码器提取左右图特征，先分类估计视差，再利用右图特征的几何扭曲进行四轮共享参数的 Transformer 更新；特征、递归状态与视差均保持全分辨率。

**技术亮点：** 分析将细化模块定位为扩展瓶颈，并引入简化的 mixture-of-Laplace 损失，改善不确定性分支的优化条件，而非只增加参数。

**实验结果：** 表1固定权重的零样本测试中，ETH3D Bad-1为0.48%，WAFT-Stereo为0.52%；Middlebury半分辨率 Bad-2为1.84%，FoundationStereo为2.48%。但 KITTI 2015 D1为2.93%，并不优于 FoundationStereo 的2.83%。这些与另列的在线测试榜数字属于不同评测。

**应用场景/方向联系：** 适合机器人双目感知、精细深度与几何基础模型，值得关注分辨率和训练稳定性怎样共同决定扩展收益。

**研究价值与局限：** 需要校正后的双目输入；高分辨率和透明物体数据仍不足。作者主要研究准确率与模型扩展，推理效率尚需改善，不能直接按实时感知系统理解。

### Freehand: The Bitter Lesson Comes to Agent Harnesses

{{< paper-meta
  authors="Zezi Zeng、Yuke Zhao、Muzhao Tian、Yifan Yang、Qi Dai、Bei Liu、Kai Qiu、Bohan Zhuang、Jihua Zhu、Chong Luo"
  date="Tue, 1 Dec 2026 18:59:11 UTC"
  arxiv="2612.02442"
  arxivURL="https://arxiv.org/abs/2612.02442"
  fulltext="https://arxiv.org/html/2612.02442"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent、工具调用、上下文管理"
  note="HF日榜：2026-12-02；原文核验：方法设计、表2及消融。"
>}}

**一句话总结：** 把执行、记忆和预算控制交给强模型，检验固定 Agent 工作流是否仍然有益。

**研究问题：** 复杂 harness 的预设规则可能帮助弱模型，却也可能限制强模型针对具体任务选择策略。

**核心方法：** Freehand 提供 shell、可编辑的原生对话历史文件和预算计量，让模型选择命令超时、整理历史与工作方式。权限、沙箱和总预算仍由宿主控制；论文并未主张移除这些边界。

**技术亮点：** 把“允许自行决策”配上实际可操作接口：能编辑记忆，也能看到 token、费用和时间消耗。对照包含只给 bash 但仍固定流程与超时的方案。

**实验结果：** 表2的 Terminal-Bench 4、GPT-6-astra 设置中，分数从 Codex 的54.6%到57.1%，每任务费用5.88美元降至3.12美元。Terminal-Bench Science 则从58.1%到63.8%，但记录时间35.3分钟增至58.9分钟；总体趋势不能写成每项任务都更快。

**应用场景/方向联系：** 对 Agent harness、可逆上下文管理和自主预算分配很有启发，可用于区分模型能力与外围工作流的贡献。

**研究价值与局限：** 作者在较弱模型上观察到第一方 harness 重新占优。结论依赖模型能力、任务和计时协议；简化工作流不是适用于所有 Agent 的普遍定律，更不能代替宿主权限控制。

### Anisotropic Stochasticity for Inference-Time Scaling of Flow Models

{{< paper-meta
  authors="Yeonwoo Cha、Yunseo Park、Seunghoon Hong"
  date="Tue, 1 Dec 2026 12:26:58 UTC"
  arxiv="2612.01677"
  arxivURL="https://arxiv.org/abs/2612.01677"
  fulltext="https://arxiv.org/html/2612.01677"
  fulltextLabel="论文全文"
  source="arXiv"
  directions="Flow Matching、推理时扩展、生成理论"
  note="arXiv六分类发现；原文核验：第3—4节、表3及附录B表5。"
>}}

**一句话总结：** 让探索噪声更多投向会改变最终结果的方向。

**研究问题：** Flow 模型复制中间状态后，用各向同性噪声分支，可能得到看似不同却最终趋同的样本，浪费奖励搜索预算。

**核心方法：** 论文以终点预测对扰动的敏感性分析探索效率，用后验协方差塑造噪声，构造保持原 flow 边缘分布的 SDE；相应漂移校正可化为与流加速度有关的计算。

**技术亮点：** 无需显式存储高维协方差矩阵，采用 Lanczos 与向量—雅可比乘积近似采样。默认分支转移计四个 NFE-equivalent，而各向同性方案为一个，评估计入了这部分额外开销。

**实验结果：** 在 DAS 的美学奖励实验中，分数从8.607升至9.082。附录四粒子、H200的 pointmaze-giant 设置中，成功率0.200到0.267，同时每返回动作耗时13.34秒增至14.35秒，收益并非免费。

**应用场景/方向联系：** 适合生成模型推理时搜索、奖励对齐和离线强化学习，重点是改变探索方向而非单纯增加噪声幅度。

**研究价值与局限：** 连续时间的边缘保持结论与有限步实现应区分；实现还使用雅可比对称及低迭代近似。更高奖励不必然代表更广泛的人类偏好或生成多样性，导数计算也带来额外成本。

### World Turing Machine: Learning Read-Write Memory for 3D Worlds

{{< paper-meta
  authors="Mingrui Wu、Zhaozhi Wang、Shiping Fu、Kaicheng Yu、Qixiang Ye、Tong Zhang"
  date="Mon, 30 Nov 2026 19:00:17 UTC"
  arxiv="2612.00140"
  arxivURL="https://arxiv.org/abs/2612.00140"
  fulltext="https://arxiv.org/html/2612.00140"
  fulltextLabel="论文全文"
  source="arXiv"
  directions="世界模型、空间记忆、3D推理"
  note="arXiv六分类发现；原文核验：第3节、表1—3。"
>}}

**一句话总结：** 学习可读写的空间记忆，用同一读取器预测视图和反查姿态。

**研究问题：** 跨视角观察需要保留证据，也需要对未见位置作预测；仅缓存历史帧并不自动获得可查询的空间状态。

**核心方法：** World Turing Machine 将记忆拆为 Address 与 Content。写入前 Reader 预测当前观察特征，Writer 复用读取权重，以预测残差修正内容、以几何证据更新地址；局部和全局预测目标共同训练读写机制。

**技术亮点：** 同一 Reader 既支持已知姿态下的特征预测，也支持搜索候选姿态匹配目标图像，无需另设定位头。在线变化的是记忆，读写网络参数在推理时固定。

**实验结果：** ScanNet留出视图的特征余弦相似度为0.528，top-1检索26.91%。ViewSuite总分68.5，ViewAgent为52.6；其中迭代视角规划 IVP 成功率实际为56.8%，不能将68.5写成所有规划任务的成功率。

**应用场景/方向联系：** 适合世界模型、空间记忆与无任务专用策略训练的视角规划，尤其值得看“先预测、再写残差”的机制。

**研究价值与局限：** 主设置依赖相机姿态，特征预测也不等于像素或物理状态预测。0.12B仅指可训练参数，计入冻结编码器和深度估计器后约0.76B；候选姿态搜索仍有额外计算。

### Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models

{{< paper-meta
  authors="Xijun Wang、Yizhen Zhang、Zanwei Zhou、Yuchi Xu、Liangyu Yuan、Yicheng Ji、Wenbo Su、Xin Li、Zhibo Chen、Bo Zheng"
  date="Tue, 1 Dec 2026 07:49:46 UTC"
  arxiv="2612.01206"
  arxivURL="https://arxiv.org/abs/2612.01206"
  fulltext="https://arxiv.org/pdf/2612.01206"
  fulltextLabel="论文PDF"
  source="arXiv"
  directions="视频生成、流式渲染、像素扩散"
  note="arXiv六分类发现；原文核验：PDF第3—4节、表1—4。"
>}}

**一句话总结：** 把潜变量解码、升采样和细节生成合为每块一次前向的渲染器。

**研究问题：** 低分辨率视频先经 VAE 解码、再经独立增强模型，会串联延迟，也容易放大模糊与闪烁。

**核心方法：** Video-PiD 用潜空间专属轻量接口对接不同上游生成器，再由共享 Visual DiT 与因果像素分支融合时空上下文和多尺度细节。块因果注意力及有界状态支持持续输出。

**技术亮点：** 通过空间、时间和多分辨率渐进训练建立渲染先验，再用真实高质量数据与生成输入/增强伪目标适配分布，最后以空间和时间对抗后训练实现一步渲染。

**实验结果：** 单H800处理200帧、2560×1440视频，LingBot-World v2设置中后端耗时由 VAE+FlashVSR Plus Turbo 的25.28秒降至12.11秒，峰值显存30.44降至27.04GiB，MUSIQ66.0到68.5。五个上游模型均有比较，但并非对所有增强基线、所有质量指标全面领先。

**应用场景/方向联系：** 适合交互世界模型的输出后端、高分辨率流式视频和像素空间生成。

**研究价值与局限：** 这是完整 latent-to-RGB 后端的加速，不是上游世界模型总延迟减半。伪高质量目标和感知指标无法保证新增细节真实，新的潜空间仍需适配接口与数据。

## 📊 今日研究趋势

**持久证据与临时推理正在分工。** OnQue保存几何和外观、按查询构图，WTM学习读写状态，Freehand让模型直接管理历史。三者都不是简单扩大上下文，但各自依赖地图、姿态或模型自管理能力，不能互相替代。

**生成系统把不同能力交给不同模块。** Contact-WAM为触觉提供独立容量，DominoPlanner把可计算物理交给工具，Video-PiD把高分辨率输出集中到渲染后端。模块化带来可检查的接口，也需要验证误差如何跨模块传播。

**计算预算要按实际路径比较。** 全分辨率细化和协方差噪声增加了单步成本，单次大骨干前向或一步渲染则减少部分重复计算。质量、耗时、显存与任务成功应同时报告，不能只选最有利的一个指标。

## 🏆 最值得关注的 3 篇

1. **[Contact-WAM](https://arxiv.org/abs/2612.01086)**：把触觉未来纳入世界动作模型，且有去触觉消融和真机插入对照。
2. **[DominoPlanner](https://arxiv.org/abs/2612.02403)**：用可执行工具规划物理因果链，展示规划、验证与视频生成之间的分工。
3. **[Anisotropic Stochasticity](https://arxiv.org/abs/2612.01677)**：从终点敏感性重新设计Flow模型的探索噪声，并计入导数计算开销。

---

来源：arXiv 12月2日公告批次及 Hugging Face 近期日榜。已核验短名单首次提交记录与入选论文方法、实验；本期为新批次精选，收录日期不等于首次提交日期。生成时间：2026-12-03 06:01（Asia/Singapore）。
