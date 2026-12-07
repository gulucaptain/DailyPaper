---
title: "AI每日精选 · 2026-12-08"
date: "2026-12-08T05:54:52+08:00"
draft: false
tags: ["ArXiv", "论文精选", "Agent", "机器人", "世界模型", "视频生成", "生成模型理论"]
categories: ["ArXiv 每日精选"]
description: "八篇精选：小型视频Agent、骨骼4D重建、外观路由、视觉动态动作学习、游戏长时记忆、双目操作、核生成流与经验复用。"
showToc: true
tocopen: true
arxiv_batch: "2026-12-07"
arxiv_counts: {"cs.CV": 326, "cs.RO": 110, "cs.AI": 339, "cs.LG": 371, "cs.GR": 9, "cs.MM": 5}
---

本期精选八篇，关注怎样把通用模型变成可控制、可复用的系统：小型视频Agent如何可靠取得证据，粗3D结构如何约束动画与视频，机器人是否必须生成未来图像才能理解动态？同时追踪游戏世界模型的长期记忆、双目几何特征、无需神经速度网络的生成流，以及编码Agent跨会话复用经验的收益与边界。

## 📄 论文精选

### VideoPkg: Bringing Code-as-Action to Small Video Agents

{{< paper-meta
  authors="Chengqi Duan、Zhekai Chen、Donglei Yu、Auden、Yueman Feng、Zirun Guo、Weiyang Jin、Ruichuan An、Binxiao Xu、Steve Yves、Xihui Liu"
  date="Thu, 3 Dec 2026 18:59:34 UTC"
  arxiv="2612.06392"
  arxivURL="https://arxiv.org/abs/2612.06392"
  fulltext="https://arxiv.org/html/2612.06392"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="视频理解、MLLM、工具调用"
  note="原文核验：第3—5节、表1—3及第6节。HF收录：2026-12-07；收录日期非首次提交日期。"
>}}

**一句话总结**：用可组合的视频处理 Python 包降低代码门槛，让2B模型既能调用工具，也能编写工具之外的计算。

**研究问题**：小模型执行视频 Agent 工作流时，常在剪辑、裁剪和文件管理上出错，还没取得证据就陷入修代码循环。单纯开放 Python 并不等于具备可靠的视频推理能力。

**核心方法**：VideoPkg 把片段注册、检索、局部观察和信息提取封装为辅助函数。CAVH 在隔离的 Python 进程与宿主感知服务之间建立接口，保留文件和片段状态；模型自行决定哪些图片或视频进入上下文。随后用答案正确且有证据支撑的教师轨迹做 SFT，再做强化学习。

**技术亮点**：包没有封死动作空间：Agent 可以继续写额外计算。失败调用及反馈也可留在训练上下文中，但屏蔽失败动作的监督损失，使模型学习恢复而不是模仿错误。

**实验结果**：表2控制动作空间比较中，2B各变体使用相同2000个问题和200步DAPO：Python+VideoPkg在LVBench为47.1，纯Python为34.6，结构化工具调用为40.9。表1完整训练模型的LVBench为50.7；两张表训练设置不同，不应混为同一次实验。

**应用场景/方向联系**：适合小型视频问答、长视频检索和需要视觉证据的深度研究 Agent，尤其适用于把重复工程操作做成稳定工具库。

**研究价值与局限**：感知服务仍在宿主GPU执行，不能把2B主模型理解为整套系统只需2B算力。工具交互增加平均处理时间，训练数据规模有限，开放问答评价与证据筛选也依赖模型判断。

### Ani4D: Animatable 4D Mesh Reconstruction from Monocular Video

{{< paper-meta
  authors="Angel Y. He、Andrea Vedaldi、Zeren Jiang"
  date="Thu, 3 Dec 2026 18:59:48 UTC"
  arxiv="2612.06393"
  arxivURL="https://arxiv.org/abs/2612.06393"
  fulltext="https://arxiv.org/html/2612.06393"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="3D/4D、动画重建"
  note="原文核验：第3节、表1与附录局限。"
>}}

