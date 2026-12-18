---
title: "AI每日精选 · 2026-12-19"
date: "2026-12-19T05:48:47+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频理解", "像素扩散", "三维视觉"]
categories: ["ArXiv 每日精选"]
description: "八篇论文解读，关注动作生成与蒸馏、物理预测、视频记忆、具身探索、自动视觉研究和像素扩散。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-18"
arxiv_counts: {"cs.CV": 321, "cs.RO": 150, "cs.AI": 480, "cs.LG": 480, "cs.GR": 16, "cs.MM": 13}
---

本期选读八篇论文。机器人能否一次算出接下来的一段动作？如果保留多步求解，教师应该在哪一步纠正学生？接着看两种从画面预测三维运动的方法，以及视频模型怎样记住被拿走的物品。最后三篇讨论陌生环境探索、自动开发视觉程序和高分辨率图像预览。

## 📄 论文精选

### DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

{{< paper-meta
  authors="Yuanhao Guo、Junhao Tan、Hejun Zhang、Boxuan Dong、Bin Xiao、Junyi Hu、Zhenxiong Tan、Weihao Yu"
  date="Thu, 17 Dec 2026 16:11:43 UTC"
  arxiv="2612.29037"
  arxivURL="https://arxiv.org/abs/2612.29037"
  fulltext="https://arxiv.org/html/2612.29037"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="VLA、动作生成"
  note="原文核验：表1、表2及局限讨论。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：DirectAct 只调用一次动作专家，就能给出接下来一整段机器人动作。

**研究问题**：把训练好的流匹配策略直接压缩到一步求解时，控制成功率可能大幅下降。模型究竟需要多次修正，还是需要适合单步预测的训练目标？

**核心方法**：作者将动作投影后的内容向量置零，保留区分各时刻的位置编码。动作专家读取视觉和语言信息，直接回归示范中的动作序列。

**技术亮点**：在 Fast-WAM 中继续训练视频预测分支，只改变动作生成方式。这样可以把减少积分步数与重新训练直接预测器分开比较。

**实验结果**：RoboTwin 上，Fast-WAM 在干净和随机化环境的平均成功率，十步流匹配为91.26%，直接改为一步后为79.06%。单次调用的 DirectAct 达到91.03%。

**应用场景/方向联系**：需要压缩动作生成延迟时，可以同时测试减少求解步数和重训动作头两种方案。

**研究价值与局限**：调用次数不等于整机加速倍数。在另一套 LIBERO 实验中，DirectAct 得到94.15%，略低于单步 MeanFlow 的94.65%。

### Outcome or Process? Rethinking Supervision for Flow-Matching VLA Policies

{{< paper-meta
  authors="Zesen Wang、Ruixiao Zhu、Wei Chen、Ruihao Xiao、Xinhai Sun"
  date="Thu, 17 Dec 2026 04:11:31 UTC"
  arxiv="2612.27871"
  arxivURL="https://arxiv.org/abs/2612.27871"
  fulltext="https://arxiv.org/html/2612.27871"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="流匹配、策略蒸馏"
  note="原文核验：表2及表3。"
>}}

**一句话总结**：学生策略在生成动作的半路走偏时，教师可以直接告诉它当前位置该往哪里走。

**研究问题**：同一段最终动作可能经由多条路径生成。只给最终动作标签，学生很难判断自己在中间状态应该如何修正。

**核心方法**：路径速度蒸馏 PVD 让学生先按自己的求解器生成中间状态，在这些位置查询冻结教师的速度场，再拟合教师给出的方向和大小。

**技术亮点**：查询前切断中间状态的梯度，避免把目标误差沿整条求解路径反传。这里的速度指生成过程中的变化方向，与机械臂的物理速度有关但含义不同。

**实验结果**：CALVIN ABC-D 在8万步检查点测试1000条五任务链，三个训练种子的平均连续完成数由动作段监督 DAgger 的4.299升至4.479。全部五项完成率从73.4%升至78.8%。

**应用场景/方向联系**：已有高质量流匹配教师时，可以记录学生实际经过的状态，找出末端动作标签难以解释的局部偏差。

**研究价值与局限**：需要能查询教师内部速度场。仅提供动作接口的黑箱策略无法直接给出这些监督，额外查询也有成本。

### PhyState: From RGB to Physics-Grounded 4D Latent World Models

{{< paper-meta
  authors="Yuqun Wu、Vikram Voleti、Mallikarjun Byrasandra Ramalinga Reddy、Henry Che、Wei Cao、Derek Hoiem、Shenlong Wang、Shimon Vainer、Mark Boss"
  date="Thu, 17 Dec 2026 15:03:22 UTC"
  arxiv="2612.28870"
  arxivURL="https://arxiv.org/abs/2612.28870"
  fulltext="https://arxiv.org/html/2612.28870"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="物理推理、四维世界模型"
  note="原文核验：表3、表4及局限讨论。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：PhyState 从 RGB 画面预测物体上各点的三维运动，把物理状态作为判断世界模型好坏的依据。

**研究问题**：一套特征擅长识别眼前物体，未必擅长预测物体接下来会怎样移动。平均误差还可能掩盖运动部分的偏差。

**核心方法**：作者比较五种预训练编码器，并分别测试冻结与微调。模型先预测未来的潜在表示，再通过四维感知模块解码点轨迹等物理量。

**技术亮点**：作者分开检验当前状态感知与未来状态预测，还在机器人数据中按位移是否超过2厘米拆分点的误差。

**实验结果**：在 PointWorld-DROID 的十帧预测中，单帧 RGB 输入的 PhyState 和 RGB-D 输入的 PointWorld-L 总体误差同为1.30厘米。两者静止点误差分别为0.88和1.21厘米，运动点则为1.91和1.71厘米。

**应用场景/方向联系**：抓取规划更关心物体移动时的位置，选择模型时应单独查看运动点表现。

**研究价值与局限**：机器人实验受数据限制未启用速度和碰撞预测。合成刚体场景中的物理一致性结果不能直接推广到这两项真机任务。

### AMoMo: The Future as a Query for World Motion Models

{{< paper-meta
  authors="Xiaoqian Liang、Hongyuan Chen、Yongshan Zhu、Binbin Huang、Anpei Chen"
  date="Thu, 17 Dec 2026 18:59:59 UTC"
  arxiv="2612.29449"
  arxivURL="https://arxiv.org/abs/2612.29449"
  fulltext="https://arxiv.org/html/2612.29449"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="三维运动预测、视频扩散"
  note="原文核验：表1及局限讨论。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：AMoMo 借用视频扩散模型内部对未来的注意力，直接预测接触位置和三维运动轨迹。

**研究问题**：先生成视频再跟踪物体会引入额外计算。若一开始就要求给出接触点，又把关键定位任务留给了用户。

**核心方法**：模型聚合未来词元指向当前图像网格的注意力，再融合受指令影响的图像特征。整个过程只需一次视频主干前向计算。

**技术亮点**：解码器结合观测深度，为每个路径点预测位置热图和深度图，最后通过相机几何恢复三维坐标。训练只使用轨迹监督。

**实验结果**：在不提供真实接触点的设置下，七个测试集等权汇总的绝对平均位移误差，AMoMo 为13.8厘米，AFUN 为24.7厘米。两者单次推理耗时分别为0.352和0.380秒。

**应用场景/方向联系**：适合从一句操作指令生成粗略的物体运动参考，再由控制器检查可达性。

**研究价值与局限**：三维恢复仍需要有实际尺度的深度。单目深度估错尺度会整体平移轨迹，小部件接触点也容易定位不准。

### LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models

{{< paper-meta
  authors="Meihao Fan、Yuanlong Larry Di、Hongyang Cheng、Sicheng Hu、Weimin Ouyang、YuTong Chen、Hao Jiang、Gyeryung Oh、Yijie Xu、Peterson Co、Shaolei Zhang、Yuan Zhang、Shiji Zhou、Fangyuan Zhao、Rui Ma、Ju Fan、Zhongxia Zhao、Huajie Tan、Shanghang Zhang"
  date="Thu, 17 Dec 2026 15:34:41 UTC"
  arxiv="2612.28941"
  arxivURL="https://arxiv.org/abs/2612.28941"
  fulltext="https://arxiv.org/html/2612.28941"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视频世界模型、状态记忆"
  note="原文核验：表2及两阶段评测流程。"
>}}

**一句话总结**：LotusTea-Bench 检验物体离开视野又重新出现时，模型能否记住上次操作改变了什么。

**研究问题**：拿走一个物体后再打开容器，复原最早的画面反而是错误的。评测必须区分模型没展示内部和展示了错误内容。

**核心方法**：作者控制记忆间隔与四类干扰因素，构造需要再次观察物体的交互，并覆盖多种动作接口。

**技术亮点**：先检查目标是否可见、操作是否符合物理条件，再对物体清单、外观和空间关系分别评分。这样可以追查失败究竟发生在哪一步。

**实验结果**：作者评估15种设置。文字控制组中，Seedance 2.5 的人类偏好胜率为90.0%，记忆分为54.65。Seedance 2.0 的对应结果为87.0%和54.79分。

**应用场景/方向联系**：视频生成系统可以加入物体被移动、遮挡再揭示的回归测试，并保存每一步应当成立的状态。

**研究价值与局限**：偏好胜率和记忆分衡量不同目标，不能直接相减。两款模型的记忆分非常接近，单凭均值不足以判断谁更可靠。

### Benchmarking Embodied Fluid Intelligence

{{< paper-meta
  authors="Boyang Deng、Carl Vondrick、Raja Giryes、Santhosh Kumar Ramakrishnan、Kevin Chen、Gordon Wetzstein、Philipp Krähenbühl、Vladlen Koltun"
  date="Thu, 17 Dec 2026 18:51:00 UTC"
  arxiv="2612.29393"
  arxivURL="https://arxiv.org/abs/2612.29393"
  fulltext="https://arxiv.org/html/2612.29393"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="具身智能、探索与推理"
  note="原文核验：图3及表1。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：Flint 把智能体放进陌生三维房间，让它自己判断要完成什么，再动手操作。

**研究问题**：常见任务会写明目标和可用工具。去掉这些提示后，智能体还得从布局和交互反馈中推断机关用途。

**核心方法**：基准包含283个物理谜题。智能体只能通过第一人称视觉观察环境，没有地图或内部状态可查。

**技术亮点**：作者按每题预算绘制解题率曲线，并把成本拆成访问过多少种状态和每个状态花费多少，比较智能体与人类的探索方式。

**实验结果**：图3给出的每题500美元上限下，Gemini 4 Neon 解题率为98.1%，人类参考值为92.9%。该上限用于比较充分预算下的表现，论文推荐的常规测试预算为每题20美元。

**应用场景/方向联系**：评估自主探索时，最好记录每次观察后获取了什么信息，以及为下一步决策付出了多少计算成本。

**研究价值与局限**：论文发现前沿智能体的成本效率仍低于人类。高预算下的解题率也不能直接预测真实机器人完成同类操作的能力。

### AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?

{{< paper-meta
  authors="Hanoona Rasheed、Mohammed Irfan Kurpath、Mohamed Atef Abouelhadid、Ankan Deria、Diaa Addeen Abuhani、Mazen Hany、Jaseel Muhammad、Fadillah Adamsyah Maani、Md Haider Zama、Bin Ren、Mubarak Shah、Ming-Hsuan Yang、Hisham Cholakkal、Fahad Shahbaz Khan、Salman Khan"
  date="Thu, 17 Dec 2026 18:54:49 UTC"
  arxiv="2612.29408"
  arxivURL="https://arxiv.org/abs/2612.29408"
  fulltext="https://arxiv.org/html/2612.29408"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="自动化研究、视觉智能体"
  note="原文核验：表1、表2及第6.1节。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：AutoCV-Bench 研究模型能否自己搭建、调试和验证一套解决视觉问题的程序。

**研究问题**：直接回答图像问题和为大量图像开发可靠的检测流程，需要不同能力。后者还涉及数据检查、评测设计与误差分析。

**核心方法**：作者在六个领域设置46道问题，给出计算预算和专家参考方案。模型既可以独立开发，也可以担任视觉专家，指挥固定的编程助手执行。

**技术亮点**：固定执行端后，研究者可以比较不同规划者提出的方案。模型还能查看掩码和错误叠加图，依据具体失败样本调整流程。

**实验结果**：统一到百分制后，单独使用编程助手的均分为50.7。四种前沿模型担任视觉专家时，均分落在66.5至72.8之间，人类专家参考均分为67.4。

**应用场景/方向联系**：开发科研助手时，可以保存验证集选择、错误可视化与下一轮修改之间的对应关系，检查方案是否真正利用了反馈。

**研究价值与局限**：均分接近专家并不保证每道题都达到专家水平。隐藏分布变化和需要训练多个模型的流程仍是难点。

### PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview

{{< paper-meta
  authors="Lehan Yang、Haitian Zheng、Zhifei Zhang、Daniel Lin、Yiwei Hu、Xin Lin、Zhe Lin、Sheng Li"
  date="Wed, 16 Dec 2026 20:01:44 UTC"
  arxiv="2612.27478"
  arxivURL="https://arxiv.org/abs/2612.27478"
  fulltext="https://arxiv.org/html/2612.27478"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="高分辨率生成、像素扩散"
  note="原文核验：表2与表4。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：PixelPrism 先让用户看到低分辨率构图，再沿同一条采样路径补足高分辨率细节。

**研究问题**：预览图满意后重新生成大图，主体和布局可能变化。简单放大预览图，又不一定能补出真实纹理。

**核心方法**：冻结的像素扩散主干负责低分辨率语义结构，轻量分支负责高分辨率残差。低分辨率分支自身的采样结果就能用作预览。

**技术亮点**：作者推导两个分辨率下去噪时间步的对应关系，使两条分支能在同一循环里处理噪声水平相匹配的图像。

**实验结果**：表4在 A100、批量为1的设置下报告，单循环方案耗时1.89秒，先采样再加噪的两阶段方案耗时2.92秒。两者在强边缘附近的灰度过冲分别为2.81和1.84，越低越好。

**应用场景/方向联系**：适合先筛选构图再决定是否继续生成大图的工作流，尤其值得检查轮廓和细纹是否按预览保留。

**研究价值与局限**：单循环的速度优势伴随更大的边缘过冲。评估预览一致性时还应另看细节质量，避免只按构图相似度选模型。

## 📊 今日研究趋势

**动作生成有两种不同的提速思路。** DirectAct 重新训练动作头，让它学会一次输出整段动作。PVD 保留求解器，在学生实际经过的位置提供教师指导。选择方案前，先确认手头有动作示范，还是也能读取教师的速度场。

**运动误差要结合任务看。** PhyState 在静止点和运动点上的相对表现恰好相反。AMoMo 则把提供接触点和自行定位分开测试。若要操作一个小把手，整体位移误差之外还要单看接触点定位。

**评估探索要记录每一步花在哪里。** Flint 拆分了探索的状态数量与每个状态的成本，AutoCV-Bench 则分开考察规划者和执行者。两者都能帮助判断追加预算该用于获取新证据，还是分析已有证据。

## 🏆 最值得关注的 3 篇

1. **DirectAct** 展示了同样只调用一次动作专家，训练目标不同能带来多大差距。
2. **PhyState** 的表4适合用来检查总体误差如何掩盖运动区域的预测差异。
3. **AutoCV-Bench** 固定编程助手，单独考察视觉研究方案对结果的影响。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-19T05:58:47+08:00（Asia/Singapore）。
