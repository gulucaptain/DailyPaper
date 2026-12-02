---
title: "Math 每日速递 · 2026-11-24（补刊）"
date: 2026-12-02T10:40:14+08:00
description: "回溯补刊：精选 1 篇概率论与随机过程论文。"
categories: ["Math"]
tags: ["math.PR", "回溯补刊", "非马尔可夫过程", "分支过程"]
draft: false
showToc: true
tocopen: true
---

本期补录一篇年龄依赖分支过程论文：同一个体可在多个年龄生育，不同出生批次如何共享长期随机波动？文章从联合分布递推走向共同极限，并给出精确的矩条件。阅读时尤其需要保留“同一父母不同年龄生育数也独立”的模型限制。

> 本文于 2026 年 12 月 2 日补发，回溯 2026-11-24 公告批次；已核对以下论文的 v1 全文主要结果。

## 今日论文

### Joint Cohort Laws and Mixed Cumulants with Spectral Asymptotics for Growing Gaps in Finite-Age Branching Processes

{{< paper-meta
  authors="Mojtaba Moradi"
  source="arXiv 预印本"
  date="2026-11-23 · v1"
  arxiv="2611.30180"
  fulltext="https://arxiv.org/html/2611.30180v1"
  fulltextLabel="全文 v1"
  directions="分支过程"
>}}

**研究问题与背景。** 年龄依赖分支过程允许同一个体在不同年龄生育。不同出生批次因此共享祖先，批次之间的相关性不能由单个时刻的种群规模完整描述。本文建立联合生成函数、混合矩与累积量的递推，并研究有限生育年龄下的共同随机极限。

**核心模型与数学设定。** 时间取非负整数，初始为单个个体；{{< math >}}Z_n{{< /math >}} 表示第 n 时刻出生的个体数。个体在年龄 t 的子代数具有分布 {{< math >}}X(t){{< /math >}}。假设 2.1 要求整个“出生时间—个体—生育年龄”随机数组相互独立，特别是同一父母在不同年龄的生育数也独立；这比只要求不同个体独立更强。有限年龄情形中，超过 L 岁不再生育，均值伴随矩阵本原，Perron 根 {{< math >}}\lambda>1{{< /math >}}。

**主要定理或理论结果。** 定理 6.6 证明，对任意整数 {{< math >}}p\ge2{{< /math >}}，各年龄的子代数具有有限 p 阶矩、Perron 鞅在 {{< math >}}L^p{{< /math >}} 中收敛、以 {{< math >}}\lambda^{-n}{{< /math >}} 归一化的年龄状态向量在该空间中收敛，这三项等价。在这些条件下，以期望 {{< math >}}a_n=\mathbb E Z_n{{< /math >}} 归一化的出生批次满足

{{< math display="true" >}}Z_n/a_n\longrightarrow U\quad\text{in }L^p,\qquad \mathbb E U=1.{{< /math >}}

每个固定滞后批次也趋于同一个 U。这里既不能去掉本原与超临界条件，也不能把年龄间独立性替换为任意生命史依赖。定理 3.4、5.3、5.6 分别提供联合生成函数、混合阶乘矩及混合累积量递推。

**方法与证明思路。** 先对既往出生批次条件化，把不同年龄的生育贡献写成独立卷积，再将出生数分解为线性均值递推加鞅创新。有限年龄下，Perron 投影提取共同增长分量，创新项的矩估计控制归一化余项；生成函数的有限系数展开则把混合矩问题变成递推计算。

**与研究主线的关联。** 论文直接研究年龄依赖分支过程，给出了跨出生批次相关性的可计算描述与矩收敛判据。

**值得进一步研究的问题。** 本期提出：允许同一个体不同年龄的生育数相关后，哪些联合递推与必要充分矩条件还能保留？这需要重新处理本文独立数组假设所支持的乘积分解。

## 阅读建议

- Joint Cohort Laws and Mixed Cumulants with Spectral Asymptotics for Growing Gaps in Finite-Age Branching Processes：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