**一句话总结**：把视频中的运动恢复为骨骼变换，生成更易编辑、较少拉伸的4D网格动画。

**研究问题**：逐顶点预测运动虽然灵活，却容易拉长刚性部件或粘连相邻结构；直接学习各种骨骼拓扑又受动画数据不足限制。

**核心方法**：Ani4D 从预训练的 rigged image-to-3D 模型出发，以首帧资产为锚点加入时间注意力，依次预测表面/骨骼体素、结构潜变量、关节身份和根节点运动。确定性读出在输入骨骼树上恢复关节变换，再以线性混合蒙皮生成动画。

**技术亮点**：静态资产先验提供几何和关节结构，运动学习只需适配时间变化；可选形状优化利用逐帧形状修正姿态。没有输入资产时，先从首帧生成网格并绑定骨骼，因此应区分已知资产与纯视频两种设置。

**实验结果**：表1在AniBench真实首帧网格/骨骼设置下，前馈Ani4D的CD-4D为0.0408，ActionMesh为0.0620；加形状优化后为0.0378。纯视频设置对应0.0764和0.0886，但Ani4D的FVD为819.9，仍落后于ActionMesh的768.0，并非所有指标全面领先。

**应用场景/方向联系**：适合可编辑资产重建、角色动画及动作重定向，骨骼输出比独立逐帧网格更容易进入现有制作流程。

**研究价值与局限**：AniBench只有50个留出动画、四个视角；骨骼树固定，不能自然表示多个独立物体、变长骨骼或心脏式非刚性形变。长视频按16帧窗口处理时仍会累积姿态与蒙皮误差。

### OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry

{{< paper-meta
  authors="Jiayi Wu、Zhimin Chen、Rui Zhao、Florian Schiffers、Xinjie Li、Zhenyu Liao、Yezhou Yang、Vimal Bhat"
  date="Fri, 4 Dec 2026 06:09:14 UTC"
  arxiv="2612.06925"
  arxivURL="https://arxiv.org/abs/2612.06925"
  fulltext="https://arxiv.org/html/2612.06925"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="可控视频生成、3D"
  note="原文核验：第3.3节、表2及局限。"
>}}

**一句话总结**：通过实例身份把未对齐的外观参考图直接绑定到粗3D控制，在同一视频模型中联合学习外观分配和生成。

**研究问题**：先把参考图变成对齐关键帧再生成视频，会限制创作自由，并让关键帧误差逐级传播；多个主体还需要稳定区分外观属于谁。

**核心方法**：OmniStage 分别编码表面法线、实例ID、前景参考和背景参考，用匹配ID建立实例对应。联合注意力在去噪全程保留这些条件；基于普通视频自动构造几何控制和参考配对，以原视频作为训练目标。

**技术亮点**：前景按实例路由，背景作为独立的全局条件；不同时间位置编码避免把参考图片强行当作输出视频帧。训练通过参考增强模拟创作时的未对齐情形，不要求真实3D标注。

**实验结果**：表2在HUMOTO的735个序列、所有方法共有的2175个物体实例上，物体运动误差ObjMC为18.9像素，DaS为43.6；掩码mIoU为0.529，对照0.217。误差统一在1280×720尺度计算，属于该基准的轨迹控制结果，不是物理正确率。

**应用场景/方向联系**：适合导演式视频制作：独立安排粗模型、动作和相机，再为不同实例指定外观。

**研究价值与局限**：碰撞、断裂、流体和复杂形变难以由粗控制表达；参考图较多时仍可能出现外观串扰。基线的条件接口和输出分辨率不完全一致，结果应按具体控制协议理解。

### Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning

{{< paper-meta
  authors="Jiangyong Huang、Yubin Hu、Mengya Liu、Song-Chun Zhu、Baoxiong Jia、Siyuan Huang、Nan Xue"
  date="Fri, 4 Dec 2026 08:51:25 UTC"
  arxiv="2612.07087"
  arxivURL="https://arxiv.org/abs/2612.07087"
  fulltext="https://arxiv.org/html/2612.07087"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="机器人、世界动作模型"
  note="原文核验：第3节、表1/3/4/5。HF收录：2026-12-07；收录日期非首次提交日期。"
>}}

**一句话总结**：直接预测视觉特征随真实时间的差值，为动作学习提供动态监督，而不必生成未来图像。

**研究问题**：视觉去噪学习的是噪声时间上的变化，并不直接等于机器人执行动作时环境如何变化；生成未来视频还会带来额外计算。

**核心方法**：VLD-WAM用冻结教师提取当前与未来特征，以两者之差作为训练目标。视觉分支前馈预测差值，动作分支保留Flow Matching；非对称注意力使动作读取干净视觉上下文，而视觉上下文不受带噪动作干扰。

**技术亮点**：视觉差值采用Smooth-L1与余弦方向联合监督；推理缓存视觉键值，只迭代更新动作token。未来图像只在训练中提供监督，推理不用未来教师特征，也不用动态预测头。

**实验结果**：表4在RoboCasa-GR1每任务100条示范下，加入相同腕部动作和教师观察的基线为64.8%，再加混合动态损失为68.2%，提高3.4个百分点。表1的大模型在1000条示范设置达到82.2%；表3 LIBERO-Plus为85.7%，仍低于NowWAM的87.7%。

**应用场景/方向联系**：适合希望保留世界动态辅助监督、又不愿承担视频生成成本的机器人策略学习。

**研究价值与局限**：论文四个主要基准均为仿真评估，Simpler-Env虽使用真实示范训练，也不等于真机验证。大模型并非在每个机器人上更好，特征差值也未必完整表示接触或因果状态。

### PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

{{< paper-meta
  authors="Minhyuk Hwang、Joonghyuk Shin、Jaesik Park"
  date="Fri, 4 Dec 2026 15:17:18 UTC"
  arxiv="2612.07628"
  arxivURL="https://arxiv.org/abs/2612.07628"
  fulltext="https://arxiv.org/html/2612.07628"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="世界模型、长时序记忆"
  note="原文核验：第3/5节、表1及局限。HF收录：2026-12-07；收录日期非首次提交日期。"
>}}

**一句话总结**：通过跨片段状态训练与成对自回放，分别教会视频世界模型记住历史事实和在事件发生时使用它。

**研究问题**：短片段训练看不到数分钟前的选择，而且需要回忆的帧很少；只喂真实历史还可能让模型学会续写已经开始的事件，却不会判断事件该不该开始。

**核心方法**：PokéWorld先短片段预训练，再让递归状态跨完整通关记录持续传递，并加强需要历史事实的时刻。最后用两段当前画面相似、但应有不同结果的历史做成对rollout训练，让模型从自己的生成帧继续。

**技术亮点**：状态读出辅助损失使用游戏程序状态标注，测试时只输入画面和按钮。评测区分控制、事实保持和依赖历史的剧情决策，避免把视觉流畅当作逻辑一致。

**实验结果**：表1在九个留出流程、三个种子上，同为GDN-2且训练数据与ticks匹配时，伙伴身份召回从30.8%升至91.3%，历史成对决策分数从0.9%升至85.9%。FVD仅从106.1降至100.8，说明视觉指标不足以反映逻辑收益。

**应用场景/方向联系**：适合研究长期记忆、状态保持和可交互世界模型的训练目标，尤其是当前画面不足以决定下一事件的情形。

**研究价值与局限**：只研究宝可梦绿宝石从开始到第一枚徽章；每个测试都先读录制历史再闭环生成，未评分无限制自由游玩。训练需要可读取程序状态的游戏，不能直接外推到无标注真实世界。

