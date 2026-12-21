---
title: "AI每日精选 · 2026-12-21"
date: "2026-12-21T08:15:29+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频理解", "Flow Matching", "导航"]
categories: ["ArXiv 每日精选"]
description: "七篇补遗，关注人机协作、空间导航、驾驶迁移、视频问答与生成。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-18"
arxiv_counts: {"cs.CV": 321, "cs.RO": 150, "cs.AI": 480, "cs.LG": 480, "cs.GR": 16, "cs.MM": 13}
---

本期补遗选读七篇首次提交于 12 月 16 日至 17 日的论文。厨房任务顺利完成，机器人到底帮了多少忙？导航画面已经很像目的地，为什么还要绕路？再看视频助手如何解释证据不足，以及生成模型怎样在有限的计算时间里保住动作和细节。

## 📄 论文精选

### COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks

{{< paper-meta
  authors="Jin Hyeon Kim、Seonghu Jeon、Hyunkoo Lee、Tongmin Kim、Junsu Kim、MinSeo Kim、Jiwon Kang、Junhyeok Choi、Suhwan Choi、Jaeyoon Jung、Woojin Cheong、Jaeeun Lee、Kyochul Jang、Jisang Han、Hyeongmin Lee、Yuke Zhu、Danfei Xu、Jiajun Wu、Marc Pollefeys、Sunghwan Hong、Youngjae Yu、Seungryong Kim、Yunsung Lee"
  date="Wed, 16 Dec 2026 19:04:53 UTC"
  arxiv="2612.27404"
  arxivURL="https://arxiv.org/abs/2612.27404"
  fulltext="https://arxiv.org/html/2612.27404"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="人机协作、具身智能"
  note="原文核验：仿真设置与表3。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：COOK-E 让人在机器人思考时继续做饭，测量决策延迟对协作的影响。

**研究问题**：当机器人终于决定拿锅时，人可能已经拿走了锅。任务最后完成，也可能全靠人收拾残局。

**核心方法**：五项厨房任务包含并行分工、工序依赖和资源争用。模拟搭档随机器人动作调整计划，同一随机种子下另设单人和双人参照。

**技术亮点**：分别在推理时暂停环境和允许搭档继续工作，再分开记录完成率、机器人贡献和人的等待时间。

**实验结果**：表3中，无通信的 π0.5 在两种仿真设置下完成率分别为 100% 和 96%，但机器人贡献指标均为 0%。这组结果说明团队完成率可以掩盖分工失效。

**应用场景/方向联系**：测试家庭机器人时，可以追踪人是否被迫接管已分配的子任务。

**研究价值与局限**：模拟搭档的补救能力会影响成绩。调用外部模型时，服务延迟也会随运行条件变化。

### Inside the Maze: Explicit Planning Costs for Navigation Latent World Models

{{< paper-meta
  authors="Liuyang Bai、Xinhao Liu、Jing Zhang、Chen Feng"
  date="Thu, 17 Dec 2026 04:09:18 UTC"
  arxiv="2612.27870"
  arxivURL="https://arxiv.org/abs/2612.27870"
  fulltext="https://arxiv.org/html/2612.27870"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="导航、潜在世界模型"
  note="原文核验：表3与规划消融。"
>}}

**一句话总结**：NavLWM 预测走到目标还剩多远，帮助机器人辨别看得见却走不通的近路。

**研究问题**：短期预测结束时，隔墙的目标可能比真正通向出口的走廊更像目标图像。

**核心方法**：用联合嵌入预测架构学习动作之后的视觉状态，同时预测沿可通行路径的剩余距离和移动受阻风险。

**技术亮点**：训练阶段加入距离监督后，规划时还可以直接用预测距离给路线排序。固定模型权重即可分离这两步的贡献。

**实验结果**：Gibson 的 200 个固定回合中，纯视觉模型用 L2 打分的成功率为 40.5%。加入距离监督后仍用 L2 得到 51.5%，同一检查点改用距离打分达到 62.5%。

**应用场景/方向联系**：图像目标导航可分别检查表征是否携带路线信息，以及规划器是否真的利用了它。

**研究价值与局限**：训练依赖可通行距离信号。固定仿真回合的结果仍需在动态障碍和实景定位误差下检验。

### KART: Key-Value Adapter for Rig Transfer to Generalize a Driving VLA Across Vehicle Platforms

{{< paper-meta
  authors="HyunSeo Jang、Seung-Hyun Kong"
  date="Thu, 17 Dec 2026 06:21:37 UTC"
  arxiv="2612.28003"
  arxivURL="https://arxiv.org/abs/2612.28003"
  fulltext="https://arxiv.org/html/2612.28003"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="驾驶 VLA、跨平台迁移"
  note="原文核验：卡车测试场景闭环对照。"
>}}

**一句话总结**：KART 在动作模块读取视觉信息的位置校正相机布局变化。

**研究问题**：同一条道路从乘用车和卡车上看，地平线与车道线的位置都不同。冻结的驾驶模型能否适应这种变化？

**核心方法**：对动作专家读取的键和值缓存加入低秩修正，保留原有动作专家参数，用模型在仿真中表现较好的采样结果训练适配器。

**技术亮点**：把视角变化造成的条件偏移放在缓存接口处理，可以单独比较有无额外车辆记录时的适配效果。

**实验结果**：加入另一辆卡车的记录后，在 157 个卡车相机配置的测试场景中，每个场景运行三次，闭环场景分数从 0.670 增至 0.732，责任碰撞率从 0.144 降至 0.096。

**应用场景/方向联系**：适合研究多相机位置改变后，视觉表征如何传给动作模块。

**研究价值与局限**：这组结果包含额外卡车数据，且来自仿真闭环。不能据此推断真实道路上的事故率。

### Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings

{{< paper-meta
  authors="Yuho Lee、Jisu Shin、Chanjoong Kim、Minsun Yu、Hayoon Park、Jihwan Bang、Juntae Lee、Kyuwoong Hwang、Fatih Porikli、Hwanjun Song"
  date="Thu, 17 Dec 2026 02:11:29 UTC"
  arxiv="2612.27759"
  arxivURL="https://arxiv.org/abs/2612.27759"
  fulltext="https://arxiv.org/html/2612.27759"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视频智能体、第一视角记忆"
  note="原文核验：EgoDIA 构造与表1。"
>}}

**一句话总结**：EgoDIA 要求视频助手在无法回答时解释缺少哪一项证据。

**研究问题**：问杯子放在哪里，可能是记错了物品，也可能画面里有两只杯子，或放下的瞬间恰好在镜头外。

**核心方法**：从第一视角长录像构造前提错误、指代或时间不清、画面无法验证的问题，并配入有证据的问题，检查助手是否滥用拒答。

**技术亮点**：分别衡量拒答、正确诊断和误拒，让一句笼统的无法确定与准确指出问题缺陷获得不同评价。

**实验结果**：表1跨三个骨干模型的平均结果中，直接作答提示换成鼓励拒答的提示后，诊断召回率从 0.018 增至 0.165，但对可回答问题的误拒率也从 0.003 增至 0.563。

**应用场景/方向联系**：记忆助手可以据此选择请求澄清、继续检索或说明相机没有拍到。

**研究价值与局限**：受控问题一次只设置一种缺陷，真实对话可能同时存在多个错误前提和指代歧义。

### OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation

{{< paper-meta
  authors="Tahira Kazimi、Connor Dunlop、Shubhankar Borse、Munawar Hayat、Fatih Porikli、Pinar Yanardag"
  date="Thu, 17 Dec 2026 18:59:57 UTC"
  arxiv="2612.29445"
  arxivURL="https://arxiv.org/abs/2612.29445"
  fulltext="https://arxiv.org/html/2612.29445"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="可控视频生成、物理推理"
  note="原文核验：第3节与表3。HF收录：2026-12-18；收录日期非首次提交日期。"
>}}

**一句话总结**：OctoPhys 尝试让同时发生的两件事各自遵循对应的物理过程。

**研究问题**：画面里香在冒烟、蜂蜜从勺子滴落，模型却可能把烟接到勺子上。整段描述与画面大致匹配时，这种错误容易漏掉。

**核心方法**：训练时分别用单个事件的描述约束视频时空特征，再通过正交约束降低独立事件之间的表示干扰。

**技术亮点**：两种目标与 Flow Matching 一起训练 LoRA。推理时用户仍只需提供文本描述。

**实验结果**：在 10 条多事件提示的盲评中，OctoPhys 和 Wan2.2 的事件呈现评分分别为 3.94 和 3.23，物理常识评分分别为 3.86 和 3.05。

**应用场景/方向联系**：可以用来检查复杂提示中每个运动是否发生在正确对象上。

**研究价值与局限**：盲评规模有限。若两个物体会碰撞或互相驱动，仍需另测分离约束能否保留因果联系。

### Rollout Endpoint Supervision for Image and Video Generation with Flow Matching

{{< paper-meta
  authors="Zhihan Gao、Jiaqing Hu、Yaowu Hu、Peng Chen、Zhenyu Gao、Hongjia Wu、Hongxin Zhang"
  date="Thu, 17 Dec 2026 09:32:50 UTC"
  arxiv="2612.28260"
  arxivURL="https://arxiv.org/abs/2612.28260"
  fulltext="https://arxiv.org/html/2612.28260"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="Flow Matching、视频生成"
  note="原文核验：训练目标与表4。"
>}}

**一句话总结**：让模型连续走两个小步，再检查它是否到达预定位置。

**研究问题**：逐点速度预测准确时，第一次更新的偏差依然可能改变第二次预测所见的输入。

**核心方法**：在相邻采样时刻内做两个 Euler 子步，用第一步产生的状态计算第二步速度，再与同一样本、同一噪声对应的解析终点比较。

**技术亮点**：训练时让模型接触自身产生的偏差，反向传播时重算第一次预测。推理仍使用原采样器。

**实验结果**：Wan2.2-TI2V-5B 在 8 步、均不加离散度权重时，300 段视频的平均主体一致性从 0.931530 增至 0.936434，运动强度指标却从 0.803333 降至 0.666667。

**应用场景/方向联系**：研究少步生成时，应同时检查主体是否稳定、动作是否仍足够明显。

**研究价值与局限**：表4只报告域内条件的均值。短区间的终点监督也没有直接约束整条生成轨迹。

### OptLoop: Joint Step-and-Loop Allocation for Looped Diffusion Transformers

{{< paper-meta
  authors="Jin Li、Yueye Yang、Tao Chen、Saikun Sun、Chenhui Wu"
  date="Thu, 17 Dec 2026 11:18:30 UTC"
  arxiv="2612.28420"
  arxivURL="https://arxiv.org/abs/2612.28420"
  fulltext="https://arxiv.org/html/2612.28420"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="扩散推理、计算预算"
  note="原文核验：离线调度与表1。"
>}}

**一句话总结**：OptLoop 在生成前就决定哪些时间步可以复用速度，哪些时间步值得多算几轮。

**研究问题**：循环型扩散网络每步都有固定开销，减少一次内部循环能省下的时间可能很少。

**核心方法**：用 12 条无标签提示测量运行时间和速度误差，把跳步与选择循环次数放进同一个动态规划问题。

**技术亮点**：在给定延迟预算下离线求解调度表。推理时直接查表，无需再运行一个决策网络。

**实验结果**：在 A800 40 GB、单图推理的 Looped-DiT B/16 上，完整配置耗时 4.96 秒，25% 预算的联合调度耗时 1.21 秒。GenEval 全部 553 条提示的得分分别为 86.89% 和 87.17%。

**应用场景/方向联系**：部署时可按目标设备实测开销，再决定缩短时间序列还是减少内部循环。

**研究价值与局限**：两组分数接近，不能据此断言质量提升。更深的循环网络或不同批量可能改变最划算的调度。

## 📊 今日研究趋势

**把团队表现拆到参与者身上。** COOK-E 记录人在机器人推理期间做了什么，EgoDIA 则统计助手拒绝了多少本可回答的问题。两套评测都能看出用户替系统承担了哪些额外工作。

**预测结果要能参与决策。** NavLWM 在同一检查点上更换路线打分方式，仍能提高成功率。KART 则把适配位置放在动作专家读取缓存的接口。两项实验都提示，排查策略失效时值得单独检查感知和动作之间的信息传递。

**少步生成要区分训练和部署。** 终点监督在训练阶段处理连续预测偏差，OptLoop 在部署前测量计算成本。比较这些方法时，还可以借鉴 OctoPhys，逐一核对多个动作是否仍然存在、是否归属正确。

## 🏆 最值得关注的 3 篇

1. **NavLWM** 的表 3 清楚分离了训练监督和规划代价的作用。
2. **EgoDIA** 展示了鼓励模型谨慎作答时，用户可能付出的误拒成本。
3. **OptLoop** 为固定延迟下如何分配时间步和循环深度提供了实测依据。

---

来源为 arXiv 原文与 Hugging Face Daily Papers。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2026-12-21T08:25:29+08:00（Asia/Singapore）。
