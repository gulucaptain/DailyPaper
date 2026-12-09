---
title: "AI每日精选 · 2026-12-10"
date: "2026-12-10T05:51:34+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "生成模型理论"]
categories: ["ArXiv 每日精选"]
description: "八篇精选：在线4D重建、持续音视频规划、双视角世界模型、时间基蒸馏、双手动作表示、视触觉重定向、观察边界学习与Office编辑RL。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-09"
arxiv_counts: {"cs.CV": 339, "cs.RO": 165, "cs.AI": 474, "cs.LG": 458, "cs.GR": 19, "cs.MM": 17}
---

本期精选八篇，讨论模型怎样保留证据、预测未来并减少无效计算：在线3D生成该冻结哪些已见区域，流式音视频如何边规划边输出，双人世界模型如何共享视角？机器人部分关注关节轨迹共享与视触觉互补，另有少步流模型蒸馏，以及学习何时重新观察、如何验证文件编辑结果的两类Agent工作。

## 📄 论文精选

### SAM 4D: Temporally Coherent Online Object Reconstruction

{{< paper-meta
  authors="Artur Jesslen、Berke Ceylan、León Begiristain、Adam Kortylewski"
  date="Mon, 7 Dec 2026 21:47:18 UTC"
  arxiv="2612.12129"
  arxivURL="https://arxiv.org/abs/2612.12129"
  fulltext="https://arxiv.org/html/2612.12129"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="在线4D重建、空间表示"
  note="原文核验：第3—5节、表2/4。"
>}}

**一句话总结**：区分物体哪些表面已被看见，再决定哪些形状token应跨帧保留。

**研究问题**：逐帧运行单图3D生成器会不断重画形状和纹理；只沿用上一帧，又可能把最初幻觉永久保留下来。

**核心方法**：SAM 4D冻结SAM 3D生成器，用其内部状态上的可见性探针区分观测与补全部分，累积可见证据。每帧以此前潜变量热启动，并对已观察区域进行partial forcing，让未观察区域继续生成。

**技术亮点**：形状token影响位姿，而位姿token不反向影响形状；消融据此解释为何稳定形状比单独稳定姿态更有效。探针需要训练，但无需微调生成器，也不增加一次生成器前向。

**实验结果**：表4在CO3D上相邻帧形状一致性从逐帧SAM 3D的约0.49升至0.991，纹理一致性PSNR从18.8升至29.9 dB；DTC上F@1为67.2%。论文同时评估准确性，避免把保持错误形状误认成进步。

**应用场景/方向联系**：适合视频物体资产重建、可见区域记忆和生成式3D表示研究。

**研究价值与局限**：在线表示只使用过去帧，不代表实时：报告约6秒/帧。野外视频的位姿跳变仍接近10%；输入沿用SAM 3D所需图像、掩码和pointmap，不能理解为无需任何几何输入。

### Plan2Stream: Real-Time Long Audio-Video Generation with Continuous Planning

{{< paper-meta
  authors="Lin Zhao、Xinru Jiang、Zhengang Li、Hyeonho Jeong、Hongwu Peng、Haoran You、Ohiremen Dibua、Yan Kang、Xue Lin、Yifan Gong"
  date="Mon, 7 Dec 2026 20:09:48 UTC"
  arxiv="2612.12018"
  arxivURL="https://arxiv.org/abs/2612.12018"
  fulltext="https://arxiv.org/html/2612.12018"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="流式音视频生成、生成系统"
  note="原文核验：第3—6节、表2/6/8。"
>}}

**一句话总结**：让低分辨率规划持续跑在短块合成前面，在有界上下文中提供未来指引。

**研究问题**：大时间块更连贯却增加等待，小块响应快却缺少长期计划；先生成完整计划又会拖慢首输出。

**核心方法**：Plan2Stream共享两阶段参数，规划以较低时空分辨率生成长块，合成读取已完成计划生成短块。滚动指引与对齐RoPE限制上下文并保持训练时布局，音视频采用各自适合的蒸馏目标，两个阶段均使用四步生成。

**技术亮点**：规划、合成和解码在分布式运行时重叠执行；长自生成rollout训练用于缓解流式推理偏移。系统支持文本、图像、音频条件组合的八类任务。

**实验结果**：表6在4张H100、960×544配置下报告24.12 FPS端到端吞吐和2.65秒首输出延迟；2张H100对应11.96 FPS、4.17秒。表8中滚动指引保留接近完整计划的质量，并把首输出等待从5.03降至2.65秒。

