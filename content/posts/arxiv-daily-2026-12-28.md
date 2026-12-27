---
title: "AI每日精选 · 2026-12-28"
date: "2026-12-28T05:51:50+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "扩散采样", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "六篇近期论文补遗，关注手物交互、空间推理、扩散采样与视频评测。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-25"
arxiv_counts: {"cs.CV": 301, "cs.RO": 134, "cs.AI": 401, "cs.LG": 365, "cs.GR": 17, "cs.MM": 11}
---

本期补遗选读六篇于 12 月 24 日首次提交的论文。生成视频里，手指碰到杯子时有没有穿过杯壁？把机器人熟悉的物体挪到桌子另一端，它还能抓准吗？从手物接触到多视角问答，再到长视频重建与自动评审，我们关注模型如何保留可供核查的空间和时间信息。

## 📄 论文精选

### HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction

{{< paper-meta
  authors="Shaocong Dong、Lihe Ding、Feiyu Yao、Chenxiao Yang、Li Yi、Dan Xu"
  date="Thu, 24 Dec 2026 07:21:20 UTC"
  arxiv="2612.40471"
  arxivURL="https://arxiv.org/abs/2612.40471"
  fulltext="https://arxiv.org/html/2612.40471"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="手物交互、视频生成"
  note="原文核验：表 1 的 TACO 测试与消融。"
>}}

**一句话总结**：手指看起来握住了杯子，三维空间里却可能穿过杯壁。HOI-World 同时生成画面和可测量的手物几何。

**研究问题**：仅凭视频很难区分真实接触和投影重叠，尤其在物体挡住指尖时。怎样让生成结果可以直接检查？

**核心方法**：作者在预训练视频扩散模型旁加入点云分支，让两个分支联合去噪。后处理从点云恢复物体刚体运动和 MANO 手部参数。

**技术亮点**：每个点都携带当前坐标、首帧坐标和手或物体的身份标记。即使手指移动，首帧坐标仍提供跨帧对应关系。

**实验结果**：在 TACO 已见条件 Test1 上，去掉首帧规范坐标后，接触状态交并比从 75.10% 降至 71.82%，穿透体积从 4.92 增至 7.18 立方厘米。

**应用场景/方向联系**：生成抓取示范时，可用接触区域和穿透体积筛查轨迹，再检查动作能否迁移到真实机械手。

**研究价值与局限**：几何指标也会分歧。在未见类别 Test4 上，模型的穿透体积低于 SyncDiff，但接触交并比为 24.15%，低于对方的 26.70%。

### EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation

{{< paper-meta
  authors="Zhian Su、Wei Yu、Yicheng Ma、Xidan Zhang、Weijie Kong、Huixu Dong"
  date="Thu, 24 Dec 2026 08:42:33 UTC"
  arxiv="2612.40587"
  arxivURL="https://arxiv.org/abs/2612.40587"
  fulltext="https://arxiv.org/html/2612.40587"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="机器人操作、VLA"
  note="原文核验：表 2 真机分布变化实验。"
>}}

**一句话总结**：EquiKey 让单次示范提供少数关键位姿，预训练策略负责生成位姿之间的连续动作。

**研究问题**：当物体被挪到训练区域之外，机器人可能仍然知道该做什么，却把手伸向原来的位置。

**核心方法**：系统从一次新任务示范中学习物体相对坐标下的关键位姿序列，执行时按时间安排这些目标，交给冻结的 EquiKey-VLA 生成控制指令。

**技术亮点**：SE(3) 等变性要求物体整体旋转或平移时，相关目标位姿随之变换。几何约束由上层预测器承担，底层仍可复用已有动作技能。

**实验结果**：在已知任务的真机测试中，每项任务在区域内外各试 10 次。EquiKey 在熟悉区域的成功率为 90.0%，LoRA 为 93.3%。移到训练区域外，两者分别为 66.7% 和 13.3%。

**应用场景/方向联系**：适合检查工作台布局改变后，系统能否把相同操作迁移到新的空间位置。

