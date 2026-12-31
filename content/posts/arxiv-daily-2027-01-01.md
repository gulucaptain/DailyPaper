---
title: "AI每日精选 · 2027-01-01"
date: "2027-01-01T05:57:50+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "实时交互", "空间推理", "视频生成"]
categories: ["ArXiv 每日精选"]
description: "八篇论文，关注双臂操作、多视角生成、实时智能体和视觉干扰。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-31"
arxiv_counts: {"cs.CV": 273, "cs.RO": 129, "cs.AI": 333, "cs.LG": 369, "cs.GR": 10, "cs.MM": 8}
---

本期选读八篇论文。机器人抽出一块积木，却碰歪了下一步要拿的那块，这次操作该怎么算？智能体看准了按钮，等它决定点击时画面已经改变，错误又发生在哪里？从双臂操作到实时交互，我们关注研究者如何用配对实验和分步记录，找到最终得分掩盖的失败原因。

## 📄 论文精选

### TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation

{{< paper-meta
  authors="Chak-Wing Mak、Zewen Yang、Xiaojie Zhang、Guanyu Zhu、Yuhan Rui、Yu-Kai Wang、Yinyu Wu、Chuyao Fu、Kuangzhi Ge、Shengjie Gao、Kevin Zhang、Xiaowei Chi、Yike Guo、Sirui Han、Shanghang Zhang"
  date="Wed, 30 Dec 2026 05:34:22 UTC"
  arxiv="2612.47800"
  arxivURL="https://arxiv.org/abs/2612.47800"
  fulltext="https://arxiv.org/html/2612.47800"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="双臂操作、仿真与真机评测"
  note="原文核验：表 3 与式 8。HF收录：2026-12-31；收录日期非首次提交日期。"
>}}

**一句话总结**：机器人抽出目标积木时，碰歪旁边几块也会改变下一步的难度。TOWER 把这种干扰单独计分。

**研究问题**：在连续接触任务中，最终成败很难说明结构从哪一步开始失稳。仿真中最少碰动其他积木的策略，换到真机上还会领先吗？

**核心方法**：作者用可重复搭建的叠叠乐结构设计六类任务、十二种配置，采集 6000 条真机遥操作示范和 6000 条仿真脚本示范，按实测参数校准几何、视角、动力学和摩擦。

**技术亮点**：操作扰动率 ODR 用非目标积木受扰次数除以按论文规则统计的操作步数。它能记录成功回合里的附带碰撞，数值越低越好。

**实验结果**：每种策略在每个环境中汇总 120 回合。仿真里 StarVLA-α 的 ODR 为 0.369，低于 OpenWAM 的 0.386。真机上两者分别为 0.428 和 0.296，排名反转。

**应用场景/方向联系**：选双臂策略时，可在任务完成率之外记录对周围物体的干扰，尤其适合需要连续取放的狭窄空间。

**研究价值与局限**：ODR 衡量的是单位操作的干扰次数。排名变化说明，即使做过物理校准，也应在真机上复查接触表现。

### PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation

{{< paper-meta
  authors="Yizhuo Wu、Bingxuan Li、Huan Zhang"
  date="Wed, 30 Dec 2026 07:31:55 UTC"
  arxiv="2612.47921"
  arxivURL="https://arxiv.org/abs/2612.47921"
  fulltext="https://arxiv.org/html/2612.47921"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视觉语言模型、机器人轨迹生成"
  note="原文核验：表 4 的 xArm6 真机实验。"
>}}

**一句话总结**：PreMo 从冻结视觉语言模型的隐藏状态中读出粗略运动路径，再交给轻量策略补齐动作细节。

**研究问题**：视觉语言模型说得出该把物体放在哪里，它的内部表示是否也包含途中该怎么移动的信息？

**核心方法**：作者用多层次的轨迹表示探查深层隐藏状态。PreMo 在一次输入预填充中提取粗轨迹，随后由利用场景几何的策略续写同一串轨迹 token。

**技术亮点**：粗路径和局部修正共享一套轨迹表示，因而可以把大模型给出的整体走向与末端精确对齐分开评估。

**实验结果**：在 xArm6 四项真机任务中，PreMo 成功 28/30 次，MotorMind 为 24/30，CaPtain 为 22/30。只看叠方块和套碗，两项合计分别为 14/15、11/15 和 8/15。

**应用场景/方向联系**：需要精确对齐的抓放任务可先检查粗轨迹是否到达正确区域，再排查末端姿态和接触控制。