### StereoViT: Stereo Vision Transformer for Robust Robot Manipulation

{{< paper-meta
  authors="Dingxi Zhang、Alexey Gavryushin、Bernt Schiele、Marc Pollefeys、Haofei Xu"
  date="Fri, 4 Dec 2026 18:59:58 UTC"
  arxiv="2612.07985"
  arxivURL="https://arxiv.org/abs/2612.07985"
  fulltext="https://arxiv.org/html/2612.07985"
  fulltextLabel="论文全文"
  source="arxiv\u3001hf"
  directions="机器人、立体视觉、空间智能"
  note="原文核验：第3节、表4及第4.3.2节。HF收录：2026-12-07；收录日期非首次提交日期。"
>}}

**一句话总结**：把双目网络做成可复用的视觉特征骨干，同时服务视差预测和机器人策略。

**研究问题**：传统双目几何常在多轮代价体更新中逐步形成，其中间特征未必适合直接交给动作模型。增加第二张RGB图也不必然提高操作鲁棒性。

**核心方法**：StereoViT以深度预训练ViT编码左右图，再用局部、移位窗口和全局注意力融合；全局跨视角注意力沿极线限制匹配。视差由固定锚点上的概率期望读出，单次前馈完成；下游策略冻结骨干并使用双目特征。

**技术亮点**：其目标不只是给策略一个深度图，而是让几何先验进入可迁移表征。论文用统一策略、示范和训练设置，比较单目、双目、显式3D以及不同冻结特征。

**实验结果**：表4在RoboTwin 2.0六个任务、每任务50条干净示范下，StereoViT-M在域随机化Hard设置平均成功率35.7%，StereoPolicy为20.8%；Easy设置为79.7%和77.8%。每方法每设置共600次评估。论文还报告Franka真机六任务、每任务20次测试，但不据此宣称普遍真机泛化。

**应用场景/方向联系**：适合利用低成本被动双目传感器提升操作策略，尤其是背景、光照和物体实例变化时。

**研究价值与局限**：需要校正双目输入和相机标定，模型仍较大；真机使用每任务150条示范，测试规模有限。精细吸管插入仍有困难，整体成功率不能代替接触精度或安全性评估。

### Generative Flows via Lifted Gaussian Transport

{{< paper-meta
  authors="Luca Raffo、Leonardo V. Santoro、Victor M. Panaretos"
  date="Thu, 3 Dec 2026 22:07:49 UTC"
  arxiv="2612.06580"
  arxivURL="https://arxiv.org/abs/2612.06580"
  fulltext="https://arxiv.org/html/2612.06580"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="生成模型理论、最优传输"
  note="原文核验：第3—5节、表1。"
>}}

**一句话总结**：在核空间中使用闭式高斯最优传输，再投影回数据空间，构造不需神经速度网络的生成流。

**研究问题**：常见Flow Matching通过神经网络回归速度场，难以直接分辨数据表示、传输构造与正则化各自的作用。

**核心方法**：LGT将噪声与数据分布的核均值和协方差组成RKHS中的高斯提升，用Bures–Wasserstein路径得到仿射速度；再通过forward matching寻找数据空间中最接近该特征位移的方向，并逐步重算提升。

**技术亮点**：特征流未必位于特征映射形成的流形切空间，论文用lifting ratio度量投影能保留多少位移。实际算法使用Nyström近似、早停和岭/熵正则；精确动态的形式恒等式与岭正则版本的严格结果有不同适用边界。

**实验结果**：表1十类手写数字实验中，像素LGT的FD为8.5±0.5、选定检查点拟合时间38秒；U-Net Flow Matching为6.0±0.1、4674秒。潜空间LGT为6.5±1.0、25秒，该时间包含自编码器训练。实验在单张H100上进行，速度更快不等于生成质量全面更高。

