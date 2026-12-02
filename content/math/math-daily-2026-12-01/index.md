---
title: "Math 每日速递 · 2026-12-01（补刊）"
date: 2026-12-02T10:40:14+08:00
description: "回溯补刊：精选 2 篇概率论与随机过程论文。"
categories: ["Math"]
tags: ["math.PR", "回溯补刊", "非马尔可夫过程", "分支过程"]
draft: false
showToc: true
tocopen: true
---

本期补录两篇带记忆随机动力学论文：随机飞行中记忆放在哪里，会决定超扩散还是次扩散；延迟噪声中哪些模态能被初始历史激发，则影响均方稳定性。两篇都提示，形式上的分数阶方程或特征根之外，展开余项和可达性等条件同样是结论的一部分。

> 本文于 2026 年 12 月 2 日补发，回溯 2026-12-01 公告批次；已核对以下论文的 v1 全文主要结果。

## 今日论文

### From non-Markovian random flights and non-local linear Boltzmann equations to anomalous diffusion

{{< paper-meta
  authors="Lorenzo Facciaroni"
  source="arXiv 预印本"
  date="2026-11-29 · v1"
  arxiv="2611.39589"
  fulltext="https://arxiv.org/html/2611.39589v1"
  fulltextLabel="全文 v1"
  directions="非马尔可夫过程"
>}}

**研究问题与背景。** 非指数飞行时间和随机时间变换都能引入记忆，但它们不必产生同一种异常扩散。本文区分持续飞行的半马尔可夫模型与经逆从属过程改变时钟的模型，讨论其非局部输运方程及宏观极限。

**核心模型与数学设定。** 位置和方向位于 {{< math >}}\mathbb R^d\times\mathcal S^{d-1}{{< /math >}}。第一类模型以固定速率 c 沿当前方向运动，用非指数等待时间决定转向；文中稳定情形取 Bernstein 函数 {{< math >}}\phi(s)=s^\alpha{{< /math >}}，{{< math >}}0<\alpha<1{{< /math >}}，方向按球面对称分布更新。第二类模型对经典输运过程施加逆从属时钟，改变实际运动与停滞的时间结构。

**主要定理或理论结果。** 第一类模型的弹道型极限过程已有前人构造；本文定理 2.6 在明确的 Hilbert 展开与余项控制假设下，识别其分布满足的分数阶物质导数方程。展开要求 {{< math >}}q_\varepsilon=q_0+\varepsilon^\alpha q_1+r_\varepsilon{{< /math >}}，其中余项为 {{< math >}}o(\varepsilon^\alpha){{< /math >}}，且经相应分数阶输运算子作用后为 o(1)。对原点初始分布，方程包含当前飞行尚未结束的贡献：

{{< math display="true" >}}\int_{\mathcal S^{d-1}}\left[(\partial_t+cv\cdot\nabla_x)^\alpha\rho(x,t)-\frac{t^{-\alpha}}{\Gamma(1-\alpha)}\delta_0(x-cvt)\right]\mu(dv)=0.{{< /math >}}

这是一项带展开假设的方程识别，不能写成对所有半马尔可夫模型无条件成立的极限定理。第二类模型在稳定时钟情形给出时间分数阶热方程的动力学推导；两种记忆机制分别对应超扩散与次扩散，而非同一方程的简单改名。

**方法与证明思路。** 用从属过程的 Bernstein 函数描述等待时间，再对输运半群实施算子函数演算。宏观方程通过展开及球面方向平均得到；等待时间的稳定吸引域判别则使用 Lévy 测度尾部的正则变化与 Tauberian 方法。

**与研究主线的关联。** 论文直接研究半马尔可夫随机飞行与非局部演化，强调记忆施加在“转向时刻”还是“整个运动时钟”上，会改变宏观输运机制。

**值得进一步研究的问题。** 本期提出：能否为定理 2.6 的展开及余项条件给出更直接、可检验的初始数据和核条件，并取得量化误差？这将把条件式方程识别推进为更完整的极限逼近理论。

---

### Mean-square stability of multidimensional stochastic differential equations with delayed diffusion

{{< paper-meta
  authors="John A. D. Appleby、Wilson Tai"
  source="arXiv 预印本"
  date="2026-11-30 · v1"
  arxiv="2611.41575"
  fulltext="https://arxiv.org/html/2611.41575v1"
  fulltextLabel="全文 v1"
  directions="非马尔可夫过程"
>}}

**研究问题与背景。** 带延迟噪声的多维线性系统，即使漂移稳定，二阶矩也未必衰减。本文用确定性 Volterra 方程研究二阶矩，并区分谱根存在与初始历史能否真正激发相应模态。

**核心模型与数学设定。** 对常数实矩阵 A、{{< math >}}\Sigma_1,\Sigma_2{{< /math >}}、固定延迟 {{< math >}}\tau>0{{< /math >}} 及一维 Brownian motion，考虑

{{< math display="true" >}}dX(t)=AX(t)\,dt+[\Sigma_1X(t)+\Sigma_2X(t-\tau)]\,dB(t).{{< /math >}}

初始历史是 {{< math >}}[-\tau,0]{{< /math >}} 上的连续向量函数。漂移即时、系数常数且只有一个离散延迟；结论不涵盖任意非线性或分布延迟方程。

**主要定理或理论结果。** 定理 4.3 在主导模态可达性条件下给出必要充分判据：对所有确定性初始历史均有 {{< math >}}\mathbb E\|X(t)\|^2\to0{{< /math >}}，当且仅当 A 为 Hurwitz 矩阵，且二阶矩所在的对称张量空间上的物理特征行列式在闭右半平面无零点。可达性要求潜在不稳定的主导模态能由允许的初始历史激发；当 {{< math >}}\Sigma_2{{< /math >}} 可逆时自动满足，不能在一般退化情形直接删去。

定理 3.4 还在反馈谱界高于即时张量生成元谱界时，给出主导多项式—指数展开。多项式次数由预解式的极点阶数决定，不应未经说明等同于某个标量行列式零点的代数重数。对独立于 Brownian motion、具有有限二阶范数的随机初始历史，推论 4.4 给出稳定方向的扩展。

**方法与证明思路。** 常数变易公式与 Itô 等距把随机方程转成二阶矩的确定性矩阵 Volterra 方程；显式 Laplace 变换连接延迟特征方程。限制到对称张量空间排除不对应二阶矩的方向，再通过预解式极点展开与初始历史的非抵消分析识别真正的主导项。

**与研究主线的关联。** 延迟扩散是直接的历史依赖随机动力学。本文说明稳定性分析既需要谱信息，也需要检查噪声与初始历史能否进入该谱模态。

**值得进一步研究的问题。** 本期提出：在延迟扩散矩阵退化时，能否把可达性条件转化为便于计算的矩阵秩条件，并扩展到多个离散延迟？

## 阅读建议

- From non-Markovian random flights and non-local linear Boltzmann equations to anomalous diffusion：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
- Mean-square stability of multidimensional stochastic differential equations with delayed diffusion：先对照模型假设阅读上文所列定理，再读证明中的关键约化。