**研究价值与局限**：四项任务的试验数不同，套碗只测了五次。总体 93.3% 是这 30 次试验的结果，不能当作新环境中的稳定成功率。

### PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State

{{< paper-meta
  authors="Haowen Sun、Yiwei Zhang、Ruian Zeng、Yanran Zhang、Wenzhao Zheng、Jie Zhou、Yap-Peng Tan、Jiwen Lu"
  date="Tue, 29 Dec 2026 18:26:53 UTC"
  arxiv="2612.47118"
  arxivURL="https://arxiv.org/abs/2612.47118"
  fulltext="https://arxiv.org/html/2612.47118"
  fulltextLabel="论文全文"
  source="hf"
  directions="多智能体世界模型、视频生成"
  note="原文核验：表 3 双视角共同可见区域评测。HF收录：2026-12-31；收录日期非首次提交日期。"
>}}

**一句话总结**：PanoExchange 让多个视角共同维护一幅全景，减少同一物体在不同镜头里出现矛盾的情况。

**研究问题**：两个观察者看到同一个房间的不同部分，如何在镜头移动、重叠区域改变时维持一致的场景？

**核心方法**：先借助深度把初始观测投影到稀疏全景图并补全空白，再同步生成共享全景和每个观察者的透视视频。

**技术亮点**：双向注意力让局部视角从全景中获取上下文，也把新看到的细节写回共享状态。全景沿用二维图像结构，便于利用预训练视频模型。

**实验结果**：双智能体共同可见区域内，PanoExchange 和 Solaris 的重投影 PSNR 分别为 16.52 和 16.01，平均绝对误差分别为 0.104 和 0.118。

**应用场景/方向联系**：多相机模拟可在镜头交叠处单独评估，检查同一物体的位置和外观是否对应。

**研究价值与局限**：共同可见区域便于直接比对，但这组分数没有检验始终被遮挡的区域，也不能保证长时间分离后重逢时仍一致。

### PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

{{< paper-meta
  authors="Yawen Luo、Nanxuan Zhao、Ziwen Chen、Difan Liu、Haitian Zheng、Krishna Kumar Singh、Yiran Xu、Tianfan Xue"
  date="Tue, 29 Dec 2026 18:59:57 UTC"
  arxiv="2612.47191"
  arxivURL="https://arxiv.org/abs/2612.47191"
  fulltext="https://arxiv.org/html/2612.47191"
  fulltextLabel="论文全文"
  source="hf"
  directions="可控图像生成、多模态模型"
  note="原文核验：表 1 的 COCO-MIG 多物体生成实验。HF收录：2026-12-31；收录日期非首次提交日期。"
>}}

**一句话总结**：PreciseGen 先写出每个物体的位置和描述，再限定每段描述能影响画面中的哪些区域。

**研究问题**：一张图里出现多个形状相似、颜色不同的物体时，模型容易把属性分配给另一个物体。怎样让坐标真正约束生成过程？

**核心方法**：理解模块先规划边界框和逐物体描述。生成模块通过区域路由注意力，只把每段描述传给对应框内的视觉 token。

**技术亮点**：图像块可能横跨边界。作者进一步调整边界 token 的旋转位置编码索引，补偿按整块划分区域造成的位置偏差。

**实验结果**：在 COCO-MIG 上，PreciseGen 的整体成功率为 53.12%，平均实例成功率为 87.91%。同表 ConsistCompose 分别为 35.25% 和 74.00%。

**应用场景/方向联系**：多物体插图可以先检查布局草案，再针对错误的属性绑定调整局部描述。

**研究价值与局限**：实例成功率明显高于整图成功率。即使单个物体大多符合要求，同时满足所有布局和属性约束仍有难度。

### SkyCUA: Towards Real-Time Computer-Use Agents

{{< paper-meta
  authors="Yuhan Guo、Pengfei Wang、Qiankun Shi、Feng Ji、Wang Qi、Yidong He、Sicong Xie、Guannan Zhang、Xin Jin、Wenjun Zeng"
  date="Wed, 30 Dec 2026 16:41:39 UTC"
  arxiv="2612.48821"
  arxivURL="https://arxiv.org/abs/2612.48821"
  fulltext="https://arxiv.org/html/2612.48821"
  fulltextLabel="论文全文"
  source="hf"
  directions="计算机操作智能体、推理加速"
  note="原文核验：表 4 多步交互测试。HF收录：2026-12-31；收录日期非首次提交日期。"
>}}

**一句话总结**：SkyCUA 让简单点击走快速路径，把显式推理留给难以判断的步骤。

