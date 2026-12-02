---
title: "Math 每日速递 · 2026-11-25（补刊）"
date: 2026-12-02T10:40:14+08:00
description: "回溯补刊：精选 1 篇概率论与随机过程论文。"
categories: ["Math"]
tags: ["math.PR", "回溯补刊", "非马尔可夫过程", "分支过程"]
draft: false
showToc: true
tocopen: true
---

本期补录一篇随机 Volterra 方程论文。记忆核进入积分之后，普通随机 Taylor 展开的坐标需要怎样改写？作者用两类 Volterra signature 组织迭代核积分，并给出有限阶展开及显式余项。阅读重点是核的可积性、系数正则性，以及有限阶恒等式与无穷级数收敛之间的区别。

> 本文于 2026 年 12 月 2 日补发，回溯 2026-11-25 公告批次；已核对以下论文的 v1 全文主要结果。

## 今日论文

### Stochastic Taylor expansions for Volterra equations and their geometry

{{< paper-meta
  authors="Christa Cuchiero、Paul Peter Hager、Julian Pachschwöll、Luca Pelizzari"
  source="arXiv 预印本"
  date="2026-11-24 · v1"
  arxiv="2611.33047"
  fulltext="https://arxiv.org/html/2611.33047v1"
  fulltextLabel="全文 v1"
  directions="非马尔可夫过程"
>}}

**研究问题与背景。** 对含记忆核的随机积分方程，普通 SDE 的迭代积分不能完整记录不同时间层之间的核依赖。本文构造几何与 Itô 两类 Volterra signature，使有限阶展开能够保留这些依赖关系。

**核心模型与数学设定。** 驱动使用双参数过程 {{< math >}}Z_t^\tau=\int_0^tK(\tau,u)\,dX_u{{< /math >}}，其中 X 为 Itô 过程。定理 3.5 所用类要求核满足

{{< math display="true" >}}\sup_{0\le\tau\le T}\int_0^\tau\|K(\tau,u)\|^2\,du<\infty,{{< /math >}}

且 X 的漂移与扩散系数满足式 (35) 对每个有限 {{< math >}}p\ge2{{< /math >}} 的一致矩条件。向量场取 {{< math >}}C_b^\infty{{< /math >}}，测试函数取 {{< math >}}C_b^{2N+2}{{< /math >}}。核可以奇异，但不是任意强度的奇异核。

**主要定理或理论结果。** 定理 3.5 将 Volterra 方程强解的测试函数写成：初值、至 N 阶的有限 signature 坐标线性组合，以及显式的 N+1 阶迭代积分余项。坐标同时编码驱动与二次变差，系数由向量场反复作用于测试函数得到。该有限阶等式本身不宣称 N 趋于无穷时级数自动收敛；期望级数的绝对收敛另需第 3 节后部的增长与可积性条件。论文还由这些展开提出匹配低阶期望 signature 的弱逼近方案。

**方法与证明思路。** 固定终端时间参数后，相关过程在积分时间方向上是半鞅，可以应用有限维 Itô 公式。每轮展开记录核应在哪个时间参数上取值，并将二次变差纳入增强字母表，递归得到有限阶公式与余项。shuffle 与 quasi-shuffle 恒等式组织坐标乘积。

**与研究主线的关联。** 这是非马尔可夫随机动力学的分析工具：记忆核通过双参数迭代积分保留下来，适合研究有记忆模型的弱逼近和路径泛函。

**值得进一步研究的问题。** 本期提出：对具体的弱奇异核，能否从显式余项得到同时依赖阶数、核奇异性及时间步长的实用误差界？数值实验的表现不能替代这样的统一理论估计。

## 阅读建议

- Stochastic Taylor expansions for Volterra equations and their geometry：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
