---
title: "AI每日精选 · 2026-12-30"
date: "2026-12-30T05:49:54+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "奖励模型", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注多机器人协作、智能体规划、三维重建与可控生成。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-29"
arxiv_counts: {"cs.CV": 718, "cs.RO": 307, "cs.AI": 904, "cs.LG": 941, "cs.GR": 30, "cs.MM": 22}
---

本期选读八篇论文。多台机械臂合力搬东西，哪些信息必须共享，哪些动作可以各自决定？给三维重建模型多一份相机位姿，为什么反而可能让深度估计变差？从机器人协作到视频换景，我们关注模型怎样选择要保留的信息，以及这种选择在任务成功率、速度和画面质量上带来的取舍。

## 📄 论文精选

### Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation

{{< paper-meta
  authors="Yu-Yang Sheng、Chang-Hsun Wu、Kuei-Chun Wang、Hung-Kai Chung、Sheng-Yu Huang、Chi-Pin Huang、Yu-Chiang Frank Wang"
  date="Mon, 28 Dec 2026 18:59:09 UTC"
  arxiv="2612.45387"
  arxivURL="https://arxiv.org/abs/2612.45387"
  fulltext="https://arxiv.org/html/2612.45387"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="多机器人协作、具身智能"
  note="原文核验：表 1 的 RoboFactory 六项任务。HF收录：2026-12-29；收录日期非首次提交日期。"
>}}

**一句话总结**：多台机器人先共享对下一步场景的预测，再由各自的控制器决定怎样动。

**研究问题**：合力抬起障碍物时，各台机械臂既要知道队友的打算，也要适应自身的运动约束。换掉一个控制器后，怎样保留已有的配合能力？

**核心方法**：协调模块 Brain 读取所有机器人的观测和语言指令，学习预测未来多个视角的三维特征，再给每个动作专家分别提供引导。

**技术亮点**：训练局部策略时冻结协调模块。各台机器人的策略可以独立适配，对协作目标的理解仍来自同一个模块。

**实验结果**：RoboFactory 仿真覆盖两至四台机器人的六项操作，平均成功率为 86.8%，对照 CLS-DP 为 37.7%。四机拍照任务中两者分别为 78.6% 和 8%。

**应用场景/方向联系**：更换机械臂或末端执行器时，可单独测试新控制器能否跟上原有协作节奏。

**研究价值与局限**：局部执行仍依赖全局观测。仿真结果没有回答通信延迟或某个视角暂时缺失时，协作还能维持多久。

### CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback

{{< paper-meta
  authors="Jiaxin Bai、Jiaxuan Xiong、Weizhi Fei、Hao Shi、Hongjun Xu、Yufei Li、Yisen Gao、Haoyu Huang、Zhongwei Xie、Hong Ting Tsang、Boyi Zhang、Qiao Xiao、Yue Guo、Zixuan Yuan、Yangqiu Song"
  date="Mon, 28 Dec 2026 09:04:06 UTC"
  arxiv="2612.44518"
  arxivURL="https://arxiv.org/abs/2612.44518"
  fulltext="https://arxiv.org/html/2612.44518"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界模型、程序生成与规划"
  note="原文核验：表 2 的 Qwen3.5-4B 控制实验。HF收录：2026-12-29；收录日期非首次提交日期。"
>}}

**一句话总结**：能准确回放随机操作的模拟程序，未必能帮规划器找到完成任务的动作。

**研究问题**：随机探索日志里，真正改变局面的事件可能只出现一次。逐步平均计分会让忽略这些事件的程序也拿到高分。

**核心方法**：CodeWM-RL 按动作实际产生的效果分层计算回放奖励，让稀有交互获得足够权重。环境奖励预测则交给只经过监督微调的模型。

**技术亮点**：作者将状态变化和奖励预测分开训练，再让规划器检验候选程序的实际用途，避免用单步准确率替代闭环表现。