**研究价值与局限**：优势主要体现在区域变化上。单次示范仍依赖预训练策略已有的操作能力，少量真机试验也难以覆盖罕见失败。

### A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling

{{< paper-meta
  authors="Yihao Bu、Dan Lian、Zhenguo Gao"
  date="Thu, 24 Dec 2026 14:25:51 UTC"
  arxiv="2612.41046"
  arxivURL="https://arxiv.org/abs/2612.41046"
  fulltext="https://arxiv.org/html/2612.41046"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="扩散模型、少步采样"
  note="原文核验：理论分析与表 1 五种随机种子实验。"
>}}

**一句话总结**：只允许十次模型调用时，随机扰动的时间结构也会影响生成质量。

**研究问题**：确定性采样和每步加入随机噪声之间，有没有既能探索更多样本又能控制少步误差的方案？

**核心方法**：论文分别用渐近协方差衡量扰动积累后的有效扩散强度，用泊松方程解的范数约束有限步余项，据此选择有界的结构化驱动序列。

**技术亮点**：Fast-Driver Sampler 将打乱的 Lorenz 序列用于采样修正。这个设计同时考虑长期扩散强度和实际只跑少数几步时的偏差。

**实验结果**：在 ImageNet-256 上用 DiT 和 DDIM，每个随机种子生成 5 万张图。固定 10 次模型评估，ODE 与 FDS 的平均 FID 分别为 6.25 和 5.70，召回率分别为 0.505 和 0.517。

**应用场景/方向联系**：比较低延迟图像生成方案时，可在同一模型调用预算下同时检查样本质量和覆盖度。

**研究价值与局限**：高斯驱动无法由文中同一上界统一控制有限步余项。这是该证明的边界，不能据此断言高斯噪声在所有采样器中都更差。

### PlanePruner: Plane-Guided Visual Token Compression for 3D Spatial Reasoning

{{< paper-meta
  authors="Yu Zhou、Yuze He、Mengfei Xia、Sheng Ye、Changsong Lei、Kairui Wen、Shaocong Wang、Yong-Jin Liu"
  date="Thu, 24 Dec 2026 07:40:40 UTC"
  arxiv="2612.40503"
  arxivURL="https://arxiv.org/abs/2612.40503"
  fulltext="https://arxiv.org/html/2612.40503"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="空间推理、视觉语言模型"
  note="原文核验：表 1 多视角压缩对照。"
>}}

**一句话总结**：PlanePruner 把不同视角里属于同一平面的图像块合并，让有限的视觉 token 保留房间布局。

**研究问题**：室内视频会反复拍到同一面墙。按视觉相似度压缩时，如何避免把外观相似、空间位置不同的两面墙混在一起？

**核心方法**：先用拟合出的平面组织观测，再由轻量编码器结合外观、图像块几何和平面描述，更新特征后聚合。

**技术亮点**：场景压缩不依赖具体提问。模型可以复用同一份场景表示，回答房间大小和物体距离等不同问题。

**实验结果**：Qwen3-VL 使用 20 个视角时，未压缩的 2420 个 token 在 VSI-Bench 上平均得分 43.20。限制到 512 个后，PlanePruner 得到 47.02，CoVeR 为 43.62。

**应用场景/方向联系**：适用于需要反复查询同一室内场景的问答系统，尤其值得检查房间尺度估计。

**研究价值与局限**：PlanePruner 联合训练了残差编码器和语言适配器，表中部分基线沿用未压缩检查点。分数差距不能全归给平面聚合。

### Compact and Unified Feed-Forward 4D Gaussian Splatting

{{< paper-meta
  authors="Minseo Lee、Joonhyuk Park、Byeonghyeon Lee、Minhyeok Roh、Bongho Lee、Joonsoo Kim、Eunbyung Park"
  date="Thu, 24 Dec 2026 09:47:39 UTC"
  arxiv="2612.40687"
  arxivURL="https://arxiv.org/abs/2612.40687"
  fulltext="https://arxiv.org/html/2612.40687"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="动态三维重建、4D Gaussian Splatting"
  note="原文核验：表 2 时间一致性评测。"
>}}

