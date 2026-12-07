---
title: "Math 每日速递 · 2026-12-08"
date: 2026-12-08T03:53:48+08:00
categories: ["Math"]
tags: ["math.PR", "分支过程", "非马尔可夫过程", "随机流"]
draft: false
showToc: true
description: "三篇论文：随机环境分支过程的收敛速度、奇异SPDE的随机吸引子，以及广义分数布朗运动的精确渐近。"
---

本期精选三篇论文，分别讨论多类型种群在固定环境下如何趋于极限、奇异随机动力系统何时同步，以及非平稳高斯过程的局部粗糙性如何决定小球概率。以下依据原文区分不同收敛对象与参数范围：基本鞅的速度未必适用于所有种群分量，存在吸引子不等于已经同步，自相似指数也不必等于正时间处的局部粗糙指数。

## 今日论文

### Quenched Lᵅ convergence rates for a supercritical multi-type branching process in random environments

{{< paper-meta authors="Sheng Xiao、Yushao Wei、Yingqiu Li" source="arXiv 预印本" date="2026-12-04 · v1" arxiv="2612.06723" fulltext="https://arxiv.org/html/2612.06723v1" fulltextLabel="全文 v1" directions="分支过程" >}}

**研究问题与背景。** 单类型分支过程除以条件均值后得到鞅，多类型过程逐分量作同样归一化却通常不是鞅。本文比较由随机正向量加权构造的基本鞅，与各类型种群的自然归一化，研究二者在固定环境下的矩收敛和指数速度。

**核心模型与数学设定。** 环境序列独立同分布，{{< math >}}Z_n^i(j){{< /math >}} 表示从一个类型 {{< math >}}i{{< /math >}} 祖先出发的第 {{< math >}}n{{< /math >}} 代类型 {{< math >}}j{{< /math >}} 数量。条件均值矩阵为 {{< math >}}M_n{{< /math >}}，矩阵乘积记为 {{< math >}}M_{0,n-1}{{< /math >}}。本文始终处于顶 Lyapunov 指数 {{< math >}}\gamma>0{{< /math >}} 的超临界情形。下面介绍的尖锐速度结论采用条件 (A)：均值矩阵元素严格为正，最大与最小元素之比几乎处处被固定常数 {{< math >}}D>1{{< /math >}} 控制；并要求 {{< math >}}\mathbb E\log^+\|M_0\|<\infty{{< /math >}}。

正向量满足 {{< math >}}M_nU_{n+1,\infty}=\lambda_nU_{n,\infty}{{< /math >}}，且其一范数为 1。基本鞅定义为

{{< math display="block" >}}
W_n^i=\frac{\langle Z_n^i,U_{n,\infty}\rangle}
{\lambda_{0,n-1}U_{0,\infty}(i)},
\qquad \lambda_{0,n-1}=\prod_{k=0}^{n-1}\lambda_k.
{{< /math >}}

**主要定理或理论结果。** 定理 2.1 给出对数条件矩与 quenched {{< math >}}L^\alpha{{< /math >}} 有界性之间的判据；在条件 (A) 下相关性质等价，其中 {{< math >}}\alpha>1{{< /math >}}。这里 quenched 指先固定几乎每一个环境，再对繁殖随机性取矩，不能换成对环境也平均的 annealed 结论。

定理 2.3 进一步对每个初始类型要求

{{< math display="block" >}}
\begin{aligned}
\mathbb E\log^-\mathbb E_\xi|W_1^i-1|^{\alpha\wedge2}&<\infty,\\
\mathbb E\log^+\mathbb E_\xi|W_1^i-1|^{\alpha\vee2}&<\infty.
\end{aligned}
{{< /math >}}

在上述条件下，对 {{< math >}}1<\rho<e^{\gamma/2}{{< /math >}}，几乎处处有

{{< math display="block" >}}
\rho^n\bigl(\mathbb E_\xi|W^i-W_n^i|^\alpha\bigr)^{1/\alpha}\longrightarrow0.
{{< /math >}}

若 {{< math >}}\rho>e^{\gamma/2}{{< /math >}}，相应序列的上极限严格为正。这个定理没有把临界等号也纳入结论。定理 2.4 在其对数矩假设下证明自然分量 {{< math >}}Z_n^i(j)/M_{0,n-1}(i,j){{< /math >}} 也以某个指数速度收敛到同一个 {{< math >}}W^i{{< /math >}}，但只保证一个可能更小的速度参数。定理 2.5 通过均值矩阵乘积的二阶子式给出速度分离的充分条件，因此不能把鞅的临界速度直接赋给每个类型分量。