**实验结果**：每阶段允许调用 16 次时，Qwen3.5-4B 的监督微调加 Best-of-N 在测试集上的单步准确率为 0.799，控制成功率为 36.3%。CodeWM-RL 对应为 0.792 和 44.2%。

**应用场景/方向联系**：评估可执行世界模型时，可额外构造一组低频但能决定成败的交互，检查程序有没有学会这些分支。

**研究价值与局限**：结果依赖规划器。换用 GIF-MCTS 后，CodeWM-RL 的测试成功率回落至 36.3%，说明模型和搜索策略需要联合评估。

### Real-Time Computer Use Agents with Asymmetric Self-Play

{{< paper-meta
  authors="Rongjie Huang、Ao Qu、Kaichen Zhou、Paul Pu Liang"
  date="Fri, 25 Dec 2026 09:11:00 UTC"
  arxiv="2612.41976"
  arxivURL="https://arxiv.org/abs/2612.41976"
  fulltext="https://arxiv.org/html/2612.41976"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="计算机操作智能体、协同强化学习"
  note="原文核验：表 2 的 cua-speedrun 测试。HF收录：2026-12-29；收录日期非首次提交日期。"
>}}

**一句话总结**：SpeedCUA 让小模型持续操作界面，大模型异步检查进展，必要时接管。

**研究问题**：网页或游戏在模型思考时仍会变化。如果每一步都等待大模型审核，计划可能在执行前就过时。

**核心方法**：4B 执行器处理界面和代码操作，27B 监督器提供计划、纠偏并接管困难步骤。两者在协作轨迹上交替更新，每次固定另一方。

**技术亮点**：双方共享任务成功奖励和少步完成奖励。这样可以直接检验增加监督后，是否减少了返工和等待。

**实验结果**：OSWorld-Verified 上，单独使用 27B 操作模型的平均任务得分为 62.6%，平均用时 313.0 秒。协作版为 65.6% 和 146.2 秒。

**应用场景/方向联系**：实时桌面助手可把常规操作交给快速执行器，把监督资源留给停滞、错误和任务切换。

**研究价值与局限**：在 OSWorld 2.0 上，协作版仍更快，但得分从 28.6% 降至 26.5%。部署时要分别衡量响应速度和任务得分。

### Human-Scene Graph: Agentic Body-Aware Spatial Reasoning

{{< paper-meta
  authors="Miroslav Purkrabek、Shihao Wu、Xuepeng Shi、Marco Manfredi"
  date="Sun, 27 Dec 2026 09:55:05 UTC"
  arxiv="2612.43410"
  arxivURL="https://arxiv.org/abs/2612.43410"
  fulltext="https://arxiv.org/html/2612.43410"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="空间智能、人体与场景推理"
  note="原文核验：表 2 的 Human-Scene QA 5K 评测。"
>}}

**一句话总结**：Human-Scene Graph 将人体关节和周围物体放在同一套可测量的空间坐标中，供视觉语言模型查询。

**研究问题**：判断一个人是否够得到桌上的杯子，既需要知道杯子在哪里，还要知道手臂的姿态。单独检索几张相关画面很难给出可靠距离。

**核心方法**：系统持续记录物体和人体关节的空间关系。冻结的视觉语言模型通过几何工具查询图中的位置、距离和运动变化。

**技术亮点**：评测包含静态关系、动态变化和指定几何编辑。答案由真实标注导出，数值题按容差自动评分，弃答也计错。

**实验结果**：以 GPT-5.6 Luna 为主干，帧检索与场景图方案的总体准确率分别为 20.2% 和 30.0%。动态问题上，场景图达到 41.2%，提高 15.8 个百分点。

**应用场景/方向联系**：人机协作系统可以先检查几何查询结果，再判断错误来自人体定位还是语言推理。

**研究价值与局限**：即使使用场景图，总体仍只有三成答对。人体遮挡和物体定位偏差会影响后续距离计算。

### Gate3R: Confidence-Gated Prior Selection for Feed-Forward 3D Reconstruction