**一句话总结**：重建长视频时，沿用上一段仍然有效的高斯表示，有助于减少片段交界处的跳动。

**研究问题**：把视频切成短片段可以减少计算，但每一段重新拟合场景，同一个物体就可能在边界处突然偏移。

**核心方法**：模型接收多台固定且同步的相机拍摄的视频，无需输入相机位姿。它按片段递推，用键值缓存保留参考信息和前一段的记忆。

**技术亮点**：已有高斯先解释当前画面，再根据重建误差决定哪里需要补充新的高斯。静止区域由此能跨片段保留。

**实验结果**：在 N3DV 六个场景的 48 处片段过渡上，按表中放大 1000 倍的尺度，NoPo4D 分段版、统一版和本文方法的边界变形误差依次为 20.96、7.01 和 3.91。

**应用场景/方向联系**：评估动态场景回放时，可单独抽取拼接处，比较运动补偿后的相邻帧。

**研究价值与局限**：运动区域误差仍为 25.61，接近 NoPo4D 统一版的 26.33。边界更稳定，快速运动的细节仍有改进空间。

### OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL

{{< paper-meta
  authors="Hongyi Fu、Bin Wen、Kai Cheng、Haonan Fan、Changyi Liu、Zeyu Wang、Xuanyu Zheng"
  date="Thu, 24 Dec 2026 13:45:31 UTC"
  arxiv="2612.40984"
  arxivURL="https://arxiv.org/abs/2612.40984"
  fulltext="https://arxiv.org/html/2612.40984"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视频评测、智能体工具调用"
  note="原文核验：表 4 指令遵循消融。"
>}}

**一句话总结**：OneCritic 把视频是否遵循指令拆成可定位的问题，同时记录结论所依据的时间段和画面区域。

**研究问题**：评审模型可能猜对结论，却指错了出问题的帧。逐条独立检查又会反复读取同一段视频。

**核心方法**：系统先提取指令约束，再把可共享视频信息的标准分组，检索相关片段，调用工具核查局部证据，最后形成判断。

**技术亮点**：训练同时检验语义结论和时空证据。这样可以识别结论碰巧正确、依据却来自无关片段的情况。

**实验结果**：固定 Qwen-3.8-Flash，在四项指令遵循标准上各评 200 段视频。合并评审后每段平均调用从 14.8 次降至 4.2 次，宏平均 F1 从 0.863 降至 0.848。

**应用场景/方向联系**：批量筛查生成视频时可先合并评审，对争议样本再单项复核，保留对应时间和区域供人检查。

**研究价值与局限**：合并节约了调用次数，也损失少量判别能力。调用次数不能直接换算成延迟或费用，仍需计入每次输入长度和工具开销。

## 📊 今日研究趋势

**物体移动后，哪些信息应该跟着变？** HOI-World 同时保存点的首帧位置和当前位置，方便追踪接触。EquiKey 让机械手的目标位姿跟随物体移动。前者用固定参照识别同一个点，后者用相对位置重新安排动作。

**压缩时先找可以共享的部分。** PlanePruner 在视角之间共享平面，动态高斯重建在片段之间复用场景，OneCritic 在评测标准之间共用视频证据。复用是否合算，可以从最可能受损的地方查起，例如快速运动区域和需要独立判断的指令。

## 🏆 最值得关注的 3 篇

1. **EquiKey** 把熟悉区域与陌生区域分开测试，清楚显示几何引导在什么条件下更有用。
2. **HOI-World** 把接触和穿透分别计量，揭示了两种物理指标可能给出不同的排序。
3. **Fast-Driver Sampler** 在固定模型调用次数下改变扰动序列，为少步采样提供了一个可检验的设计选择。

---

本期六篇均来自 arXiv，另查阅了 Hugging Face Daily Papers 近期日榜。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-28T06:01:50+08:00（Asia/Singapore）。