**方法与证明思路。** 论文利用双重鞅结构与条件矩估计控制鞅增量，再结合随机矩阵乘积的增长和收缩估计。对数矩条件负责环境几乎处处的级数控制；对分量的分析还必须追踪类型方向的收缩，二阶子式正是在这里出现。

**与研究主线的关联。** 这是随机环境多类型分支过程的直接结果，说明“总量加权后稳定”和“所有类型组成以同样速度稳定”之间存在区别。

**值得进一步研究的问题。** 本期提出：在可计算的两类型环境中，能否将二阶子式条件化为直观的参数判据？临界速度等号处是否需要多项式或慢变修正？

---

### Random Attractors and Synchronization for Singular SPDEs

{{< paper-meta authors="Alexandra Blessing Neamţu、Mazyar Ghani Varzaneh" source="arXiv 预印本" date="2026-12-04 · v1" arxiv="2612.07482" fulltext="https://arxiv.org/html/2612.07482v1" fulltextLabel="全文 v1" directions="随机流；非马尔可夫过程" >}}

**研究问题与背景。** 对带奇异乘性噪声的 SPDE，构造局部解还不足以回答长期轨道是否进入一个随机紧集，以及相同噪声下不同初值是否汇合。本文以正则结构构造随机动力系统，再研究拉回吸引子和同步。这里重点介绍 gPAM 部分；论文还处理 sine–Gordon 方程减去平稳高斯部分后的余项。

**核心模型与数学设定。** 在环面 {{< math >}}\mathbb T^d{{< /math >}} 上形式上写为

{{< math display="block" >}}
(\partial_t-\Delta)u=\mu u+\Sigma(u)\xi^{H,Q},
\qquad u_0\in C(\mathbb T^d).
{{< /math >}}

奇异乘积通过重整化模型解释，不是普通逐点乘法。要求 {{< math >}}\Sigma\in C_b^3(\mathbb R,\mathbb R){{< /math >}}。假设 2.6 中，时间参数 {{< math >}}H\in(1/3,1){{< /math >}}，空间协方差在 Fourier 基上对角化，特征值满足 {{< math >}}q_{-k}=q_k>0{{< /math >}} 及 {{< math >}}q_k\lesssim(1+|k|^2)^{-\beta}{{< /math >}}。参数还需满足

{{< math display="block" >}}
\beta<d/2,\qquad
0<1-2H+d/2-\beta<\kappa<1/3.
{{< /math >}}

当 {{< math >}}d=1{{< /math >}} 时要求 {{< math >}}\beta>\max\{1/4,3/4-H\}{{< /math >}}；当 {{< math >}}d\ge2{{< /math >}} 时要求 {{< math >}}\beta>(d-1)/2{{< /math >}}。这些空间与时间限制不能省略成“任意分数噪声”。

**主要定理或理论结果。** 定理 2.26 在 {{< math >}}\mu\le0{{< /math >}} 时建立全局连续 cocycle，其恒等式在同一个不变满概率集合上对所有初值和时间成立。定理 3.2 在每个 {{< math >}}\mu<0{{< /math >}} 下给出唯一的紧、tempered 随机拉回吸引子，吸引相应类的 tempered 初值族。Tempered 表示随机半径沿时间平移的增长可被任意正指数压住。

定理 3.6 则需要更强的耗散。对固定 {{< math >}}\mu_0<0{{< /math >}}，时间一步解映射在吸收球上的 Lipschitz 界具有形式

{{< math display="block" >}}
L_\mu=\exp\!\left[\mu+(1+|\mu|)^{(1+\kappa)/2}K_{\mu_0}\right],
{{< /math >}}

其中随机变量 {{< math >}}K_{\mu_0}{{< /math >}} 可积且不依赖 {{< math >}}\mu\le\mu_0{{< /math >}}。充分负的漂移使 {{< math >}}\mathbb E\log L_\mu<0{{< /math >}}，从而吸引子几乎处处退化为单点随机平衡；注 3.7 进一步给出拉回误差的指数衰减。这个结论是沿噪声平移的拉回同步，不能直接改写成所有前向轨道的同一确定性收敛界。

**方法与证明思路。** 平稳增强噪声上的时间平移提供遍历动力系统。路径先验界保留漂移耗散，构造 tempered 吸收球；正时间空间正则化及紧嵌入给出紧吸引子。再估计解映射导数，用 Birkhoff 遍历定理将一步 Lipschitz 常数的乘积转化为平均对数收缩，迫使吸引子的直径趋于零。

