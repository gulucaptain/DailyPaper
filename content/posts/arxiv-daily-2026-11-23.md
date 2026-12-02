---
title: "AI每日精选 · 2026-11-23"
date: "2026-12-02T10:58:39+08:00"
draft: false
tags: ["ArXiv", "论文精选", "历史补遗", "多模态", "Agent"]
categories: ["ArXiv 每日精选"]
description: "2026-11-23历史补遗：五篇经过原文核验的AI研究，覆盖多个方向。"
showToc: true
tocopen: true
historical_supplement: true
coverage_date: "2026-11-23"
arxiv_daily_counts_status: "unrecoverable; historical supplement authorized"
arxiv_archive_month: "2026-11"
---

本期补选五篇，关注世界模型的碰撞约束、双目空间推理、未来信息蒸馏、机器人失败诊断和长期记忆。它们都试图把模糊的“理解”变成可以检查的中间量：几何、未来对比、局部动作意图或可检索状态。重点观察这些中间量是否真正改善决策，以及引入了什么额外假设。

> 历史补遗：本期于2026年12月02日补发。按论文首次提交记录和 Hugging Face 历史日榜核验；原始日公告及六分类日计数无法完整恢复，不将这些论文统称为当日新发表。

## 📄 论文精选

### Non-penetrating World Models

{{< paper-meta
  authors="Yuhang Dai、Yinwei Wu、Ziyue Lin、Han Ji、Xingyi Yang"
  date="Fri, 20 Nov 2026 18:44:57 UTC"
  arxiv="2611.27963"
  arxivURL="https://arxiv.org/abs/2611.27963"
  fulltext="https://arxiv.org/html/2611.27963"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="世界模型与物理推理"
  note="历史补遗；HF日榜：2026-11-23；原文核验：第3节、表3—5。"
>}}

**一句话总结：** 读取冻结世界模型的内部特征，在执行前修正可能穿墙的指令。

**研究问题：** 开放环视频生成会让相机穿过障碍，或把障碍直接生成消失。

**核心方法：** NoPeWorld 从 DiT 特征预测碰撞相关信息，将不安全命令投影为允许的停止或沿墙滑动，无需重训整个生成器。

**技术亮点：** 同时评估碰撞检测与闭环运动，区分“避免穿透”和“停在原地”的差别。

**实验结果：** 六个生成器的碰撞模式平均违规率从74%降至16%。但在本来就会后退的 WorldPlay2 上，减少违规也会损失部分滑动能力。

**应用场景/方向联系：** 适合交互世界模型、几何约束与物理一致性研究。

**研究价值与局限：** 不能把较少穿透视为完整物理模拟；可通行性判断会误拦安全输入，不同控制接口的收益也不同。

### StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning

{{< paper-meta
  authors="Chi Yan、Guoyang Zhao、Wentao Yuan、Yixiao Ge、Yanning Zhou、Dan Xu"
  date="Fri, 20 Nov 2026 17:52:02 UTC"
  arxiv="2611.27915"
  arxivURL="https://arxiv.org/abs/2611.27915"
  fulltext="https://arxiv.org/html/2611.27915"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="多模态与空间智能"
  note="历史补遗；HF日榜：2026-11-23；原文核验：第3节、表1。"
>}}

**一句话总结：** 用双目对应与视差监督，强化 VLM 的度量空间理解。

**研究问题：** 直接回归深度容易学习场景偏差，双目几何能否改善域外尺度估计？

**核心方法：** StereoVLM 按对应点、视差、带标定的深度和语义空间推理构建分层训练任务。

**技术亮点：** 把可验证的几何关系放在推理链底层，并通过破坏双目关系的干预检查模型是否真正使用两幅图像。

**实验结果：** 相同 Qwen3-VL-2B 初始化和234K双目图训练下，OOD 深度 δ1：视差监督74.92，直接双目深度监督45.89。

**应用场景/方向联系：** 适合空间问答、VLM 几何 grounding 和机器人感知。

**研究价值与局限：** 依赖校准与同步双目输入；受控基准上的进步不能直接外推到任意相机或真实动态场景。

### Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation

{{< paper-meta
  authors="Jingchen Sun、Jiaxing Zhang、Qingqiao Hu、Dingqiang Ye、Yuqi Jia、Yijun Liang、Di Fu、Yunjie Tian、Dongdi Zhao、Changyou Chen"
  date="Fri, 20 Nov 2026 01:08:12 UTC"
  arxiv="2611.26954"
  arxivURL="https://arxiv.org/abs/2611.26954"
  fulltext="https://arxiv.org/html/2611.26954"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="多模态与预测学习"
  note="历史补遗；HF日榜：2026-11-23；原文核验：第3节、表1。"
>}}

**一句话总结：** 训练时让教师看未来，推理时让学生仅凭过去预测。

**研究问题：** 如何从视频本身获得预测监督，而不额外标注答案和思维链？

