---
title: "AI每日精选 · 2026-12-14"
date: "2026-12-14T05:55:07+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "生成模型理论"]
categories: ["ArXiv 每日精选"]
description: "近期补遗八篇，关注智能体的视觉记忆、机器人视觉压缩、三维重建与生成控制。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-11"
arxiv_counts: {"cs.CV": 308, "cs.RO": 150, "cs.AI": 403, "cs.LG": 363, "cs.GR": 13, "cs.MM": 9}
---

本期补遗选读八篇首次提交于12月9日至10日的论文。12月11日的 arXiv 六类公告与上期一致，Hugging Face 日榜也未发现新增条目。今天从一个具体问题读起：桌面助手关掉窗口前，该记下文字还是保存整张截图？同样的取舍也出现在机器人的多路相机和长视频的三维重建中。

## 📄 论文精选

### Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter

{{< paper-meta
  authors="Jiaxuan Luo、Xiangxi Shi、Yingxin Jia、Wenqi Zheng、Yuanyuan Tan、Fiona Gu"
  date="Thu, 10 Dec 2026 09:37:13 UTC"
  arxiv="2612.16433"
  arxivURL="https://arxiv.org/abs/2612.16433"
  fulltext="https://arxiv.org/html/2612.16433"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="GUI Agent、视觉记忆"
  note="原文核验：表1、表2及第6节。"
>}}

**一句话总结**：要测出截图的价值，得让助手离开页面之后才知道哪个细节有用。

**研究问题**：助手能回看原页时，答对问题可能只说明它擅长导航。即使禁止回看，文字记录也可能已经包含答案。

**核心方法**：作者审查14个基准的5152个任务，再构造配对回放，把需要记住的内容换成文字、绘图或照片。

**技术亮点**：记录图注时不告知后续问题，并加入邻近截图和OCR对照，分离操作路径和目标外观提供的信息。

**实验结果**：汇总三个8B至9B模型，真实照片细粒度回放中，保存全部截图的准确率为79%，保存全部图注为39%，OCR为25%。

**应用场景/方向联系**：设计桌面助手时，可以优先测试过期弹窗、一次性预览等无法重新打开的内容。

**研究价值与局限**：这组实验说明了截图何时有用。回放中保留所有图片的成本和在线检索失误仍需单独评估。

### PhysCoder: Monocular Video-to-Simulation via Agentic Algorithm Discovery

{{< paper-meta
  authors="David Fox、Kevin Qinghong Lin、Raul Santos-Rodriguez、Mauro Comi、Philip Torr、Mengyue Yang"
  date="Thu, 10 Dec 2026 11:27:14 UTC"
  arxiv="2612.16566"
  arxivURL="https://arxiv.org/abs/2612.16566"
  fulltext="https://arxiv.org/html/2612.16566"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="物理推理、编程智能体"
  note="原文核验：图示算法搜索流程、表1至2及第6节。"
>}}

**一句话总结**：PhysCoder让编程助手逐次改写从视频重建仿真场景的算法。

**研究问题**：单目画面里的大小变化可能来自物体尺度，也可能来自相机距离。直接猜测一整组参数很难定位错误。

**核心方法**：助手从方法库组装计算图，运行重建与仿真，读取节点诊断和渲染反馈，再修改局部步骤。

**技术亮点**：保留历次提交及其反馈，允许复用有效计算。消融实验还分别考察了方法库、记忆和反馈对搜索的影响。

**实验结果**：在100段合成视频上，以物体尺寸为单位的位置误差中位数从初始算法的1.72降至0.99，碰撞F1从0.50升至0.67。初始算法有3段未返回结果。

**应用场景/方向联系**：适合研究如何把视觉误差转为可执行的仿真调试步骤。

**研究价值与局限**：渲染吻合可能对应多组物理参数。实验只覆盖合成刚体场景，真实视频和可变形物体仍待验证。

### FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

{{< paper-meta
  authors="Shenli Zheng、Yu Zhong、Jiacheng Yang、Rongyu Zhang、Zhou Fang、Enyu Li、Peiwen Lin、Chuang Wang、Yuan Du、Yijiang Liu、Li Du"
  date="Thu, 10 Dec 2026 09:42:20 UTC"
  arxiv="2612.16444"
  arxivURL="https://arxiv.org/abs/2612.16444"
  fulltext="https://arxiv.org/html/2612.16444"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="具身智能、VLA"
  note="原文核验：表1及第4.3节。"
>}}

**一句话总结**：FocalRoute把有限的视觉预算分给局部细节和全局概览。

**研究问题**：机械臂接近物体时，腕部视角需要更多细节，但固定给每台相机同样的配额会浪费预算。

**核心方法**：选择分支跨视角保留与任务相关的原始视觉词元，聚合分支用学习到的权重汇总全部有效词元。

