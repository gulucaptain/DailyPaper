---
title: "AI每日精选 · 2026-12-13"
date: "2026-12-13T05:56:22+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "生成模型理论"]
categories: ["ArXiv 每日精选"]
description: "周末补遗八篇，涵盖三维多模态、机器人策略、视频与Agent评测、生成模型后训练和场景重建。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-11"
arxiv_counts: {"cs.CV": 308, "cs.RO": 150, "cs.AI": 403, "cs.LG": 363, "cs.GR": 13, "cs.MM": 9}
---

本期是周末补遗，选读八篇于12月5日至10日首次提交的论文。视频模型如何判断时间方向，机器人如何在抓取失误后恢复，网页助手又如何证明答案来自检索？这些问题都需要设计对照实验。另几篇从三维表示、人体与物体的同步运动、奖励后训练和场景生成出发，讨论哪些信息值得让模型共同学习。

## 📄 论文精选

### OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling

{{< paper-meta
  authors="Jason Toskov、Oriol Barbany、Rishubh Singh、Jinya Sakurai、Efe Tarhan、Oğuzhan Fatih Kar、Roman Bachmann、Amir Zadeh、Jesse Allardice、Chuan Li、Carme Torras、Afshin Dehghan、Amir Zamir"
  date="Sat, 5 Dec 2026 22:58:43 UTC"
  arxiv="2612.09231"
  arxivURL="https://arxiv.org/abs/2612.09231"
  fulltext="https://arxiv.org/html/2612.09231"
  fulltextLabel="论文全文"
  source="hf"
  directions="多模态模型、3D表示"
  note="原文核验：图3、表2—3及局限讨论。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：OmniDiMM把文字、图像和多种三维表示编码成离散序列，让同一个模型学习跨表示补全。

**研究问题**：同一个物体可以由网格、辐射场或高斯表示。分别训练转换器，新增一种格式就可能需要重新建立多条转换路径。

**核心方法**：作者把NeRF权重等数据整理为适合空间量化的形式，为不同三维模态训练分词器。联合训练时遮住部分token，让模型从其余模态预测缺失内容。

**技术亮点**：这种设计还能反过来检验三维监督是否有助于二维任务。给定相同训练预算，只改变可用模态，就能将收益与单纯多训练一段时间区分开。

**实验结果**：表3的新视角合成消融中，同为500B训练token，加入三维数据后PSNR从22.911升到23.739，LPIPS从0.152降到0.126。扩大到1T后的结果属于另一个预算。

**应用场景/方向联系**：对多视角生成和抓取感知研究，值得追踪的是共享预训练能否减少每个下游任务所需的标注。

**研究价值与局限**：表2显示未知位姿、尺度和画面滚转会累积误差。训练数据以物体为中心，这些结果对复杂开放场景的解释力有限。

### MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

{{< paper-meta
  authors="Weiyu Zhao、Haozhe Xie、Shuo Yang、Sizhe Zhao、Huan Wang、Shuigen Wang、Qinglin Liu、Chenyang Wang、Shengping Zhang、Xiangyang Ji"
  date="Thu, 10 Dec 2026 15:22:19 UTC"
  arxiv="2612.16918"
  arxivURL="https://arxiv.org/abs/2612.16918"
  fulltext="https://arxiv.org/html/2612.16918"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="VLA、视频预训练"
  note="原文核验：多尺度量化算法、表II及Franka实验。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：MiDiVLA把视频中的关键动作变化集中到最粗的量化尺度，用它为机器人策略提供预训练标签。

**研究问题**：视频里同时变化的有背景、外观和操作动作。若潜变量依赖这些表面线索，换一个场景就可能失去控制意义。

**核心方法**：模型逐级量化动态信息，在最粗尺度加入退化约束，约束关键动作信息的去向。时间组合分支要求模型学习可以跨时段复用的变化，再用生成的潜动作预训练VLA并以机器人数据适配。

**技术亮点**：最粗层之前没有更早的量化层可以携带动作线索。作者逐层扰动编码并观察预测退化，检查动作信息实际分布在哪里。

**实验结果**：使用EgoDex预训练时，SimplerEnv四项平均成功率为64.6%，LAPA和UniVLA分别为52.1%和57.3%。四项Franka真机任务上，三者分别为61.7%、38.7%和49.3%。

**应用场景/方向联系**：适合研究人类视频到机器人动作的迁移。对比不同量化层的干预结果，比仅看重建画质更能解释表示能否用于控制。

**研究价值与局限**：堆杯仍是难点，精细接触需要足够密的时间采样。潜动作预训练也仍需下游机器人数据，四项真机实验不足以证明跨平台泛化。

### CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies

{{< paper-meta
  authors="Jinhe Tang、Yuhao Wei、Ruixiao Dai、Yanan Zhou、Weiming Zhi"
  date="Thu, 10 Dec 2026 15:17:10 UTC"
  arxiv="2612.16912"
  arxivURL="https://arxiv.org/abs/2612.16912"
  fulltext="https://arxiv.org/html/2612.16912"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="移动双臂操作、强化学习"
  note="原文核验：第III—IV节、表4和图9。"
>}}

**一句话总结**：CodeScaff用编程Agent给出的成功轨迹启动强化学习，再让视觉策略向教师学习如何从偏差中恢复。

**研究问题**：程序可以描述顺利时的操作步骤，但物体滑落后，预设动作经常无法继续。只模仿成功轨迹也很少见到这种偏差。

**核心方法**：教师从程序成功轨迹的中间状态开始探索。只有当价值网络估计程序动作回报更高时，教师才模仿该动作。学生先做行为克隆，再通过DAgger收集自己实际访问状态上的教师纠正。

**技术亮点**：程序、教师和学生承担不同任务，程序提供可达的起点，教师探索恢复策略，学生学习从摄像头观察执行。这个区分也决定了哪些结果可以算作真机表现。

**实验结果**：表4在十项物理随机化仿真任务中，程序平均成功率为21.9%，教师为95.9%。图9的六项真机任务每种方法各试30次，加入教师纠正的学生在六项上均超过单纯行为克隆。

**应用场景/方向联系**：适合已有脚本或仿真环境的双臂操作项目，尤其适用于分析失败恢复样本的价值。

**研究价值与局限**：95.9%对应仿真教师。实际部署受视觉遮挡、仿真覆盖和教师质量约束，且需要先得到可用的程序轨迹。

### Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

{{< paper-meta
  authors="Jessica Bader、Mateusz Pach、Serge Belongie、Bartosz Zieliński、Dawid Rymarczyk"
  date="Thu, 10 Dec 2026 18:46:25 UTC"
  arxiv="2612.17284"
  arxivURL="https://arxiv.org/abs/2612.17284"
  fulltext="https://arxiv.org/html/2612.17284"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="视频理解、世界模型评测"
  note="原文核验：第4—6节、图6—8。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：视频正放和倒放的判别器可能利用编码器留下的画质差异，即使画面内容没有给出可靠的时间方向。

**研究问题**：如果压缩过程在开头和结尾留下不同痕迹，模型就能绕开对碰撞、破碎或重力的理解，直接猜测播放方向。

**核心方法**：作者构造随机运动的COCOCHAOS来隔离编码方向线索，又制作具有不可逆过程的无视频编码基准AoT-CF。在SSv2上训练线性探针后冻结参数，改变测试视频的编码方式。

**技术亮点**：在保持内容一致的情况下改变最后一次编码方向，可以检验分类器是否响应压缩痕迹。无损版本则用于观察移除这条捷径后还有多少辨别能力。

**实验结果**：第6.1节中，COCOCHAOS的H.264 35设置下，像素探针对正向编码样本的准确率为98%，反向编码时仅2%。AoT-CF上四种输入表示的无损版本准确率均低于正向编码版本。

**应用场景/方向联系**：设计物理推理或视频生成评测时，可将编码方向与事件方向分开控制，并报告无损对照。

**研究价值与局限**：98%与2%来自特定探针和合成数据。实验说明测量会受干扰，无法据此断言所有世界模型都缺乏物理理解。

### EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

{{< paper-meta
  authors="Nicholas Kluge Corrêa、Anna Höpfner、Aniket Sen"
  date="Thu, 10 Dec 2026 14:25:45 UTC"
  arxiv="2612.16826"
  arxivURL="https://arxiv.org/abs/2612.16826"
  fulltext="https://arxiv.org/html/2612.16826"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="网页Agent、可复现评测"
  note="原文核验：表2、闭卷消融及局限讨论。"
>}}

**一句话总结**：EvidenceQuest把检索环境和数字答案判分固定下来，便于区分Agent能力变化与搜索服务波动。

**研究问题**：在线检索的结果会随时间和服务变化。题目若能靠记忆直接回答，工具调用的贡献也会被高估。

**核心方法**：研究者从葡萄牙语公开资料组织多步证据链，先通过闭卷试答筛掉容易凭记忆完成的题目，再用冻结快照提供离线搜索，以确定性规则核对数值答案。

**技术亮点**：每题重复三次，分别报告平均准确率、至少一次成功和三次全对。这样可以区分偶然找到正确证据与稳定完成任务。

**实验结果**：表2覆盖26个模型、120道题，共9360次尝试。五个模型超过94%，其中两个达到99.2%。13个模型的闭卷汇总准确率为2.7%，作者注明该消融使用最终修订前的题集。

**应用场景/方向联系**：适合比较搜索Agent的工具选择、检索策略和轨迹稳定性。冻结环境也方便复查某一步究竟能检索到哪些证据。

**研究价值与局限**：高分区已出现饱和。题目只用一种语言、有限来源和数值答案，对开放式报告、引用质量及实时网页变化的覆盖较弱。

### FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions

{{< paper-meta
  authors="Daniel Zou、Shalin Jain、Xianghui Xie、Ziqiang Huang、Hang Qiu、Umar Iqbal、Jiefeng Li、Jingrui Yu、Aleksandr Efitorov、Xinghao Zhu、Huihua Zhao、Jan Kautz、Yan Chang、Soha Pouya、Stan Birchfield、Hesam Rabeti、Bowen Wen"
  date="Wed, 9 Dec 2026 19:01:28 UTC"
  arxiv="2612.15683"
  arxivURL="https://arxiv.org/abs/2612.15683"
  fulltext="https://arxiv.org/html/2612.15683"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="4D人体与物体交互、具身学习"
  note="原文核验：第4—6节及表2、表5。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：FORM-HOI从多机位视频恢复人与物体的同步运动，并检验这些轨迹能否用于人形机器人仿真学习。

**研究问题**：只记录人体姿态，很难知道物体在抓取、携带和放下时怎样移动。依赖标记点或穿戴设备又限制了采集规模。

**核心方法**：团队采集50名参与者与96件日常物体交互的43.6小时视频，将各视角预测融合为人体运动和物体六自由度轨迹，再用自动检查和人工复核标出失败片段。

**技术亮点**：复核人员标记问题片段，保留原始姿态估计。作者另外同步采集Vicon参考数据，在质量筛选前测量误差，减少只评估容易样本的偏差。

**实验结果**：表2覆盖独立的16段序列、8件物体和9474帧，人体与物体表面平均Chamfer距离分别为0.96厘米和0.25厘米。表5以每组288条序列、三个种子评估，加入人体运动参考后两种人形策略的学习表现均有改善。

**应用场景/方向联系**：可用于单目交互重建、动作预测和人形操作模仿。不同策略使用参考的方式各异，有的用于初始化，有的进一步监督运动与接触。

**研究价值与局限**：表面距离不能直接说明手指接触或作用力精度。参考验证仅覆盖部分物体，人形策略证据来自物理仿真，尚需真机测试。

### Flow Model Post-Training as Representation Distribution Matching

{{< paper-meta
  authors="Lan Feng、Peter Karkus、Maximilian Igl、Yuxiao Chen、Daniel Dauner、Alexander Naumann、Jef Packer、Wenhao Ding、Xiangyu Chen、Alexandre Alahi、Boris Ivanovic、Marco Pavone"
  date="Thu, 10 Dec 2026 10:33:43 UTC"
  arxiv="2612.16508"
  arxivURL="https://arxiv.org/abs/2612.16508"
  fulltext="https://arxiv.org/html/2612.16508"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="Flow Matching、奖励后训练"
  note="原文核验：第3节、第5节表2及局限讨论。HF收录：2026-12-11；收录日期非首次提交日期。"
>}}

**一句话总结**：FlowRDM在特征空间匹配采样分布与奖励加权分布，让一组样本之间的关系参与更新。

**研究问题**：奖励函数往往不能求导。若只给每个样本单独加权，或让整组样本朝同一方向移动，就难以区分不同候选各自需要怎样改进。

**核心方法**：方法用组内中心化奖励构造目标权重，在固定表示中以核函数比较原样本与加权样本。更新时固定目标侧，通过样本之间的相似度计算各自的改进方向。

**技术亮点**：权重使用一阶近似，计算无需奖励梯度或采样器似然。在具身控制中，比较对象是同一状态下的候选动作，避免把状态难度差异归到动作上。

**实验结果**：表2用2212张评测图像比较FLUX.1-dev。四项归一化训练奖励之和从2.803升至3.198，DiffusionART为3.106。未参与训练的ImageReward为1.54，后者为1.53。各行取各自总奖励最高的评估点，计算预算不同。

**应用场景/方向联系**：适合对照图像生成和机器人策略的后训练目标，特别是考察特征、核函数与奖励之间的关系。

**研究价值与局限**：不同任务仍要选择表示与核函数，闭环分组还依赖价值模型或能回访状态的模拟器。训练奖励提升不能直接换算成人类偏好提升。

### WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors

{{< paper-meta
  authors="Zeyi Zheng、Xinyang Li、Peng Wang、Yan-Pei Cao、Ran Yi"
  date="Thu, 10 Dec 2026 09:23:16 UTC"
  arxiv="2612.16406"
  arxivURL="https://arxiv.org/abs/2612.16406"
  fulltext="https://arxiv.org/html/2612.16406"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="3D场景生成、视频扩散"
  note="原文核验：两阶段训练、表2—3与结论。"
>}}

**一句话总结**：WorldWithin在生成视频的同时维护一份可从新视角重复渲染的三维高斯场景。

**研究问题**：视频中相邻帧看起来一致，换一条相机路线后却可能暴露几何矛盾。若目标是可复用场景，模型需要保存跨视角稳定的结构。

**核心方法**：场景寄存器从多视角视频特征汇集信息，由局部解码器生成统一的3D高斯。训练先用源视角图块建立寄存器与空间的对应，再撤去临时监督，利用新视角渲染和深度约束优化场景。

**技术亮点**：蒸馏时将场景渲染回视频潜空间，让视频评分模型同时评估直接生成的视频和三维渲染结果，最终将联合生成压到四步。

**实验结果**：表2在WorldScore-Static固定抽取的200个样例上，三维一致性为89.83，光度一致性为94.16，六项均值为68.57。消融中去掉初始化阶段后，作者未能训练出有效场景。

**应用场景/方向联系**：适合研究视频先验如何转为可编辑或可重新取景的空间资产。初始化消融也解释了为什么只给最终渲染监督可能很难学到稳定对应。

**研究价值与局限**：固定高斯数量有利于预测计算成本，却可能不足以表达大型或细节密集的场景。上述评测聚焦静态场景，动态交互仍待验证。

## 📊 今日研究趋势

**控制一个变量，才能读懂分数。** 视频重编码改变的是压缩线索，网页快照固定的是检索环境。两者都让评测者更容易追查分数变化的来源。

**示范的用途决定了机器人能学到什么。** MiDiVLA从视频提取动作，FORM-HOI提供人与物体的同步轨迹，CodeScaff则让教师纠正学生偏离示范后的行为。三种监督分别针对预训练、接触关系和失败恢复。

**三维表示也能帮助二维任务。** OmniDiMM用等预算消融检验三维数据对新视角合成的贡献，WorldWithin则让三维场景重新渲染成视频，接受生成模型的反馈。

## 🏆 最值得关注的 3 篇

1. **CodeScaff** 的真机对照直接检验了教师纠错能否帮助视觉策略。
2. **OmniDiMM** 的表3适合考察多模态收益与训练规模的关系。
3. **视频时间方向评测** 提供了一种可用于现有视频基准的重编码对照。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-13T06:06:22+08:00（Asia/Singapore）。