**应用场景/方向联系**：适合交互音视频、流式角色生成与分阶段生成系统。

**研究价值与局限**：实时结果依赖多GPU和流水调度，不是单卡零等待。小时级运行能力也不等于小时级语义一致性已充分验证；论文主要定量质量比较覆盖10、60及180秒等长度，并使用内部训练数据。

### CoWorld: Expanding World Modeling to Diverse and Realistic Multi-Agent Environments

{{< paper-meta
  authors="Teng Hu、Songhang Shen、Mingchun Lu、Yuheng Chen、Jiachang Zhang、Yi Lu、Jiangning Zhang、Lizhuang Ma、Ran Yi、Dacheng Tao"
  date="Mon, 7 Dec 2026 19:01:35 UTC"
  arxiv="2612.11927"
  arxivURL="https://arxiv.org/abs/2612.11927"
  fulltext="https://arxiv.org/html/2612.11927"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="多Agent世界模型、多视角生成"
  note="原文核验：第III—V节、表II/III及局限。"
>}}

**一句话总结**：把两名参与者的同步视角与控制事件放进同一时空表达，复用视频模型已有的图像和文本接口。

**研究问题**：多视角交互数据稀缺，真实录像与各类游戏的动作格式不同，专用控制分支又可能破坏预训练视觉先验。

**核心方法**：CoWorld整理415视角小时数据，包含真实双人第一视角与多种游戏；统一时间轴记录参与者动作、共享事件和相机运动。模型把同步视图横向拼接，并把控制与相机轨迹序列化为带时间的文本。

**技术亮点**：明确区分模拟器真实控制与视觉推断动作；低置信相机运动被省略，不把缺失估计当作静止。原生条件通路降低跨域接口的改造成本。

**实验结果**：表III在同H3骨干、五来源共250测试对上，CoWorld跨视角一致性CVC为0.891，SolarWM为0.848；但光流角误差63.203高于SolarWM的60.415。视觉一致性改善不意味着每个运动指标都最优。

**应用场景/方向联系**：适合双人交互模拟、跨视角一致生成与多主体具身数据研究。

**研究价值与局限**：当前固定为两名参与者、横向双视图、有限时长离线片段；尚未解决任意数量Agent、动态进入退出和长时间实时交互。415视角小时也不能直接当作415小时独立事件。

### BasisFlow: Accelerating Flow Matching Model via Global Temporal-Basis Distillation

{{< paper-meta
  authors="Yunxiang Liu、Shuai Fu、Zicheng Duan、Yiping Ji、Chang Dong、Lishan Yang、Lin Xiu、Johan Verjans、Zhibin Liao"
  date="Mon, 7 Dec 2026 22:15:51 UTC"
  arxiv="2612.12152"
  arxivURL="https://arxiv.org/abs/2612.12152"
  fulltext="https://arxiv.org/html/2612.12152"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="Flow Matching、少步蒸馏"
  note="原文核验：第3—4节、表1/2及局限。"
>}}

**一句话总结**：用共享时间基和每条轨迹的系数描述教师流，让学生预测整段轨迹的参数。

**研究问题**：只学习一步捷径可能偏离教师实际轨迹，少步推理的质量与对齐难以兼顾。

**核心方法**：BasisFlow从教师速度减去初始速度，利用时间PCA提取跨样本共享的低秩基；初始速度和样本相关系数构成可积分的解析近似。学生逐步修正系数，以多区间方程损失和图像对抗监督共同训练。

**技术亮点**：低秩发生在时间维，保留完整潜变量维度；可以在任意时间重建状态，而不是把整个图像压成很少的标量。

**实验结果**：表1的4次求值SANA-1.6B学生在COCO真实图像FID为18.60，pi-Flow为19.58；以教师为参考的FID-T则为4.05，对比3.18，学生更接近真实数据分布不等于更接近教师。报告推理时间分别460和547毫秒。

**应用场景/方向联系**：适合研究生成轨迹压缩、蒸馏目标与少步推理的质量取舍。

**研究价值与局限**：论文对更多教师、视频/音频/3D的泛化尚未充分验证。表2显示仅方程监督或仅对抗监督均明显变差，方法仍依赖对抗训练；不能将它表述为纯解析、无需训练的快速求解器。

