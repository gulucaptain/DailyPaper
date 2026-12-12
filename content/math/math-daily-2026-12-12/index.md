---
title: "Math 每日速递 · 2026-12-12"
date: 2026-12-12T21:10:44+08:00
description: "本期精选 3 篇，比较超布朗运动的路径非唯一性、分数噪声下的弱逼近和快慢系统的强平均。"
categories: ["Math"]
tags: ["math.PR", "分支过程", "非马尔可夫过程", "分数布朗运动", "强平均原理"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，围绕**怎样比较两条随机路径**展开。给定相同的初值和噪声，两份超布朗运动密度能否分开？把带记忆的方程离散化，能以多快的速度逼近整条轨道的分布？如果进一步在同一噪声下比较快慢系统和平均方程，又能控制多强的路径误差？三篇论文分别给出了反例、弱误差界和强误差界。

## 今日论文

### Pathwise nonuniqueness among nonnegative solutions to the density SPDE of super-Brownian motion

{{< paper-meta authors="Pei-Sen Li, Zhenyao Sun" source="arXiv 预印本" date="2026-12-10 · v1" arxiv="2612.17220" fulltext="https://arxiv.org/html/2612.17220v1" fulltextLabel="全文 v1" directions="分支过程" >}}

**研究问题与背景**　一维超布朗运动描述连续质量的空间分支。Laplace 对偶性确定了非负密度解的分布，但固定驱动噪声后，解是否也随之确定？

**核心模型与数学设定**　在实线上考虑时空高斯白噪声驱动的密度方程，初值取帐篷函数。

{{< math display="block" >}}
\partial_t u=\tfrac12\partial_{xx}u+\sqrt{u}\,\dot W,\qquad u_0(x)=(1-|x|)^+ .
{{< /math >}}

**主要定理**　定理 1.2 构造了同一滤过概率空间上由同一份白噪声驱动的两个非负解。式 (1.3) 给出了可直接检验的分离标准。

{{< math display="block" >}}
\mathbb E\int_1^3\int_{-3}^3 |u_t^1(x)-u_t^2(x)|^2\,dx\,dt>0 .
{{< /math >}}

因此两解有正概率在这个时空窗口内不同。结论针对上述初值，不能推广到所有初值。例如零初值的非负解只能恒为零。

**方法与证明思路**　作者耦合两份正则化方程，在选定的短时间段加入带独立随机符号的对称局部漂移。关键是保持各自的边缘分布，并证明后续扰动和取极限不会抹去已经产生的差异。

**与研究主线的关联**　平方根噪声反映分支质量的波动。要求解始终非负，使得从零出发构造有符号解的策略在这里失效。

**值得进一步研究的问题**　本期提问，若将帐篷初值的边缘光滑化，式 (1.3) 的正下界能否对光滑化尺度一致成立？

---

### Weak approximation rates for SDEs driven by fractional Brownian motion with bounded drift

{{< paper-meta authors="Oleg Butkovsky, Chengcheng Ling, Giacomo Lucertini" source="arXiv 预印本" date="2026-12-10 · v1" arxiv="2612.16249" fulltext="https://arxiv.org/html/2612.16249v1" fulltextLabel="全文 v1" directions="非马尔可夫过程" >}}

**研究问题与背景**　当漂移仅可测时，两条靠近的路径可能产生相差很大的漂移值。怎样给冻结漂移的 Euler–Maruyama 格式估计误差？

**核心模型与数学设定**　在 {{< math >}}[0,1]{{< /math >}} 上从确定的 {{< math >}}x_0\in\mathbb R^d{{< /math >}} 出发，漂移有界可测，加性噪声为分数布朗运动。离散方程在每个网格区间使用左端点的状态。

{{< math display="block" >}}
X_t=x_0+\int_0^t b(X_s)\,ds+B_t^H,\qquad k_n(s)=\lfloor ns\rfloor/n .
{{< /math >}}

**主要定理**　当 {{< math >}}1/2<H<(1+\sqrt5)/4{{< /math >}} 时，定理 2.1 给出弱唯一性。定理 2.3 对用 {{< math >}}b(X^n_{k_n(s)}){{< /math >}} 替代漂移的近似给出

{{< math display="block" >}}
\mathbb W(\mathcal L(X^n),\mathcal L(X))\le C n^{-(2H+1-4H^2)/4}.
{{< /math >}}

这里的运输代价是 {{< math >}}\min(1,\|x-y\|_\infty){{< /math >}}。指数在上端点降为零，因而这个界没有给出端点处的正阶速率。

**方法与证明思路**　广义耦合允许先改变一份过程的动力学以拉近轨道，再估计改变动力学付出的分布代价。对所有耦合取下确界后，这两项共同控制弱误差。

**与研究主线的关联**　分数布朗运动的增量相关，当前状态无法概括噪声历史。以整个路径的分布为比较对象，能够同时考察不同时刻的依赖。

**值得进一步研究的问题**　本期提问，若只测试有限个时刻的光滑函数，能否在上述上端点得到正阶速率？

---

### Numerical approximation of slow-fast SDEs driven by fractional Brownian motion and standard Brownian motion

{{< paper-meta authors="Jie He, Wei Mao, Xiaobin Sun, Yingchao Xie" source="arXiv 预印本" date="2026-12-10 · v1" arxiv="2612.16074" fulltext="https://arxiv.org/html/2612.16074v1" fulltextLabel="全文 v1" directions="非马尔可夫过程" >}}

**研究问题与背景**　慢变量受乘性分数噪声驱动，快变量由标准布朗运动驱动。用快过程的平衡平均替代慢漂移，会给慢轨道带来多大的偏差？

**核心模型与数学设定**　取 {{< math >}}H>1/2{{< /math >}}，快漂移与扩散分别按 {{< math >}}\varepsilon^{-1},\varepsilon^{-1/2}{{< /math >}} 缩放。冻结慢变量 {{< math >}}x{{< /math >}} 后，以快过程不变分布定义 {{< math >}}\bar b(x)=\int b(x,y)\,\mu^x(dy){{< /math >}}。按假设 2.1–2.2，系数 {{< math >}}b,f,g\in C_b^{1,1}{{< /math >}}，慢扩散有界且属于 {{< math >}}C_b^1{{< /math >}}，其梯度的 Hölder 指数满足 {{< math >}}2(1-H)<\eta\le1{{< /math >}}。快方程满足式 (2.1) 的均方耗散条件，{{< math >}}f(x,0){{< /math >}} 一致有界，扩散协方差一致有界且一致椭圆。

**主要定理**　对任意确定初值、{{< math >}}T>0,q\ge1,0<\rho<1/2{{< /math >}}，定理 2.5 给出

{{< math display="block" >}}
\mathbb E\|x^\varepsilon-\bar x\|_{\rho,T}^q\le C\varepsilon^{q/2},\qquad 0<\varepsilon\le1 .
{{< /math >}}

范数是上确界范数与 {{< math >}}\rho{{< /math >}} 阶 Hölder 半范数之和。取 {{< math >}}q{{< /math >}} 次根得到半阶平均误差。该速率只描述连续系统的平均化，数值求解还需计入宏观和微观步长。

**方法与证明思路**　作者针对冻结快过程求解 Poisson 方程，把中心化漂移的时间积分转化为可估计的波动项，再将估计传递到慢变量的路径增量。

**与研究主线的关联**　快过程的耗散性提供遗忘初值的机制，而慢变量保留分数噪声的记忆。强平均估计说明在保留同一份慢噪声时，替换快变量仍可控制路径的局部振荡。

**值得进一步研究的问题**　本期提问，若快过程只有多项式混合，什么衰减阶数仍能保证半阶强平均？

## 本期观察

第一篇表明边缘分布相同可以与共同噪声下的轨道分离并存。第二篇允许选择耦合，第三篇直接估计指定耦合下的路径差。因此，两篇误差界的指数不能直接用来比较算法优劣。

## 阅读建议

1. 先读第一篇式 (1.3)，辨认反例中固定了哪些随机输入。
2. 对照第二篇式 (2.1) 和 (2.6)，检查截断代价的作用。
3. 阅读第三篇定理 2.5，再对照定理 2.8，分清尺度参数与离散步长。
