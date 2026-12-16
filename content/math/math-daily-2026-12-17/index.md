---
title: "Math 每日速递 · 2026-12-17"
date: 2026-12-17T03:54:11+08:00
description: "本期精选 3 篇，讨论分数噪声方程的大偏差、Hawkes 系统的耦合误差与随机 Hurst 指数下的持续概率。"
categories: ["Math"]
tags: ["math.PR", "非马尔可夫过程", "分数布朗运动", "大偏差", "Hawkes 过程", "持续概率"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，关注**带记忆系统中的概率估计**。当噪声逐渐减弱，一条罕见轨道需要多大的控制代价？当粒子随自身强度切换类别，独立近似能否跟上整段类别历史？当每次实验都重新抽取 Hurst 指数，扩大观测区域与降低障碍高度又会怎样改变持续概率？

## 今日论文

### Large Deviations for Fractional SDEs in the Matsuda--Mayorcas Regime

{{< paper-meta authors="Peter K. Friz, Ryoji Takano" source="arXiv 预印本" date="2026-12-15 · v1" arxiv="2612.24535" fulltext="https://arxiv.org/html/2612.24535v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、大偏差" >}}

**研究问题与背景**　经典的路径大偏差证明常把噪声路径映到解路径，再应用收缩原理。若扩散系数的光滑性只够保证概率意义下的适定性，确定性控制方程甚至可能有多个解，怎样给每条候选轨道定价？

**核心模型与数学设定**　在 {{< math >}}[0,1]{{< /math >}} 上从固定的 {{< math >}}X_0\in\mathbb R^n{{< /math >}} 出发，由 {{< math >}}d{{< /math >}} 维分数布朗运动驱动

{{< math display="block" >}}
dX_t^\varepsilon=\varepsilon\sigma(X_t^\varepsilon)\,dB_t^H .
{{< /math >}}

设 {{< math >}}\sigma\in C_b^\gamma(\mathbb R^n;\mathbb R^{n\times d}){{< /math >}}，且对所有状态有 {{< math >}}\sigma\sigma^\top\geq\ell I_n{{< /math >}}，其中 {{< math >}}\ell>0{{< /math >}}。取 {{< math >}}p>1/H{{< /math >}}。两种积分对应不同的正则性要求。

- Young 情形为 {{< math >}}1/2<H<1,\ \gamma>1/(2H){{< /math >}}。
- 粗糙路径情形为 {{< math >}}1/3<H<1/2,\ \gamma>(1-H)/H{{< /math >}}。

**主要定理**　定理 2.1 和 2.2 分别在上述区间证明，解的分布在固定起点的连续路径空间上一致拓扑下满足速度为 {{< math >}}\varepsilon^{-2}{{< /math >}} 的大偏差原理。良速率函数可统一写成

{{< math display="block" >}}
J(x)=\inf\left\{\frac12\|h\|_{\mathcal H_H}^2:
h\in\mathcal H_H,\quad x=X_0+\int_0^\cdot\sigma(x_s)\,dh_s\right\}.
{{< /math >}}

这里 {{< math >}}\mathcal H_H{{< /math >}} 是噪声的 Cameron–Martin 空间。给定轨道后，在所有能实现它的控制中取能量下确界。即使原方程使用粗糙积分，速率函数中的控制积分仍可按 Young 意义理解。

**方法与证明思路**　作者把问题转为拉普拉斯原理。通过高斯变分表示引入控制，证明受控路径的紧性并识别极限，再分别估计变分问题的上下界。这样可以直接处理控制和轨道之间的关系。

**与研究主线的关联**　分数噪声的时间相关性进入控制空间的范数。即使两个控制的终点相同，整条控制路径的能量也可能不同。

**值得进一步研究的问题**　本期提问，若一致椭圆性只在一条目标轨道附近成立，能否先得到该轨道小邻域内的大偏差下界？

---

### Mean-field limits and fluctuations for nonlinear Hawkes systems with intensity-dependent class switching

{{< paper-meta authors="Linyu Bai, Yujie Ma, Qingshan Yang" source="arXiv 预印本" date="2026-12-15 · v1" arxiv="2612.24447" fulltext="https://arxiv.org/html/2612.24447v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、Hawkes 过程" >}}

**研究问题与背景**　一个事件可能改变个体今后的跳转强度，强度又影响个体切换类别的速率。一次类别错配还会改变以后事件的权重。这样的反馈会使平均场近似在多长的时间里保持准确？

**核心模型与数学设定**　每个个体有计数过程 {{< math >}}Z_i^{(N)}{{< /math >}} 和有限类别过程 {{< math >}}Y_i{{< /math >}}。历史事件按记忆核和事件发生前双方的类别加权，以 {{< math >}}1/N{{< /math >}} 缩放。按假设 2.4–2.6，基线连续且一致有界，权重矩阵各项有限，{{< math >}}h\in C^1,\ h(0)=0{{< /math >}}。激活函数及其导数均为 Lipschitz，激活函数非负，线性恒等情形则要求基线、权重和核都非负。非负的类别转移率及其一阶导数也满足 Lipschitz 条件。

**主要定理**　定理 2.9 给出自洽极限。采用定义 3.1 的耦合，用横线标记极限过程。定理 3.2 对每个固定 {{< math >}}T>0{{< /math >}} 给出

{{< math display="block" >}}
\frac1N\sum_{i=1}^N\mathbb E\sup_{t\le T}|Z_i^{(N)}(t)-\bar Z_i(t)|\le\frac{C_T}{\sqrt N},
{{< /math >}}

{{< math display="block" >}}
\frac1N\sum_{i=1}^N\mathbb P\{\exists t\in[0,T]:Y_i(t)\ne\bar Y_i(t)\}\le\frac{C_T}{\sqrt N}.
{{< /math >}}

第二个估计把中途错开又重新一致的情形也计入误差。常数可以依赖观察时长，因此不能直接把这个界延伸到无限时间。

**方法与证明思路**　给有限系统中的每个个体和对应的极限副本配上相同的初始类别、事件驱动和类别跳转驱动。共享泊松随机测度后，两个副本发生不同跳跃的机会由各自速率之差控制。分离经验平均的波动后，再联立估计计数偏差与类别错配。

**与研究主线的关联**　历史权重记录事件发生时的类别。即便两个个体当前同类，过去的类别轨迹仍会影响未来强度。整段类别路径的错配概率因而有直接的模型意义。

**值得进一步研究的问题**　本期提问，若核可积且激励足够弱，能否对固定宽度的滑动时间窗给出与起始时刻无关的误差界？

---

### Persistence Probabilities of a Lévy Fractional Brownian Field with Random Hurst Exponent

{{< paper-meta authors="Frank Aurzada, Sabine Müller" source="arXiv 预印本" date="2026-12-15 · v1" arxiv="2612.24077" fulltext="https://arxiv.org/html/2612.24077v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、持续概率" >}}

**研究问题与背景**　对于固定 Hurst 指数，场的自相似性可以把大区域上的固定障碍转化为单位区域上的小障碍。若指数也随机，这个换算中的缩放因子便随样本改变。

**核心模型与数学设定**　先抽取 {{< math >}}\mathcal H\in(0,1){{< /math >}}，再按给定指数生成定义在 {{< math >}}\mathbb R^d{{< /math >}} 上的 Lévy 分数布朗场。记 {{< math >}}H_0=\operatorname{ess\,sup}\mathcal H{{< /math >}}。这里考察整个对称立方体上场的最大值不超过正障碍的概率。

**主要定理**　推论 1.2 和 1.3 分别给出对随机指数平均后的两个渐近式。

{{< math display="block" >}}
\mathbb P\!\left(\max_{t\in[-T,T]^d} B_t^{\mathcal H}\le1\right)
=T^{-d+o(1)},\qquad T\to\infty .
{{< /math >}}

{{< math display="block" >}}
\mathbb P\!\left(\max_{t\in[-1,1]^d} B_t^{\mathcal H}\le\varepsilon\right)
=\varepsilon^{d/H_0+o(1)},\qquad \varepsilon\downarrow0 .
{{< /math >}}

第一个指数只看维数，第二个还取决于混合分布的本质上确界。两个公式描述对数尺度上的衰减，没有给出等价式的常数。

**方法与证明思路**　定理 1.1 的上界在整个 {{< math >}}(0,1){{< /math >}} 上一致，下界在任意内部紧区间上一致。对大区域问题，只要找一个有正概率的紧区间即可取得下界。对小障碍问题，固定 {{< math >}}H{{< /math >}} 后对应的区域尺度为 {{< math >}}\varepsilon^{-1/H}{{< /math >}}，因此要利用靠近 {{< math >}}H_0{{< /math >}} 的指数取值。

**与研究主线的关联**　在一维情形，这个事件约束整段分数布朗路径。随机化相关结构后，持续概率对混合分布是否敏感，取决于改变的是区域还是障碍。

**值得进一步研究的问题**　本期提问，若已知指数分布在上端点附近的质量衰减速度，能否进一步识别小障碍概率的对数修正？

## 本期观察

三篇论文各自控制了一类完整路径上的事件。大偏差原理给出偏离轨道的代价，Hawkes 耦合追踪有限观察窗内的任意一次错配，持续概率则要求整个区域上都不越界。阅读这些结论时，需要先确定哪些参数固定，哪些估计能一致成立。

## 阅读建议

1. 对读第一篇定理 2.1、2.2，比较积分解释和系数正则性。
2. 从第二篇定义 3.1 读到定理 3.2，留意共享随机驱动如何控制类别错配。
3. 用第三篇定理 1.1 推导两个推论，观察自相似换算在哪一步引入随机指数。