### HanToken: Compact Visuomotor Policies for Bimanual Dexterous Imitation

{{< paper-meta
  authors="Yanan Zhou、Zhaoyan Qian、Zihao Li、Weiming Zhi"
  date="Tue, 8 Dec 2026 06:37:04 UTC"
  arxiv="2612.12561"
  arxivURL="https://arxiv.org/abs/2612.12561"
  fulltext="https://arxiv.org/html/2612.12561"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="双手灵巧操作、动作表示"
  note="原文核验：第III—V节、表I及局限。"
>}}

**一句话总结**：让左右手不同关节的短运动片段共享预测读出，提高有限示范的利用率。

**研究问题**：双手几十个关节的动作难以从少量示范学习，但不同手指和时间段可能反复出现类似局部运动。

**核心方法**：HanToken先对左右手进行镜像与关节方向对齐，以手指身份和运动链深度表达对应关系。每个查询预测一个关节的短时间轨迹，共享嵌入与读出，同时结合视觉及机器人状态预测双臂和双手。

**技术亮点**：共享的是预测机制，不是强迫两手执行相同动作；查询仍能读取场景和两手状态，保留协作分工。动作解码器从头训练，视觉编码器使用冻结预训练特征。

**实验结果**：表I中DexJoCo平均成功率55.9%，Coordi-pi为51.3%；该实验每任务100条示范，报告两个训练种子中较好的结果。Bench2Dex为39.0%，Mora V0为35.5%，且不是每个子设置都领先。

**应用场景/方向联系**：适合低数据双手模仿、跨手型动作接口及紧凑视觉运动策略。

**研究价值与局限**：跨设计实验中的手型都在训练中出现，尚不能宣称泛化到任意未见手。短块消融同时改变查询数与输出共享，因果贡献未完全分离；瓶盖最终脱离等接触事件仅靠视觉仍难判断。

### ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation

{{< paper-meta
  authors="Max Yang、Wenhao He、Chenghua Lu、Yijiong Lin、David A. W. Barton、Nathan F. Lepora"
  date="Tue, 8 Dec 2026 09:00:07 UTC"
  arxiv="2612.12760"
  arxivURL="https://arxiv.org/abs/2612.12760"
  fulltext="https://arxiv.org/html/2612.12760"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="视触觉、手内操作、Sim-to-Real"
  note="原文核验：第III—VI节、表III。"
>}}

**一句话总结**：用视觉提供物体空间信息、触觉补足接触状态，在遮挡中维持手内重定向。

**研究问题**：指尖抓握不断变化，视觉会被手遮挡，单独依赖触觉又难以确定复杂物体的全局朝向。

**核心方法**：ViTacDex先用模拟器特权形状、姿态及接触信息训练教师，再蒸馏给只使用可部署传感信息的学生。学生结合部分点云、间歇姿态估计、触觉特征与本体感觉，并对延迟、噪声及遮挡随机化。

**技术亮点**：目标采用轴角旋转命令，部署加入遮挡感知姿态追踪和学习式触觉感知；这把不稳定抓握中的观测缺失纳入训练。

**实验结果**：表III的真机魔方实验中，视觉加触觉的CSA为2.81±0.9，仅视觉1.69±0.8，仅触觉1.63±1.4。CSA是每回合连续达到目标朝向的平均次数，不是成功率百分比；对应组合传感的TTT为20.0秒。

**应用场景/方向联系**：适合灵巧手遮挡鲁棒性、接触反馈和手内旋转策略。

**研究价值与局限**：细长、扁平物体仍受快速抓握变化与Sim-to-Real误差影响。当前主要解决旋转重定向，未证明任意6D位姿移动或复杂工具使用；触觉与追踪硬件也是部署条件。

### When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents

{{< paper-meta
  authors="Kejing Xia、Zhenbang Du、Shenglong Yao、Lucheng Fu、Hui Shen、Xutao Ma、Lixuan Wei、Mingzhe Li、Xiangchi Yuan、Dachuan Shi、Qirui Jin、B. Aditya Prakash、Wenke Lee、Renqian Luo"
  date="Mon, 7 Dec 2026 22:29:49 UTC"
  arxiv="2612.12163"
  arxivURL="https://arxiv.org/abs/2612.12163"
  fulltext="https://arxiv.org/html/2612.12163"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="电脑操作Agent、效率、强化学习"
  note="原文核验：第3—6节、表1—3与局限。"
>}}

