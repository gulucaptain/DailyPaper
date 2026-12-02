---
title: "AI每日精选 · 2026-11-29"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-29历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-29"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇近期研究，从像素级抠图、接触后果预测和机器人技能积累，到3D部件修复与视频提示切换。重点是利用局部证据纠正已有模型：细边界、失败轨迹、动作后果和新提示都能提供信号。与此同时，更强的响应、更多轮修正也可能增加成本或损伤原有一致性。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### High-Fidelity Image Matting with Pixel-Space Diffusion Transformers

{{< paper-meta
  authors="Baihan Yang、Xin Lin、Yufan Wei、Baiang Li、Yuheng Liu、Juanxi Tian、Xiaohui Xie、Truong Nguyen"
  date="Wed, 25 Nov 2026 18:59:12 UTC"
  arxiv="2611.34929"
  arxivURL="https://arxiv.org/abs/2611.34929"
  fulltext="https://arxiv.org/html/2611.34929"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="视觉与生成式感知"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 直接在像素空间预测 alpha matte，避免潜空间压缩损失细边界。

**研究问题：** 发丝、透明物体和半透明区域需要高频精度，VAE压缩可能抹掉这些信息。

**核心方法：** PixelMatte 复用像素 DiT，将图像、trimap和带噪alpha按空间位置共同编码，两阶段微调后单次前向输出，再作区域与高频校正。

**技术亮点：** 将生成预训练用于细粒度感知，同时把不透明度校准与边缘修正分开。

**实验结果：** 表1在P3M-500-NP、AM-2K、AIM-500及RenderMatte-2K报告SAD、MSE、梯度与连通性，比较多种抠图方法；结果支持直接像素预测的价值。

**应用场景/方向联系：** 适合生成式视觉理解、精细分割与图像编辑。

**研究价值与局限：** 仍观察到饱和区域残留alpha及透明物体的随机种子敏感性；需要trimap，校正模块也需按骨干训练。

### Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures

{{< paper-meta
  authors="Zhiyue Zhao、Mingyu Liu、Bolin Zhang、Liyang Li、Guangyu Huang、Canyu Zhao、Jinchuan Shi、Haokai Zhang、Hao Chen、Chunhua Shen"
  date="Wed, 25 Nov 2026 07:45:51 UTC"
  arxiv="2611.33925"
  arxivURL="https://arxiv.org/abs/2611.33925"
  fulltext="https://arxiv.org/html/2611.33925"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="世界模型与接触物理"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节、表1。"
>}}

**一句话总结：** 用抓取扰动和失败轨迹，训练世界模型区分不同接触后果。

**研究问题：** 只见成功示范的模型容易忽视夹爪位置和时序差异，生成“看起来都成功”的未来。

**核心方法：** WorldReforge 构造约6.2万条扰动轨迹，结合交互区域对齐和表面对应约束，强调物体及夹爪的运动。

**技术亮点：** 利用近似场景下不同动作的后果，减少模型靠背景或成功模板预测未来。

**实验结果：** Cosmos3 Nano相关实验报告物体运动误差降低28.2%，未见设置降低35%，并分别检查夹爪运动和真实视频质量。

**应用场景/方向联系：** 适合动作条件世界模型、抓取失败建模和反事实物理预测。

**研究价值与局限：** 主要训练信号来自仿真扰动；预测误差或真实视频重建改善，不能直接写成机器人策略成功率提升。

### SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation

{{< paper-meta
  authors="Zeyang Guan、Qihao Zhao、Rui Gong、Zhang Haitian、Yalun Dai、Yangyu Huang、Lingao Xiao、Haozhe Du、Xuehui Yu、Ye Lu、Jianjun Gao、Ruoyu Wang、Haowen Bai、Hao Li、Scarlett Li、Kim-Hui Yap"
  date="Wed, 25 Nov 2026 07:37:06 UTC"
  arxiv="2611.33915"
  arxivURL="https://arxiv.org/abs/2611.33915"
  fulltext="https://arxiv.org/html/2611.33915"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="机器人Agent与记忆"
  note="历史补遗；HF日榜：2026-11-26；原文核验：第3节及累积学习实验。"
>}}

**一句话总结：** 把执行证据沉淀为能自行运行的程序，而非只保存自然语言经验。

**研究问题：** 每次失败后重新调用大模型，既昂贵又难积累稳定的控制能力。

**核心方法：** SEEK 用场景条件化程序执行动作，将成功与失败的动作—后果保存到持久证据库；只有程序请求帮助或执行受阻时调用固定模型。

**技术亮点：** 可执行流程与效果证据共同演进，模型参数无需在线更新。

**实验结果：** 42项RoboDojo任务、十次尝试的设置中，分数从27.0到54.4，成功率从19.7%到48.0%；这是跨尝试积累后的结果。

**应用场景/方向联系：** 适合具身技能记忆、程序化控制与部署期自我改进。

**研究价值与局限：** 不能视为首次尝试性能；感知工具和执行接口保持固定，知识按任务分别积累，跨任务迁移仍待验证。

### PartAgent: Agentic 3D Part Segmentation via Expert Integration and Closed-Loop Refinement

{{< paper-meta
  authors="Yang Cao、Zhe Zhu、Yiheng Zhang、Zhengqiang Zhang、Haoyuan Li、Le Wan、Dan Xu"
  date="Tue, 24 Nov 2026 13:07:46 UTC"
  arxiv="2611.32554"
  arxivURL="https://arxiv.org/abs/2611.32554"
  fulltext="https://arxiv.org/html/2611.32554"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="3D理解与Agent"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节、表1。"
>}}

**一句话总结：** 让 Agent 多视角检查并修复3D物体的部件划分。

**研究问题：** 一次性分割容易把相邻部件合并，或将同一部件切碎，语言与几何粒度也可能不匹配。

**核心方法：** PartAgent 结合3D候选区域与2D语义对应，循环观察、提出合并/拆分操作，并通过多视角验证后更新。

**技术亮点：** 把预训练视觉专家作为工具，利用反馈修正分割，不需为该流程额外训练专用模型。

**实验结果：** PartObjaverse-Tiny-WT 的 Mask Match mIoU 为68.41%，较最佳对照高8.53个百分点；表1在相同 watertight meshes 上比较。

**应用场景/方向联系：** 适合开放词汇3D理解、资产处理和工具型视觉 Agent。

**研究价值与局限：** “免训练”仍依赖预训练专家；多轮推理增加成本，遮挡、网格缺陷与部件定义歧义仍会影响判断。

### Residual Guidance for Real-Time Interactive Video Generation

{{< paper-meta
  authors="NaHyeon Park、Kyeong-Hwan Moon、Youjin Jeon、Hyunjung Shim"
  date="Tue, 24 Nov 2026 15:35:58 UTC"
  arxiv="2611.32820"
  arxivURL="https://arxiv.org/abs/2611.32820"
  fulltext="https://arxiv.org/html/2611.32820"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="可控视频生成"
  note="历史补遗；HF日榜：2026-11-25；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 用新提示重新解释前一视频块，推动流式生成及时改变方向。

**研究问题：** 用户换了提示后，历史上下文的惯性会让模型继续旧动作或属性。

**核心方法：** Residual Guidance 对前一块重新加噪，在新条件下提取引导残差，并作用于下一块的早期生成，无需重训主模型。

**技术亮点：** 以少量额外前向计算改变上下文影响，适配多种流式生成器。

**实验结果：** T2V-CompBench动态属性测试中，Self Forcing的提示达成率从0.106升至0.568，但质量分从0.813降到0.806；其他模型也报告响应收益。

**应用场景/方向联系：** 适合交互视频、测试时控制与低成本生成修正。

**研究价值与局限：** 响应与连续性存在取舍，可能带来非预期改变；仍有新提示无法充分反映的样例，不能保证任意命令即时生效。

## 📊 今日研究趋势

失败和局部误差可以成为训练或反馈资源，不必只收集成功样例。

更及时的修正往往伴随额外代价；迭代分割增加调用，视频提示响应也可能略微损伤连续画质。

## 🏆 最值得关注的 3 篇

1. **[High-Fidelity Image Matting with Pixel-Space Diffusion Transformers](https://arxiv.org/abs/2611.34929)**：直接在像素空间预测 alpha matte，避免潜空间压缩损失细边界。
2. **[Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures](https://arxiv.org/abs/2611.33925)**：用抓取扰动和失败轨迹，训练世界模型区分不同接触后果。
3. **[SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation](https://arxiv.org/abs/2611.33915)**：把执行证据沉淀为能自行运行的程序，而非只保存自然语言经验。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