**核心方法：** Future-OPSD 用真实后续片段与随机参考未来作对比，训练只接收过去帧和问题的学生；教师利用未来信息评价学生响应。

**技术亮点：** 将训练期特权信息转化为蒸馏信号，避免把未来片段泄漏到测试输入。

**实验结果：** Qwen3-VL-8B 的 TwiFF-Bench 平均分从53.6升到67.8；一般视频理解平均分从56.0到57.5，表1同时给出其他蒸馏对照。

**应用场景/方向联系：** 连接视频预测、无标注学习和多模态推理。

**研究价值与局限：** 教师评分及未来对比目标仍是代理信号，预测有用性不等于真实因果理解；结论依赖视频数据分布。

### AgentRoboCritic: Understanding the Capability of Frontier Agents on Direct Robot Control

{{< paper-meta
  authors="Yiyang Du、Yuxuan Kuang、Qitao Zhao、Yixuan Wang、Zhanqiu Guo、Yi Xu、Xin Li、Wenbin He、Liu Ren、Chenyan Xiong"
  date="Thu, 19 Nov 2026 18:57:25 UTC"
  arxiv="2611.26613"
  arxivURL="https://arxiv.org/abs/2611.26613"
  fulltext="https://arxiv.org/html/2611.26613"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="机器人与Agent评测"
  note="历史补遗；HF日榜：2026-11-23；原文核验：第3节、表1。"
>}}

**一句话总结：** 结合动作意图与实际结果，定位直接控机器人的 Agent 为何失败。

**研究问题：** 仅看全局目标或末帧，很难区分一次动作是失败、过渡步骤还是正确试探。

**核心方法：** AgentRoboCritic 以局部意图为条件，判断动作结果并归因失败模式，在多机器人任务中生成细粒度诊断。

**技术亮点：** 评价对象从整条轨迹下沉到动作，并用人工标注检查自动 critic 的可靠性。

**实验结果：** 400个人工标注动作的表1中，GPT-6 Astra critic 总体准确率71.25%；移除局部意图后为24.50%，显示意图信息的重要性。

**应用场景/方向联系：** 适合机器人 Agent 的调试、奖励设计与失败数据整理。

**研究价值与局限：** critic 仍会出错，自动标签不能当作真实物理状态；其判断质量也不等于执行策略本身的能力。

### MemOnce: A Scalable Memory Architecture for Large Language Models

{{< paper-meta
  authors="Chang Nie、Chaoyou Fu、Songlin Liu、Yiqing Hu、Caifeng Shan"
  date="Fri, 20 Nov 2026 18:51:29 UTC"
  arxiv="2611.27973"
  arxivURL="https://arxiv.org/abs/2611.27973"
  fulltext="https://arxiv.org/html/2611.27973"
  fulltextLabel="论文全文"
  source="arXiv / Hugging Face Daily Papers"
  directions="Agent与长上下文"
  note="历史补遗；HF日榜：2026-11-23；原文核验：第3节、表1及局限节。"
>}}

**一句话总结：** 只保存一份全局记忆，再按需重建各层 KV。

**研究问题：** 长上下文 KV 缓存随层数和长度膨胀，检索又可能在各层重复消耗计算。

**核心方法：** MemOnce 将最终层状态压缩为共享记忆，解码器重建层相关缓存；稀疏检索索引可跨层复用。

**技术亮点：** 同时压缩层维度与序列维度，把长期存储和当前活动缓存分开。

**实验结果：** 作者在百万 token 设置报告缓存压缩1313倍、prefill加速6.9倍；这些结果对应其指定模型与缓存比较口径。

**应用场景/方向联系：** 适合长期记忆 Agent、长文档处理和推理系统研究。

**研究价值与局限：** 外部记忆库仍会增长，不能称总存储恒定；从零预训练仅验证到1B，复杂编码及多步工具任务尚待充分验证。

## 📊 今日研究趋势

显式中间监督值得重视：视差、未来信息和局部意图均提供了比最终答案更具体的训练或诊断信号。

可部署性仍受边界制约：碰撞修正可能牺牲运动自由度，缓存压缩则不能消除外部记忆增长。

## 🏆 最值得关注的 3 篇

1. **[Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation](https://arxiv.org/abs/2611.26954)**：训练时让教师看未来，推理时让学生仅凭过去预测。
2. **[Non-penetrating World Models](https://arxiv.org/abs/2611.27963)**：读取冻结世界模型的内部特征，在执行前修正可能穿墙的指令。
3. **[StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning](https://arxiv.org/abs/2611.27915)**：用双目对应与视差监督，强化 VLM 的度量空间理解。

---

来源：arXiv论文原文与Hugging Face历史日榜。已核验首次提交记录、方法及主要实验；文中限制结合作者说明与本期解读。生成时间：2026-12-02 11:08（Asia/Singapore）。