{{< paper-meta
  authors="ShaoWei Huang、Jiarui Chang、Ziyu Yang、Yuting Yu、Mingchi Sun、Yu Guo"
  date="Fri, 25 Dec 2026 04:41:23 UTC"
  arxiv="2612.41763"
  arxivURL="https://arxiv.org/abs/2612.41763"
  fulltext="https://arxiv.org/html/2612.41763"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="三维重建、几何先验"
  note="原文核验：表 3 的真实 COLMAP 位姿实验。"
>}}

**一句话总结**：Gate3R 让重建器分别在有无位姿先验时运行，再根据多视角置信度决定采用哪一份结果。

**研究问题**：相机位姿估计准确时能改善深度，估错时却会把整个场景带偏。没有真实位姿作参照，该何时拒绝先验？

**核心方法**：系统比较纯图像路径和加入先验路径的多视角置信度。只有纯图像路径领先超过设定阈值时，才放弃先验。

**技术亮点**：比较的是同一场景两次预测的相对可信度，避免要求不同场景都满足同一绝对分数。整个过程无需训练新参数。

**实验结果**：在 17 个留出的 ScanNet++ 场景上，纯图像、直接使用 COLMAP 位姿和 Gate3R 的深度相对误差分别为 0.0339、0.0515 和 0.0334。门控选择在 16 个场景中与事后最优选择一致。

**应用场景/方向联系**：可在自动建图流程中用作位姿质量检查，优先关注加入先验后置信度下降的场景。

**研究价值与局限**：主要收益是避免错误先验造成的退化。相对纯图像路径的改善只有约 1.4%，总模型计算量约为单路的 1.67 倍。

### ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models

{{< paper-meta
  authors="Puyi Wang、Jihai Zhang、Guanjie Chen、Dongbin Zhang、Chaoda Zheng、Minqi Wang、Kangjie Chen、Xiangyu Li、Yu Zhang、Boyang Wang、Qi Dou、Yu Cheng"
  date="Fri, 25 Dec 2026 09:42:03 UTC"
  arxiv="2612.42000"
  arxivURL="https://arxiv.org/abs/2612.42000"
  fulltext="https://arxiv.org/html/2612.42000"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="可控视频生成、三维场景表示"
  note="原文核验：表 4 的 Three.js 控制实验。"
>}}

**一句话总结**：ProxyAnything 从真实视频反推简化场景画面，让渲染模型学习如何把粗略布局变成可控视频。

**研究问题**：训练可编程视频渲染器需要大量真实画面和对应的简化渲染图。逐段重建精细三维场景代价很高。

**核心方法**：作者把简化的低多边形画面作为中间表示，用关键帧和深度引导冻结的视频生成器，再通过跟踪原片运动筛掉突跳或逐渐漂移的样本。

**技术亮点**：训练时使用从视频估计的简化画面，测试时直接换成 Three.js 程序渲染的画面，检验两者能否共享一套控制接口。

**实验结果**：无需重新训练，在 120 个运动方向测试片段上，ProxyAnything 与 Wan2.2 的准确率分别为 99.2% 和 26.7%。在 180 个语义控制片段上，两者分别为 87.8% 和 71.9%。

**应用场景/方向联系**：创作者可以先在三维程序中指定镜头运动和物体布局，再把外观细节交给生成模型。

**研究价值与局限**：镜头方向正确并不保证事件符合描述。视角切换子项只测了 30 个片段，泛化范围仍需扩大验证。

### SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation

{{< paper-meta
  authors="Jia Li、Xiaomeng Fu"
  date="Fri, 25 Dec 2026 10:27:52 UTC"
  arxiv="2612.42023"
  arxivURL="https://arxiv.org/abs/2612.42023"
  fulltext="https://arxiv.org/html/2612.42023"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="自回归视频生成、缓存控制"
  note="原文核验：表 3 的 ARIS-256 提示切换评测。"
>}}

**一句话总结**：切换视频提示词时，SpectralMemory 按频率调整缓存，让新要求生效，同时尽量保留原画面的连续性。

**研究问题**：完全清空缓存会使画面跳变，全部保留又容易让旧场景持续出现。两种记忆分别保存了哪些信息？