**与研究主线的关联。** 论文直接研究随机解流的长期稳定性，并在时间有记忆的噪声下依靠遍历平移而非独立增量推进同步论证。

**值得进一步研究的问题。** 本期提出：能否改进导数估计，缩小“存在吸引子”与“已证明同步”的漂移区间差距？更粗糙空间协方差下，哪些吸收集估计仍可保留？

---

### Exact asymptotics and fractal properties of generalized fractional Brownian motion

{{< paper-meta authors="Yumeng Li、Mengxin Tong、Ran Wang" source="arXiv 预印本" date="2026-12-04 · v1" arxiv="2612.06731" fulltext="https://arxiv.org/html/2612.06731v1" fulltextLabel="全文 v1" directions="非马尔可夫过程" >}}

**研究问题与背景。** 广义分数布朗运动通过非平稳振幅保留自相似性，同时改变局部振荡。本文把已有的数量级估计推进到精确常数，关键是将粗糙主项与光滑余项分开。

**核心模型与数学设定。** 令 {{< math >}}B(du){{< /math >}} 为 Lebesgue 控制测度的高斯随机测度，定义

{{< math display="block" >}}
\begin{aligned}
X(t)&=\int_{\mathbb R}g_t(u)|u|^{-\gamma/2}B(du),\\
g_t(u)&=(t-u)_+^\alpha-(-u)_+^\alpha.
\end{aligned}
{{< /math >}}

全文采用 {{< math >}}0<\gamma<1{{< /math >}}、{{< math >}}-1/2+\gamma/2<\alpha<1/2{{< /math >}}。其自相似指数为 {{< math >}}H=\alpha-\gamma/2+1/2{{< /math >}}，而正时间处的粗糙主项具有指数 {{< math >}}\eta=\alpha+1/2{{< /math >}}，两者不同。

**主要定理或理论结果。** 命题 1.1 在同一高斯随机测度上得到

{{< math display="block" >}}
X(t)=t^{-\gamma/2}Y(t)+Z(t),\qquad t>0,
{{< /math >}}

其中 {{< math >}}Y(t)=\int g_t(u)B(du){{< /math >}}，归一化后是 Hurst 指数为 {{< math >}}\eta{{< /math >}} 的标准分数布朗运动；{{< math >}}Z{{< /math >}} 在 {{< math >}}(0,\infty){{< /math >}} 上具有几乎处处连续可微的路径，并可连续延拓到零。论文没有声称这两个过程相互独立。

记 {{< math >}}c=\Gamma(\alpha+1)/\sqrt{\Gamma(2\alpha+2)\cos(\pi\alpha)}{{< /math >}}，则 {{< math >}}Y/c{{< /math >}} 为标准分数布朗运动。若 {{< math >}}\kappa_\eta{{< /math >}} 表示该标准过程在单位区间上、上确界范数下的对数小球常数，定理 1.2 给出每个固定 {{< math >}}r>0{{< /math >}} 的精确渐近：

{{< math display="block" >}}
\begin{aligned}
&\lim_{\varepsilon\downarrow0}
(\varepsilon/r^H)^{1/\eta}
\log\mathbb P\{\sup_{0\le t\le r}|X(t)|\le\varepsilon\}\\
&\hspace{1cm}=-\frac{\eta}{H}c^{1/\eta}\kappa_\eta.
\end{aligned}
{{< /math >}}

这里“精确”是用标准分数布朗运动的小球常数表达，不意味着所有参数下都有初等闭式数值。定理 1.1 还识别固定正时间处两类重对数律，以及远离零点紧区间上的连续模常数。不能把余项在正时间处的可微性无条件延伸到原点。

**方法与证明思路。** 在积分核中减去局部权重 {{< math >}}t^{-\gamma/2}{{< /math >}}，使对角奇性降低一阶；对余项核导数的二阶矩估计给出路径正则性。局部振荡由分数布朗运动主项决定，而包含原点的小球渐近还需要加权小球定理和余项的小球下界。

**与研究主线的关联。** 该高斯记忆过程展示非平稳性、自相似性与局部正则性的分离，适合研究分数过程的精细路径行为。参数 {{< math >}}\alpha=0{{< /math >}} 时会出现确定性时间变换布朗运动的特殊情形，因此不能将整个参数族一概称为非马尔可夫过程。

**值得进一步研究的问题。** 本期提出：若振幅权重再乘慢变函数，光滑分解是否仍可得到精确小球常数？原点附近的联合缩放能否同时刻画局部与全局指数的过渡？