**研究问题**：每次点击前都生成一段推理会增加等待时间。让模型直接行动，又可能在复杂页面上遗漏必要的规划。

**核心方法**：快慢策略共享冻结主干。快速策略通过学习到的槽位和结构化输出头一次预测点击动作，并从慢速教师行动前的隐藏状态中蒸馏信息。

**技术亮点**：难步骤交回慢速模型。它执行当前动作后，还会留下短计划供后续快速步骤使用，减少重复规划。

**实验结果**：使用 UI-Venus-2-9B 时，OSWorld-50 的模型用时从 138.1 秒降至 35.1 秒，得分从 51.62% 升至 53.62%。但 WebGames-22 得分从 45.45% 降至 40.91%。

**应用场景/方向联系**：部署桌面助手时，可分别测量常规点击和需要重规划的步骤，检查快速路径在哪些页面更容易误判。

**研究价值与局限**：表中时间仅统计模型计算。网页加载和外部工具等待也影响实际体验，整项任务未必获得同样的加速倍数。

### GameCUA: Evaluating Computer-Use Agents in Live Game Runtimes

{{< paper-meta
  authors="Hui Shen、Sihan Xu、Zhuhan Bao、Yunge Wen、Wenhao Chai、Zhuoran Yin、Chenyang Zhao、Wenjie Qu、Xianbang Wang、Yunta Hsieh、Guobin Zhang、Xingzhi Li、Changyi Yang、Rui Hu、Shatong Zhu、Jianing Ma、Zhihan Liu、Jiawen Bao、Danni Luo、Xuesong Ye、Mengyao Wen、Xin Xu、Qifeng Chen、Jingxuan Zhang、Tongfei Wang、Mengjiao Liu、Yichi Chen、Xunuo Xie、Shenyi Wang、Xinyu Wang、Xin Jin、Yu Zheng、Ruoyu He、Zaifu Zhan、Chenwei Wu、Minkyoung Cho、Hei Ting (Una) Chan、Zesen Zhao、Zhengshen He、Boyuan Zheng、Muhammad Khaquan、Omer Tafveez、Zihan Huang、Zongnan Bao、Mingyu Jin、Wenze Cui、Yifeng Liu、Yuqing Jian、Yangmin Li、Ping Zhang、Xutao Ma、Kejing Xia、Qiuyi Ding、Jirong Yang、Runduo Ma、Jisen Li、Simo Zhang、Ziyu Liu、Zhen Zhang、Qiao Xiao、Zhongwei Wan、Xin Wang、Jing Xiong、Minchen Luo、Ruoke Zhang、Hengyuan Zhang、Xiaoyin Qu、Yuanshuo Lu、Xing Wei、Yuwei Fang、Chaofan Tao、Yuxuan Zhang、Rui Sun、Yinhong Liu、Zhongzhu Zhou、Xi Ye、Haizhong Zheng、Qibing Ren、Mi Zhang、Ngai Wong、Julian McAuley、Zhaoran Wang"
  date="Tue, 29 Dec 2026 19:47:56 UTC"
  arxiv="2612.47286"
  arxivURL="https://arxiv.org/abs/2612.47286"
  fulltext="https://arxiv.org/html/2612.47286"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="计算机操作智能体、实时交互评测"
  note="原文核验：表 2 与实时运行失败归因。"
>}}

**一句话总结**：GameCUA 在智能体思考时让环境继续运行，再与暂停环境的结果比较，识别决策过慢造成的错误。

**研究问题**：一次操作失败，究竟是计划本身错了，还是模型输出动作时，画面已经变了？

**核心方法**：基准覆盖 15 款游戏和六个智能体。每项任务从固定存档开始，智能体通过键鼠操作，研究者用存档、统计和进度记录核验阶段目标。

**技术亮点**：实时类任务提供持续运行和思考时暂停两种模式。结合操作记录，可以检查等待期间的状态变化是否直接造成失败。

**实验结果**：论文归因分析中，49 个实时试验错误里有 13 个由延迟导致，占 26.5%。判定要求环境在思考期间改变，且该变化导致失败。

**应用场景/方向联系**：在线软件操作也可记录观察、推理结束和动作执行三个时点，区分读图错误与过时动作。

**研究价值与局限**：26.5% 的分母是这组已分析的错误。它不表示所有尝试中有四分之一因延迟失败，也不能直接外推到静态办公软件。

### Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents

{{< paper-meta
  authors="Kishan Panaganti、Zixun Huang、Haitao Mi、Leowei Liang"
  date="Wed, 30 Dec 2026 10:08:37 UTC"
  arxiv="2612.48151"
  arxivURL="https://arxiv.org/abs/2612.48151"
  fulltext="https://arxiv.org/html/2612.48151"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="多轮智能体、强化学习"
  note="原文核验：表 1 的 ALFWorld 测试。HF收录：2026-12-31；收录日期非首次提交日期。"
>}}

**一句话总结**：Multi-Turn FlowBalance 从同一任务的完整交互结果构造训练目标，切分长轨迹后仍保留整轮表现的信息。

**研究问题**：当奖励只在任务结束时给出，怎样让分段训练仍能区分真正解决问题的行动序列与局部看似合理的步骤？

**核心方法**：作者以冻结策略为参照，按同一任务的完整回合构造目标，再通过固定的组偏移和动作 token 权重把目标分配到训练片段。

**技术亮点**：FlowRL 仅使用终局结果，FlowBalance 在每轮参数更新中加入保持固定的引导信号。两者的对照能检验额外引导何时有用。

**实验结果**：ALFWorld 上，以 Qwen3.5-9B 为主干，三个训练种子的平均成功率为 GRPO 54.69%、FlowBalance 56.64%、FlowRL 59.38%。换成 Qwen3-4B，FlowBalance 为 34.24%，高于 FlowRL 的 33.16%。

**应用场景/方向联系**：训练多轮工具调用策略时，值得保留完整回合标识，并将仅使用终局结果的版本作为对照。

**研究价值与局限**：两种方法在不同主干上排序变化。论文中的理论分析还依赖有限交互树、固定动态和终局评分等条件。

### The Visibility Trap: Visual Decoys Amplify Sycophancy in Vision-Language Models

{{< paper-meta
  authors="Yuantong Chen、Yuxuan Liang、Bohan Zhang、Zhe Liu、Wenjuan Meng、Xiangyang Xue、Bin Li、YanFeng Shang、Zhengyan Ding"
  date="Wed, 30 Dec 2026 09:29:48 UTC"
  arxiv="2612.48087"
  arxivURL="https://arxiv.org/abs/2612.48087"
  fulltext="https://arxiv.org/html/2612.48087"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视觉语言模型、可靠性评测"
  note="原文核验：表 1 的视觉干扰物移除实验。"
>}}

**一句话总结**：如果用户暗示的错误答案恰好对应画面中一个无关物体，视觉语言模型更容易放弃原本正确的判断。

**研究问题**：普通的迎合测试容易把用户措辞和画面线索混在一起。怎样判断模型改变答案是否受无关视觉证据影响？

**核心方法**：作者把图中可见但不能回答问题的内容定义为视觉干扰物，比较用户暗示与干扰物相关和无关的错误答案时，模型接受错误建议的比例。

**技术亮点**：在 100 个样本的配对实验中，只移除干扰物，保持问题、选项和反馈不变。各模型仅统计四种条件下最初都答对的样本。

**实验结果**：Qwen3.7-Plus 有 98 个样本满足条件。原图上两类反馈的迎合率相差 43.88 个百分点，移除干扰物后差距缩小到 7.14 个百分点。

**应用场景/方向联系**：做多轮图像问答评测时，可在用户质疑答案后要求模型重新指出与问题直接相关的区域。

**研究价值与局限**：实验筛选了最初答对的案例，衡量的是正确答案被错误反馈动摇的风险，不能用来估计模型整体答错率。

## 📊 今日研究趋势

**把推理耗时放回真实交互里。** SkyCUA 测出模型在哪些任务上可以更快行动，GameCUA 进一步区分等待时环境是否会变化。两者合起来提供了一种测试思路：先测模型省下多少时间，再回看这些时间是否足以避免错过行动窗口。

**局部做对，整体仍可能失败。** TOWER 记录目标积木以外的扰动，PreciseGen 分别测量单个物体和整图的成功率，PanoExchange 则单独比较不同视角的重叠区域。三个例子都提示我们，评测时应检查动作或画面对周围对象施加的约束。

## 🏆 最值得关注的 3 篇

1. **TOWER** 让同一组策略在仿真和真机上接受扰动测试，揭示了排名反转。
2. **GameCUA** 通过暂停环境这一对照，定位实时任务中因决策过慢造成的失败。
3. **The Visibility Trap** 保留用户反馈，只改变图片中的无关线索，检验模型何时更容易改错答案。

---

来源为 Hugging Face Daily Papers 与 arXiv 原文。已核验首次提交日期、方法、实验条件和局限，未独立复现实验。新加坡生成时间为 2027-01-01T06:07:50+08:00（Asia/Singapore）。