**技术亮点**：每一步重新分配不同视角的份额。即使目标暂时没有入选，它的信息仍有机会通过聚合分支进入策略。

**实验结果**：LIBERO上，原策略512个词元的平均成功率为97.00%，RTX 4090推理耗时27.39毫秒。保留96个、聚合32个后为97.05%和16.76毫秒。

**应用场景/方向联系**：部署时可把这一配置与64词元的快速模式放在同一条速度与成功率曲线上。

**研究价值与局限**：64词元模式只需15.57毫秒，但成功率降至95.60%。这些延迟只覆盖策略推理，实际控制周期还包括传感和执行。

### Self-Supervised Camera-Controllable World Models with Latent Transform Attention

{{< paper-meta
  authors="Youngjoon Jeong、Hyunwoo Ryu、Jinwoo Kim、Thomas W. Mitchel、Floor Eijkelboom、Gihoon Kim、Takeru Miyato、Vincent Sitzmann、Taesup Kim"
  date="Wed, 9 Dec 2026 23:42:51 UTC"
  arxiv="2612.15909"
  arxivURL="https://arxiv.org/abs/2612.15909"
  fulltext="https://arxiv.org/html/2612.15909"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="世界模型、相机控制"
  note="原文核验：正交变换构造、表2及局限讨论。"
>}}

**一句话总结**：把视角变化写进注意力运算，可以让模型学习连续运镜如何组合。

**研究问题**：先旋转再平移和反过来操作通常产生不同画面，直接相加的动作向量无法区分这两种顺序。

**核心方法**：LTA用特殊正交矩阵表示潜在动作，在注意力中通过视角间的相对变换对齐特征，用重建训练学习其含义。

**技术亮点**：矩阵连乘保留顺序，转置即可表示逆变换。模型在使用动作时就能利用这些性质。

**实验结果**：蒸馏后给定13个上下文视图，生成192帧，相当于训练长度的3倍。按三个64帧窗口平均，LTA的FVD为699.72，XFactor加组合约束为787.63，越低越好。

**应用场景/方向联系**：用于评估视频世界模型能否把一段镜头运动迁移到新场景。

**研究价值与局限**：超过训练长度的结果值得关注，但还不能保证超长视频不漂移，操作物体的动作也未验证。

### OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport

{{< paper-meta
  authors="Qichao Wang、Shizhuo Cheng、Junyi Zhang、Yuanchuan Wang、Wenzhe Qian、Min Zhang"
  date="Thu, 10 Dec 2026 12:23:14 UTC"
  arxiv="2612.16641"
  arxivURL="https://arxiv.org/abs/2612.16641"
  fulltext="https://arxiv.org/html/2612.16641"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="扩散模型、最优传输"
  note="原文核验：传输方案与表1。"
>}}

**一句话总结**：OT-Steering让扩散采样同时考虑候选的奖励和候选之间的距离。

**研究问题**：中途得分低的样本仍有潜力。过早复制最高分样本容易把预算集中在相似轨迹上。

**核心方法**：作者构造向高奖励倾斜的目标分布，在限制搬移代价的条件下求解从当前样本群到目标分布的传输方案。

**技术亮点**：每个粒子都得到自己的条件分布。DTS据此离散选择去向，BTS则利用加权重心探索连续位置。

**实验结果**：SDXL使用线性SDE和4个粒子，最终按ImageReward择优。DTS的GenEval总分为0.6615，普通四选一为0.6410。

**应用场景/方向联系**：可用于检查增加推理预算时，收益究竟来自多抽几次还是中途重新分配计算。

**研究价值与局限**：在ImageReward数据集上，每条提示平均耗时从41.13秒增加到46.38秒。粒子数相同仍有计算差异，奖励偏好也会影响选择。

### Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval

{{< paper-meta
  authors="Honggyu An、Mungyeom Kim、Minkyeong Jeon、Jisang Han、Jaewoo Jung、Sunghwan Hong、Takuya Narihira、Kazumi Fukuda、Donghwan Shin、Yuki Mitsufuji、Seungryong Kim"
  date="Thu, 10 Dec 2026 18:59:32 UTC"
  arxiv="2612.17335"
  arxivURL="https://arxiv.org/abs/2612.17335"
  fulltext="https://arxiv.org/html/2612.17335"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="三维重建、流式高斯表示"
  note="原文核验：第3.3节与表1。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：ReMemSplat在相机回到旧地点时，先判断哪些区域已经重建得足够好。

**研究问题**：按视频片段反复生成高斯会堆积重复表面，轻微错位还会损害渲染质量。

**核心方法**：系统渲染已有三维高斯，找出新出现或质量不足的区域，在这些位置初始化查询。

**技术亮点**：第二套记忆向解码器返回相关的历史词元，让旧表示也能随新观测修正。

**实验结果**：TartanAir全序列约2803个输入视图下，ReMemSplat以287万个高斯达到24.37 dB的PSNR，ReCoSplat以3550万个达到18.27 dB。

**应用场景/方向联系**：适合长路径室内扫描，尤其是频繁折返、重叠区域多的路线。

**研究价值与局限**：表示更加紧凑，但高斯数仍从128视图的80万增长到全序列的287万，长时间运行需要继续管理内存。

### EgoStage: Scene-Grounded Egocentric Video and 3D Hand Motion Generation

{{< paper-meta
  authors="Bikram Boote、Ozgur Kara、Junho Kim、James M Rehg"
  date="Wed, 9 Dec 2026 21:07:49 UTC"
  arxiv="2612.15791"
  arxivURL="https://arxiv.org/abs/2612.15791"
  fulltext="https://arxiv.org/html/2612.15791"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="第一人称视频、双手运动"
  note="原文核验：表2与附录E.2。"
>}}

**一句话总结**：EgoStage用静态场景约束空间位置，同时生成双手轨迹和交互视频。

**研究问题**：手拿起物体后，物体会离开原位。强制生成画面对齐初始场景的颜色会妨碍模型表达变化。

**核心方法**：模型从重建环境渲染与视角对齐的深度和语义，将这些条件送入视频与三维双手轨迹的联合扩散模型。

**技术亮点**：静态环境提供几何参照，交互导致的外观变化留给模型生成，轨迹误差可以独立于视频观感检查。

**实验结果**：EgoStage-Bench单次采样的关节位置误差为114.6毫米，HandWorld为169.4毫米。三次择优时两者分别为99.8和160.7毫米。

**应用场景/方向联系**：可作为第一人称模仿学习的候选数据生成器，先按轨迹与接触条件筛查样本。

**研究价值与局限**：迁移到EgoDex时，零样本单次关节误差89.6毫米，略高于对照的85.8毫米。论文还展示了用错手和抓错目标的情况。

### Code as Pixels: Language Model Programs for Better Image Diffusion

{{< paper-meta
  authors="Hongyang Du、Yunfei Xie、Cheng Wan、Xiaoyan Cong、Shihang Gui、Shitian Zhao、Vitor Guizilini、Chen Wei、Junjie Ye、Yue Wang"
  date="Thu, 10 Dec 2026 18:59:58 UTC"
  arxiv="2612.17346"
  arxivURL="https://arxiv.org/abs/2612.17346"
  fulltext="https://arxiv.org/html/2612.17346"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="可控生成、图像编辑"
  note="原文核验：第3.1至3.2节、表1与第6节。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：Code as Pixels让程序负责精确改图，再交给生成模型修补局部质感。

**研究问题**：文字的位置、字符和数量可以直接写成绘图指令，扩散模型却很难只凭提示稳定执行这些约束。

**核心方法**：在去噪中途解码当前的干净图像估计，让视觉语言助手编写程序编辑像素，再编码回生成过程。

**技术亮点**：编辑前后的像素差确定掩码，后续只在改动区域去噪。助手还能根据视觉反馈调整程序和采样参数。

**实验结果**：在1200例GEditBench v2上，纯代码编辑的Elo为1014.7。结合MiniMax-H3-Image后为1109.6，追加测试时计算后为1134.1。

**应用场景/方向联系**：适合海报文字替换、图形计数与布局调整，可以逐步检查代码画对了什么。

**研究价值与局限**：多轮调用会增加延迟，复杂场景中定位错误仍会传递给生成模型。实验限于静态二维图像。

## 📊 今日研究趋势

**什么时候需要保留原图？** GUI 实验让关键信息在离开页面后才揭晓。FocalRoute 则用少量聚合词元给选择错误留出余地。两者都值得用来设计延迟出现目标的测试。

**生成时可以把约束放在不同位置。** LTA 在注意力里表达相机运动，EgoStage 用深度和语义限定空间，Code as Pixels 直接修改中间画面。选择哪一层，取决于手里有运动关系、场景几何还是精确绘图指令。

**看结果时也要看预算。** 扩散采样即使固定粒子数，计算时间仍有差别。手部轨迹报告三次择优时，也应同时查看实际只生成一次的结果。

## 🏆 最值得关注的 3 篇

1. **Screenshot or Text Memory** 提供了区分视觉记忆和重新导航的实验设计。
2. **PhysCoder** 展示了如何根据物理仿真的数值反馈修改重建算法。
3. **ReMemSplat** 把长序列画质与高斯数量放在同一张表里，方便评估部署成本。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-14T06:05:07+08:00（Asia/Singapore）。
