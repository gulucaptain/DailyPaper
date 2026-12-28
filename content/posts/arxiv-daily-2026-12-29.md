---
title: "AI每日精选 · 2026-12-29"
date: "2026-12-29T05:58:05+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "长期记忆", "三维重建", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇 HF 日榜选读，关注空间推理、机器人控制、长期记忆与世界模型量化。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-25"
arxiv_counts: {"cs.CV": 301, "cs.RO": 134, "cs.AI": 401, "cs.LG": 365, "cs.GR": 17, "cs.MM": 11}
---

本期从 Hugging Face 12 月 28 日日榜选读八篇论文，首次提交时间为 12 月 19 日至 24 日。机器人执行到一半时用户改口，哪些旧观测还值得保留？视频助手看过许多个相似的工作日，又怎样找到那次例外？我们从跨帧几何、任务记录和长期记忆三个角度看这些问题。

## 📄 论文精选

### One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

{{< paper-meta
  authors="Yiran Guan、Cheng Wang、Yuhan Liu、Pei Fu、Zhenbo Luo、Jian Luan、Dingkang Liang、Xiang Bai"
  date="Thu, 24 Dec 2026 18:59:56 UTC"
  arxiv="2612.41456"
  arxivURL="https://arxiv.org/abs/2612.41456"
  fulltext="https://arxiv.org/html/2612.41456"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="流式多模态模型、空间推理"
  note="原文核验：表 4 的 StreamLink 消融。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：Uspace 一边接收视频，一边估计相机位置和场景深度，同时用同一组隐藏状态回答空间问题。

**研究问题**：当视觉编码器逐帧压缩画面时，同一个点在前后帧间的细微移动可能先于语言推理丢失。如何保留这类信息？

**核心方法**：模型从多模态主干直接解码每帧深度和相机位姿。语言分支利用共享表示回答问题，并判断何时已有足够信息作答。

**技术亮点**：StreamLink 在视觉块合并前就把当前帧与历史帧关联起来，让细节尚未压缩时的跨帧对应关系参与编码。

**实验结果**：从相同检查点继续训练 1.2 万步，Sintel 视频深度的平均绝对相对误差在无 StreamLink、仅看当前帧、完整跨帧连接三种设置下分别为 0.380、0.366 和 0.322。

**应用场景/方向联系**：流式导航助手可以同时输出空间答案和深度估计，便于检查回答是否有几何依据。

**研究价值与局限**：收益依赖数据集。NYU-v2 上完整版本误差为 0.089，略高于单帧版本的 0.088。深度精度也不能代替问答正确率。

### Motion World Models for Robot Control

{{< paper-meta
  authors="Xiang Li、Yichi Zhang、Kanchana Ranasinghe、Ryan Burgert、Michael S. Ryoo"
  date="Thu, 24 Dec 2026 18:59:23 UTC"
  arxiv="2612.41448"
  arxivURL="https://arxiv.org/abs/2612.41448"
  fulltext="https://arxiv.org/html/2612.41448"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界模型、机器人控制"
  note="原文核验：表 1 的 CALVIN 连续控制评测。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：Motion World Models 让视频模型同时预测颜色、像素运动和相对深度，再从内部特征生成动作。

**研究问题**：机械臂推动物体时，背景占画面很大一部分。只预测未来外观，模型能否优先关注真正发生位移的区域？

**核心方法**：作者将预训练视频扩散模型改造成 Motion Dreamer，把多个相机视角和三种预测目标排进同一画面网格。视觉输入仅需当前 RGB 观测，任务由语言指定。

**技术亮点**：动作专家一次前向计算就把内部特征转换为一段控制指令。训练阶段的运动和深度监督让控制器能利用场景变化线索。

**实验结果**：在 CALVIN 从 ABC 到 D 的仿真测试中，基础版连续完成五个子任务的比例为 83.0%，Plus 版为 88.5%。平均完成长度分别为 4.63 和 4.74。

**应用场景/方向联系**：评估长程操作时，值得同时报告首步成功率和整条任务链的完成率。

**研究价值与局限**：Plus 版首步成功率为 99.8%，到第五步仍有损失。两版总分差异无法单独说明深度监督的贡献，也不能推断真机可靠性。

### Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback

{{< paper-meta
  authors="Weiyao Zhang、Guojin Zhong、Yue Han、Qirong Wen、Yunbo Tao、Shikun Yang、Conghan Yue、Xingsong Ye、Zhineng Chen"
  date="Thu, 24 Dec 2026 11:10:34 UTC"
  arxiv="2612.40783"
  arxivURL="https://arxiv.org/abs/2612.40783"
  fulltext="https://arxiv.org/html/2612.40783"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="具身智能、工具学习"
  note="原文核验：表 1 的 RoboDojo 分任务对照。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：Obs2Act 把规划教训写成文字，把可以反复执行的感知步骤做成带自检的工具。

**研究问题**：一次插管失败后，系统怎样区分策略选错和孔位看错，避免下一轮反复阅读整段图像历史？

**核心方法**：共享记录逐步保存目标、关键观测、决定、动作和验证结果。任务结束后，复盘模块沿记录定位失败环节，将规划问题和感知问题分开处理。

**技术亮点**：后续任务只接收必要的状态提示。感知工具经验证后可以再次调用，策略经验则保留为可读的文字，不需要更新模型权重。

**实验结果**：RoboDojo 仿真中，五项任务各测三个布局。三轮迭代后总成功次数从 5/15 增至 8/15。插管从 1/3 增至 3/3，叠碗却从 2/3 降至 1/3。

**应用场景/方向联系**：维护机器人技能库时，可对新增工具执行旧任务回归测试，检查是否只适应了最近的失败案例。

**研究价值与局限**：成功运行的平均耗时从 865 秒增至 1548 秒。样本少且成功任务构成发生变化，无法据此估计固定任务的额外成本。

### Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

{{< paper-meta
  authors="Geyi Fan、Yuji Wang、Yi Su、Tong Zhang、Shilin Ma、Mu Lin、Peilang Zou、Yansong Tang"
  date="Tue, 22 Dec 2026 18:05:51 UTC"
  arxiv="2612.37610"
  arxivURL="https://arxiv.org/abs/2612.37610"
  fulltext="https://arxiv.org/html/2612.37610"
  fulltextLabel="论文全文"
  source="hf"
  directions="语音交互、VLA"
  note="原文核验：Audio-Switch 表 2。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：用户中途说换个目标时，SHINE 将理解改口、更新计划和检查执行结果拆开处理。

**研究问题**：机械臂已经搬动物体后，原来的场景状态随之改变。新指令中的那个和刚才的分别指向什么？

**核心方法**：系统把场景变化按时间记录，让负责措辞、规划、验证和恢复的智能体共享记忆，再由视觉语言动作策略执行更新后的计划。

**技术亮点**：评测分别检查交互处理、目标达成和执行约束。即使机器人最后碰到了正确物体，也可能漏掉用户要求的暂停或确认。

**实验结果**：Audio-Switch 的目标修改子项中，共用微调后的 π0.5 执行器时，ASR 加智能体与 SHINE 的交互成功率分别为 6.67% 和 95.00%，指令成功率分别为 51.67% 和 88.33%。

**应用场景/方向联系**：语音机器人测试可在抓取前后分别插入改口，观察故障发生在指代解析还是后续动作。

**研究价值与局限**：对照系统使用了额外提供的位置与阶段完成信息。结果反映整套交互流程的差异，不能把全部提升归给语音识别。

### Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences

{{< paper-meta
  authors="Juhyun Park、Hyunjun Jang、Seungwon Lim、Sunghwan Kim、Junhee Cho、Dongwook Choi、Minseok Kang、Dongha Lee、Jinyoung Yeo"
  date="Sat, 19 Dec 2026 22:58:21 UTC"
  arxiv="2612.32646"
  arxivURL="https://arxiv.org/abs/2612.32646"
  fulltext="https://arxiv.org/html/2612.32646"
  fulltextLabel="论文全文"
  source="hf"
  directions="第一视角视频、长期记忆"
  note="原文核验：EgoDays 表 3。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：每天都在同一处做相似的事，反而让助手更难找出哪一天发生了例外。

**研究问题**：视频记忆系统能否既记住日常规律，又准确找回某一次偏离惯例的事件？

**核心方法**：EgoSandbox 按日程重组已有第一视角视频，并依据片段生成带证据的问题。EgoDays 为五种人物设定各构造 28 天历史。

**技术亮点**：问题分别考察单日事件、跨日关系、惯例和例外。直接提供证据帧的对照有助于区分检索遗漏与看过画面后仍答错。

**实验结果**：1000 道选择题轮换选项运行四次，AKS 总准确率为 43.4%，直接提供证据帧为 77.7%。单看偏离惯例的问题，两者分别为 31.7% 和 65.2%。

**应用场景/方向联系**：设计个人视频助手时，可以同时索引常见行为和偏离记录，并要求回答指回具体日期及画面。

**研究价值与局限**：提供证据后仍有不少错误。日程由现有录像合成，真实用户连续生活中的习惯变化还需要另外验证。

### Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts

{{< paper-meta
  authors="Shaocong Dong、Xiangjun Gao、Lihe Ding、Ping Yin、Dan Xu"
  date="Thu, 24 Dec 2026 06:41:49 UTC"
  arxiv="2612.40423"
  arxivURL="https://arxiv.org/abs/2612.40423"
  fulltext="https://arxiv.org/html/2612.40423"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="CAD 智能体、三维重建"
  note="原文核验：TWJ-Core 表 3 配对测试。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：JunctionAgent 给 CAD 智能体提供连接处的局部截面，帮助找出整体轮廓正确时仍会漏掉的接缝错误。

**研究问题**：扫描薄壁零件时，加强筋与壁面的连接区域可能被遮挡。只看整体拟合结果，怎样知道哪些接缝值得复核？

**核心方法**：工具沿候选模型的每处接缝切出截面，与局部扫描数据比较，再把每一处的判断交给智能体复审。

**技术亮点**：工具明确标出扫描信息不足的区域，避免将看不清的接缝直接判成模型错误。作者还用虚拟扫描器生成具有已知连接结构的测试件。

**实验结果**：TWJ-Core 的 112 个测试件在常规扫描条件下组成 224 对结构正确的运行。基础智能体与 JunctionAgent 出现接缝错误的运行数分别为 52 和 26，错误总数分别为 275 和 63。

**应用场景/方向联系**：逆向建模时可以把接缝复核放在整体形状检查之后，保留需要补扫的位置。

**研究价值与局限**：该比较限于双方整体结构都正确的配对样本，无法说明系统能修复多少整体建模失败。

### SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos

{{< paper-meta
  authors="Xunzhi Zheng、Dan Xu"
  date="Thu, 24 Dec 2026 13:08:55 UTC"
  arxiv="2612.40950"
  arxivURL="https://arxiv.org/abs/2612.40950"
  fulltext="https://arxiv.org/html/2612.40950"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="4D 重建、动态跟踪"
  note="原文核验：Stereo4D 表 2。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：SIFT-4D 根据验证表现调整真实视频伪标签在训练中的权重，让动态跟踪更充分地利用真实场景。

**研究问题**：真实视频的运动和几何伪标签质量不一。大量静止背景还可能淹没运动物体的监督信号。

**核心方法**：作者先依据运动信息筛选样本并构造监督，再用轻量策略动态调整真实数据对模型更新的贡献。

**技术亮点**：策略从验证集表现获得奖励。模型训练到不同阶段时，真实样本的利用程度可以随之改变。

**实验结果**：Stereo4D 的 50 个测试窗口各含 24 帧，采用全局中位尺度对齐。全部轨迹的端点误差从 4RC 的 1.2060 降至 SIFT-4D 的 0.6324，动态轨迹上分别为 0.9659 和 0.4522。

**应用场景/方向联系**：动态场景重建可单独跟踪运动物体的误差，检查背景占比较大时是否掩盖了前景漂移。

**研究价值与局限**：对齐后的短窗口测试不能直接说明长时间运行时的绝对尺度稳定性，数据选择也可能受验证集构成影响。

### TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

{{< paper-meta
  authors="Yufeng Yuan、Shuaiting Li、Jiahao Wang、Jingye Chen、Qiuyu Wang、Hao Ouyang、Yujun Shen、Haibin Shen、Yao Yao"
  date="Mon, 21 Dec 2026 18:59:53 UTC"
  arxiv="2612.35525"
  arxivURL="https://arxiv.org/abs/2612.35525"
  fulltext="https://arxiv.org/html/2612.35525"
  fulltextLabel="论文全文"
  source="hf"
  directions="生成模型、世界模型量化"
  note="原文核验：表 4 的通道敏感性消融。HF收录：2026-12-28；收录日期非首次提交日期。"
>}}

**一句话总结**：TRACER 按缓存误差对后续视频的影响分配校正预算，优先修正会被反复读取的通道。

**研究问题**：因果视频模型把一段画面的键和值写入缓存后，后面的片段会多次读取它们。当前片段很小的量化误差可能逐步放大。

**核心方法**：方法在训练后校准阶段估算每个缓存通道受到扰动时，未来片段的注意力输出会改变多少，再据此分配有限的低秩修正资源。

**技术亮点**：同一注意力头内的通道具有不同敏感性。完整估计还利用查询坐标和数值残差，区分仅靠历史注意力权重无法辨别的差异。

**实验结果**：HY-World 1.5 采用 GPTQ W3A8 时，从按注意力头估计改为完整通道估计，Image 分数从 50.74 增至 51.73，Image tail 从 39.29 增至 41.37。

**应用场景/方向联系**：量化长视频世界模型时，可把后段画质与整体画质分开监测，判断误差是否沿时间累积。

**研究价值与局限**：这组消融衡量特定模型的画质变化。它没有直接测量机器人控制成功率，也不能据此推算其他硬件上的加速幅度。

## 📊 今日研究趋势

**先确认历史信息要用在哪里。** Uspace 在视觉压缩之前关联相邻帧，TRACER 则根据后续帧对缓存的依赖分配量化校正预算。前者担心细节被过早合并，后者关注微小误差被反复读取，两者都需要跨帧评估。

**记住常规步骤，还得能处理例外。** Obs2Act 把反复使用的感知步骤保存成工具，SHINE 根据新指令更新任务，EgoDays 则专门测试偏离惯例的事件。评估这类系统时，除了常规任务的平均成功率，还可以单列改口、遮挡和跨日混淆等情况。

## 🏆 最值得关注的 3 篇

1. **Uspace** 用单帧和跨帧版本比较，分离出历史画面对深度估计的贡献。
2. **Obs2Act** 同时展示了工具复用的收益、个别任务的退步和时间成本。
3. **EgoDays** 把直接提供证据帧作为对照，帮助判断长期记忆系统该先改进检索还是推理。

---

来源为 Hugging Face Daily Papers 与 arXiv 原文。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-29T06:08:05+08:00（Asia/Singapore）。