**核心方法**：作者发现长期保留的起始缓存偏重低频结构，近期缓存提供更多高频细节。方法削弱起始缓存值中的高频部分，并削弱切换前短期记忆中的低频部分。

**技术亮点**：衰减强度随新旧提示语义距离改变，不需要重新训练模型。评测同时考察新提示采纳和原场景保留。

**实验结果**：在 ARIS-256 的 256 对提示上，LongLive 原版与加入该方法后的平均分为 60.4 和 62.8。七类场景中最低的类别均分从 47.7 升到 58.6。

**应用场景/方向联系**：交互式视频编辑可以按切换类型检查效果，区分同一场景的局部修改和彻底换景。

**研究价值与局限**：换用 Self-Forcing 后，最低类别均分仅从 51.3 升至 51.5。对困难场景的帮助随生成骨干而异。

### Relative-Margin Reward for Candidate-set Ranking in Text-to-Image Generation

{{< paper-meta
  authors="Jianqun Zhou、Zhehan You、Zhenhao Wang、Jinhui Zhao、Wei Deng、Xian Hu、Daiguo Zhou、Yu Wu"
  date="Sun, 27 Dec 2026 04:41:45 UTC"
  arxiv="2612.43233"
  arxivURL="https://arxiv.org/abs/2612.43233"
  fulltext="https://arxiv.org/html/2612.43233"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="文生图、奖励模型与偏好排序"
  note="原文核验：Rank-Bench 设计与表 4 后训练实验。"
>}}

**一句话总结**：MarginRM 用同一张参照图衡量每个候选的相对优劣，让多张图的排序共享评分尺度。

**研究问题**：逐对比较的准确率相近，为什么最后选出的最佳图可能不同？局部胜负没有说明差距多大，也容易忽略平局。

**核心方法**：模型依据提示词生成的评判标准，逐项预测候选相对参照图的优势或劣势等级，并解释理由。所有候选与共同参照比较后再排序。

**技术亮点**：Rank-Bench 将平局纳入整组评价，包含 6236 张图像和 902 组排序。共享参照还减少了遍历所有图像对的需求。

**实验结果**：以 FLUX.1-dev 为基础，使用 MarginRM 后训练后，GenEval 分数从 63.72 提高到 72.61，T2I-CompBench 从 49.22 提高到 54.38。

**应用场景/方向联系**：批量选图时可保留每条标准的相对评价，查看某张图因数量、位置或其他条件被降级的原因。

**研究价值与局限**：优化目标仍有取舍。直接优化 PickScore 得到 23.93，高于 MarginRM 的 23.36，但前者的 GenEval 只有 56.96。

## 📊 今日研究趋势

**协调和执行可以分开评估。** 多机器人系统共享未来场景表征，SpeedCUA 则把监督和快速执行交给不同模型。评估分工是否有效，既要看协作任务的完成率，也要检查额外协调是否让行动变慢。

**新增信息也可能造成干扰。** Gate3R 用两条重建路径判断位姿是否可信，SpectralMemory 在提示切换时削弱旧缓存的部分频率。两项研究都保留了不使用新机制的基线，便于分清是在避免退化，还是进一步改善已有结果。

**中间分数与最终用途有时会分离。** CodeWM-RL 的单步准确率略降，闭环控制成功率却提高。MarginRM 的 PickScore 低于直接优化该指标的方案，组合生成得分却更高。选择模型时，需要先确定最终希望完成的任务。

## 🏆 最值得关注的 3 篇

1. **Look Ahead Together, Act Locally** 展示了如何共享协作目标，同时保留可以独立替换的控制器。
2. **CodeWM-RL** 用规划器的实际表现检验模拟程序是否抓住了关键事件。
3. **Gate3R** 用有无位姿的配对实验说明，可靠地拒绝错误输入本身就有价值。

---

来源为 Hugging Face Daily Papers 与 arXiv 原文。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-30T05:59:54+08:00（Asia/Singapore）。
