---
title: "Math 每日速递 · 2026-11-26（补刊）"
date: 2026-12-02T10:40:14+08:00
description: "回溯补刊：精选 2 篇概率论与随机过程论文。"
categories: ["Math"]
tags: ["math.PR", "回溯补刊", "非马尔可夫过程", "分支过程"]
draft: false
showToc: true
tocopen: true
---

本期补录两篇分支相关论文：一篇用历史依赖剪枝为非线性 Hawkes 过程建立谱系，另一篇比较随机环境分支随机游走的低偏差。共同问题是：当生育规则被抑制或环境改变时，原有增长机制会被怎样改写？前者关注事件计数的长期增长，后者区分固定环境与平均环境下的稀有事件代价。

> 本文于 2026 年 12 月 2 日补发，回溯 2026-11-26 公告批次；已核对以下论文的 v1 全文主要结果。

## 今日论文

### A branching construction for nonlinear Hawkes processes - Application to a case of infinite inhibition

{{< paper-meta
  authors="Manon Costa、Maxime Ligonnière"
  source="arXiv 预印本"
  date="2026-11-25 · v1"
  arxiv="2611.34589"
  fulltext="https://arxiv.org/html/2611.34589v1"
  fulltextLabel="全文 v1"
  directions="分支过程、非马尔可夫过程"
>}}

**研究问题与背景。** 线性 Hawkes 过程可以解释为带移民的独立簇。非线性抑制破坏这一独立簇表示，单纯知道事件集合被某个线性过程包含，也未必能继承父子谱系。本文通过依赖过去的树剪枝构造保留谱系的嵌入。

**核心模型与数学设定。** 从带移民的 Crump–Mode–Jagers 树出发，生育核 h 非负且局部可积，移民率非负。初始历史为局部有限点测度，并要求它在每个有限未来时间窗诱发的总生育强度具有有限期望。剪枝保留概率是年龄测度的可测函数，取值于 [0,1]；没有要求生育核的总积分小于一。

**主要定理或理论结果。** 定理 3.1 证明，剪枝后的出生时刻组成简单、局部有限点过程，其强度等于“保留概率乘以由保留个体产生的线性强度”；该过程的事件都是原 CMJ 过程的事件。第 3.2 节给出将带符号生育核及适当次线性连接函数的非线性 Hawkes 过程纳入该构造的方法。

对空初始历史、正移民率及每次事件后立即开始、长度为 {{< math >}}\varepsilon>0{{< /math >}} 的完全抑制期，命题 4.1 证明事件数 {{< math >}}N_t^1{{< /math >}} 线性量级增长：

{{< math display="true" >}}\frac{1}{\varepsilon+1/\mu}\le\liminf_{t\to\infty}\frac{N_t^1}{t}\le\limsup_{t\to\infty}\frac{N_t^1}{t}\le\frac1\varepsilon.{{< /math >}}

一般核下这里是上下界，不是统一的极限常数公式。对延迟启动的抑制，论文另列充分条件；不能把“立即抑制导致线性增长”直接推广到任意延迟。

**方法与证明思路。** 把剪枝理解为可遗传类型改变，沿谱系保留一个子群，再对其出生时刻计算条件强度。研究立即抑制时，通过等待移民的下比较与不应期之间最短间隔的上界控制事件计数；特定核再借助相应嵌入链分析。

**与研究主线的关联。** 该构造把分支过程的谱系工具与历史依赖点过程连接起来，直接涉及分支与非马尔可夫两条主线。

**值得进一步研究的问题。** 本期提出：能否利用这一保留谱系的耦合，建立非线性抑制 Hawkes 过程的定量混合或再生估计？这种推广仍需明确抑制机制与初始历史条件。

---

### Lower deviations for the maximum of a branching random walk in a random environment in time: quenched versus annealed

{{< paper-meta
  authors="Wanting Hou"
  source="arXiv 预印本"
  date="2026-11-25 · v1"
  arxiv="2611.34031"
  fulltext="https://arxiv.org/html/2611.34031v1"
  fulltextLabel="全文 v1"
  directions="分支过程"
>}}

**研究问题与背景。** 分支随机游走的最右粒子显著落后于典型速度，可以由“长时间只留一条谱系”造成；随机环境会改变这一策略的代价。本文比较固定典型环境的 quenched 概率与对环境取平均的 annealed 概率。

**核心模型与数学设定。** 子代分布按代数独立同分布地变化，每个粒子至少有一个子代，平均对数生育均值有限且严格为正。位移具有固定、非退化分布，并对所有实参数具有有限指数矩。研究最右位置 {{< math >}}M_n{{< /math >}} 低于 nx 的概率，其中 x 严格位于步长下端点与典型最大速度之间。

**主要定理或理论结果。** 记随机环境下恰有一个子代的概率为 {{< math >}}p_1(\xi){{< /math >}}。定理 2.4 以

{{< math display="true" >}}\rho_q=\mathbb E[-\log p_1(\xi)]{{< /math >}}

是否有限区分 quenched 的有限正指数衰减率与超指数衰减；有限时给出变分率函数。若以正概率出现不允许单子代的代际环境，且位移有有限下界，定理 2.5 进一步识别双指数衰减率。

对 annealed 概率，只要单子代以正概率可能出现，定理 2.6 与命题 2.7 给出指数量级；精确变分率公式则另要求生育均值不随环境改变且子代二阶矩一致有界，此时对应代价是 {{< math >}}\rho_a=-\log\mathbb E[p_1(\xi)]{{< /math >}}。因此混合环境下可能同时出现 quenched 双指数与 annealed 单指数，而不能无条件把后者的精确率也写成已知。

**方法与证明思路。** 下界构造一段单谱系时期，让它发生不典型的向左位移，再接入通常增长阶段；上界结合种群增长、位移大偏差与环境的遍历性质。双指数区间由强制分支所产生的大量后代共同承担低偏差代价。annealed 分析还需计入选到有利环境的成本。

**与研究主线的关联。** 论文直接处理时间随机环境中的分支随机游走，说明环境平均能够改变稀有事件的衰减层级。

**值得进一步研究的问题。** 作者在第 8 节指出，随机生育均值可能进一步降低 annealed 率。由此值得研究：能否把环境选择与位移策略放进统一变分问题，并放宽当前一致二阶矩条件？

## 阅读建议

- A branching construction for nonlinear Hawkes processes - Application to a case of infinite inhibition：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
- Lower deviations for the maximum of a branching random walk in a random environment in time: quenched versus annealed：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