**应用场景/方向联系**：适合研究生成流的几何、显式正则与泛化，也提供神经模型之外的对照方法。

**研究价值与局限**：实验集中在手写数字，尚不能推断复杂高分辨率生成能力；核矩阵成本与训练样本近复制需要控制。潜空间版本仍训练自编码器，“无需神经网络训练”只适用于其传输构造或纯核版本，不能笼统套到所有配置。

### Verified Experience and Shared Skills for Safe, Speedy, Self-Evolving Coding Agents

{{< paper-meta
  authors="Guangyuan Wang、Wei Deng、Langlin Wan、Yinling Zhang、Shilong Liu"
  date="Fri, 4 Dec 2026 13:23:52 UTC"
  arxiv="2612.07455"
  arxivURL="https://arxiv.org/abs/2612.07455"
  fulltext="https://arxiv.org/html/2612.07455"
  fulltextLabel="论文全文"
  source="arxiv"
  directions="Agent、自我改进、编码工具"
  note="原文核验：第3节、表3/4及第4.5节。"
>}}

**一句话总结**：把一次可观察的修复提炼为带适用条件的经验，经审核后跨会话复用，而不改变模型权重。

**研究问题**：编码 Agent 常在不同会话重复犯错，但直接保留日志又可能夹带偶然结论、敏感信息和不适用指令。

**核心方法**：S-Code记录同一检查从失败、编辑到通过的有界轨迹，蒸馏为短经验和适用条件；候选经批准才进入后续检索。共享Skill还需两名不同于发布者的评估者提供合格结果，经验作为不可信建议而非权限来源。

**技术亮点**：论文把经验生成、批准、检索与共享分开，比较从同一来源轨迹构建的普通摘要记忆，并用消融区分操作步骤和适用条件的作用。检查变绿只是修复信号，系统没有将其视为编辑因果有效性的证明。

**实验结果**：表4合并两个重复任务套件、每预算216个任务—记忆库配对后，24/48次模型调用预算下比无记忆提高10.6/12.0个百分点，Holm校正p值为0.033/0.025。相对摘要记忆的4.6/6.9个百分点增益则不显著，不能宣称已证实优于普通摘要。

**应用场景/方向联系**：适合团队编码助手、重复终端任务及需要可控经验积累的自动化系统。

**研究价值与局限**：收益集中于与来源过程接近的重复任务；公开基准使用适配子集，不能替代完整榜单结果。两名评估者和权限控制是工程机制，不是对经验安全或正确的形式保证。

## 📊 今日研究趋势

**结构与表示决定可控性。** 骨骼树、实例ID和双目特征分别为动画、视频和动作提供约束；它们同时引入边界，例如固定骨长或标定要求。VLD-WAM则说明，对动作有用的动态监督不必等同于视觉生成。

**记住事实与正确使用事实需要分开训练和评估。** PokéWorld对历史成对决策的提升，以及S-Code对适用条件的设计，都提醒我们不能只看记忆容量。VideoPkg进一步表明，可靠的工具接口也会改变小模型能学到的工作流。

**效率收益需要保留比较条件。** LGT的拟合速度与图像质量存在取舍，视觉去噪的消除不等于动作采样也消失；少调用工具、模型更小和整套系统更便宜并不是同一个指标。

## 🏆 最值得关注的 3 篇

1. **PokéWorld**：适合长时序世界模型研究，重点看状态保持与成对rollout训练如何分别解决“记得”和“会用”。
2. **Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning**：适合VLA/WAM研究，重点看同配置消融，而不只看跨系统成功率。
3. **Generative Flows via Lifted Gaussian Transport**：适合生成模型理论，关注核空间传输的投影误差与正则化，同时保留小规模实验的适用边界。

---

来源：arXiv 原文与 Hugging Face Daily Papers。已核验入选论文首次提交日期、方法、实验条件和局限；未独立复现实验。生成时间：2026-12-08T06:04:52+08:00（Asia/Singapore）。