**一句话总结**：学习哪些连续操作不需要新截图，并在确实需要反馈的位置重新观察。

**研究问题**：每次点击都调用模型成本高，但机械合并操作又可能在未知界面状态上盲目行动。

**核心方法**：BoundaryTrace从单步示范中追溯每个动作依赖的证据，合并有执行前依据的操作，并记录块结束原因。目标模型改写这些块后做SFT，再通过同时计费模型调用和工具派发的奖励进行RL。

**技术亮点**：奖励不仅鼓励少调用模型，也给每次工具派发计成本，避免用冗长动作序列换取表面上的调用减少；自改写消融检验监督风格对学习的影响。

**实验结果**：OSWorld中Qwen3.5-27B的严格成功率由48.20%升至55.03%，模型调用减少31.3%、论文计价口径下推理成本降低45.9%；工具派发次数基本不变。表3进一步显示过强成本惩罚会损害成功率。

**应用场景/方向联系**：适合GUI Agent训练、动作分块和观察成本优化。

**研究价值与局限**：主要只训练一个27B骨干，手机或可访问性树接口上的迁移未验证。闭环观察减少可能放大错误连续执行风险，因此节省截图不等于所有操作都适宜合并。

### OfficeRL: Training Office-Editing Agents via Verified Task Synthesis

{{< paper-meta
  authors="Mingxuan Li、Jingbo Zhou、Le Zhang、Dejing Dou、Hua Wu"
  date="Tue, 8 Dec 2026 16:15:42 UTC"
  arxiv="2612.13448"
  arxivURL="https://arxiv.org/abs/2612.13448"
  fulltext="https://arxiv.org/html/2612.13448"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="Office编辑Agent、可验证奖励"
  note="原文核验：第3—6节、表2/3。"
>}}

**一句话总结**：把文档编辑目标转为保存文件上的可执行检查，用合成任务训练跨Office应用Agent。

**研究问题**：文字、表格、幻灯片的操作效果不同，如何大规模生成能可靠判分的编辑任务？

**核心方法**：OfficeRL用675条OOXML规则表达预期修改，组合生成多目标任务；同一评分器认证初始文件不通过、目标文件通过，并在提交时进行规则与完整性检查。以此为奖励对Qwen3.5-9B做组相对RL。

**技术亮点**：验证落在保存后的文件，而不是只看Agent声称完成或中间代码执行成功。任务既要求修改，也约束文件完整性，支持研究跨应用编辑迁移。

**实验结果**：表2统一沙箱与Agent协议下，SpreadsheetBench Verified通过率从42.0%升至60.8%，PPT-Eval成功率从32.5%升至52.5%；WordEval从13.1%升至19.8%。这些增益分别是18.8、20.0、6.7个百分点。

**应用场景/方向联系**：适合生产力Agent、结构化文件操作和可验证任务合成研究。

**研究价值与局限**：规则主要验证编辑规范，不覆盖开放式内容与审美质量。训练仅一个9B模型、525项任务；Word组合任务仍弱。不同产品原始评测协议的分数不能直接与这套统一沙箱排名混比。

## 📊 今日研究趋势

**保留什么比全部保留更关键。** SAM 4D按可见证据保存形状，Plan2Stream保留有界的未来规划，CoWorld显式组织双视角；这些表示都给模型施加了可解释的结构，也限定了其适用任务。

**效率要放回具体测量条件。** 少步蒸馏需同时比较真实图像质量与教师对齐；流式生成要同时报告GPU数量、吞吐和首次等待；电脑Agent少观察也不意味着少执行工具操作。

**训练信号可以来自结构和可验证结果。** HanToken从关节重复运动提取共享监督，ViTacDex将特权状态蒸馏给可部署传感策略，OfficeRL把文件编辑规则变成奖励。三者都值得关注监督的覆盖边界。

## 🏆 最值得关注的 3 篇

1. **SAM 4D**：重点看可见性证据、热启动和partial forcing分别改善什么，以及仍未解决的位姿跳变。
2. **HanToken**：适合灵巧操作研究，关注短关节轨迹、跨手共享与有限示范利用率。
3. **OfficeRL**：适合自动化Agent研究，关注保存文件上的验证机制及跨应用迁移，而不只看单一榜单增益。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-10T06:01:34+08:00（Asia/Singapore）。
