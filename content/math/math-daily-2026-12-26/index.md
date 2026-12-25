---
title: "Math 每日速递 · 2026-12-26"
date: 2026-12-26T03:59:06+08:00
description: "四篇论文讨论大象随机游走的记忆采样、临界分支的约化谱系、依秩选择下的前沿速度，以及粗糙随机流中的标量耗散。"
categories: ["Math"]
tags: ["math.PR", "大象随机游走", "非马尔可夫过程", "分支过程", "随机流"]
draft: false
showToc: true
tocopen: true
---

本期精选四篇论文。**回忆越久远的步子，游走越容易偏离普通扩散吗？** 第一篇把这个问题化为采样密度的一个积分。两篇分支论文分别从末代规模回看祖先数，从微观选择规则推算最右粒子的速度。最后一篇考察不可压缩的随机速度场为什么仍能让被输运的标量损失能量。

## 今日论文

### Sampling densities and functional limits for elephant random walks

{{< paper-meta authors="Shaochen Wang, Guangyu Yang" source="arXiv 预印本" date="2026-12-24 · v1" arxiv="2612.41078" fulltext="https://arxiv.org/pdf/2612.41078v1" fulltextLabel="全文 v1" directions="自相互作用随机游走、非马尔可夫过程" >}}

**研究问题与背景**　经典大象随机游走等概率地回忆过去的一步，以概率 {{< math >}}q{{< /math >}} 复制其方向，否则反向。如果对早期与近期步子赋予不同权重，原来的临界值 {{< math >}}3/4{{< /math >}} 怎样改变？

**核心模型与数学设定**　记第 {{< math >}}j{{< /math >}} 步回忆第 {{< math >}}k{{< /math >}} 步的概率为 {{< math >}}P_{jk}{{< /math >}}，其中 {{< math >}}k<j{{< /math >}}。把历史长度归一到单位区间，得到每一行的采样直方图 {{< math >}}f_n{{< /math >}}。假设 (H1) 要求对某些 {{< math >}}1<p_0<2<r_0<\infty{{< /math >}}，直方图的 {{< math >}}L^{p_0}{{< /math >}} 范数一致有界，且 {{< math >}}P^\top{{< /math >}} 在 {{< math >}}\ell^{r_0}{{< /math >}} 上有界。(H2) 要求 {{< math >}}\|f_n-f\|_1{{< /math >}} 的算术平均趋于零，允许少数时刻的采样分布偏离极限密度。

**主要定理**　先看固定正强化 {{< math >}}1/2<q<1{{< /math >}} 的单一采样规则。令 {{< math >}}M(z)=\int_0^1 x^{z-1}f(x)\,dx{{< /math >}}。式 (2.4) 给出的临界复制概率为 {{< math >}}q_c=(1+1/M(1/2))/2{{< /math >}}。均匀采样时 {{< math >}}M(1/2)=2{{< /math >}}，恢复经典的 {{< math >}}3/4{{< /math >}}。若采样更偏向早期，使这个负半阶矩增大，临界复制概率就会下降。

在式 (2.5)–(2.6) 允许的有限混合规则下，各分量满足 (H1)–(H2)，系数有界且有算术平均极限，每行条件均值系数的绝对值之和不超过一。定理 2.2 证明，{{< math >}}S_n/\sqrt n{{< /math >}} 的分布族紧，当且仅当有效核 {{< math >}}g{{< /math >}} 的 Mellin 变换在 {{< math >}}\operatorname{Re}z\ge1/2{{< /math >}} 上处处不等于一。此时 {{< math >}}S_{\lfloor nt\rfloor}/\sqrt n{{< /math >}} 在 {{< math >}}D([0,\infty)){{< /math >}} 中依分布收敛到连续的中心高斯 Volterra 过程。单一规则下 {{< math >}}g=(2q-1)f{{< /math >}}。

**方法与证明思路**　将每一步减去给定过去的条件均值，得到鞅差。作者追踪早先的鞅差对后续位置的影响。用幂函数试探这组递推关系，采样算子便产生 Mellin 变换，实部为二分之一的直线对应扩散尺度。

**与研究主线的关联**　这是由历史采样驱动的自相互作用游走。正强化下，一个负阶矩就能确定扩散边界。允许反向强化时，定理检验的是整个复半平面。

**值得进一步研究的问题**　本期提问，若让采样密度依赖当前游走位置，还能否用确定性的有效核描述扩散边界？

---

### Small deviation probabilities and functional limit theorems for reduced critical Galton-Watson processes with possibly infinite variance

{{< paper-meta authors="Ya. M. Khusanbaev" source="arXiv 预印本" date="2026-12-24 · v1" arxiv="2612.40840" fulltext="https://arxiv.org/html/2612.40840v1" fulltextLabel="全文 v1" directions="分支过程、临界谱系" >}}

**研究问题与背景**　若已知末代人口很少，沿谱系向前追溯，会看到多少条仍有后代的支系？答案既取决于末代人数的量级，也取决于观察时刻离末代有多远。

**核心模型与数学设定**　临界非退化 Galton–Watson 过程从一个祖先出发。后代生成函数为 {{< math >}}f(s)=s+(1-s)^{1+\alpha}L(1-s){{< /math >}}，其中 {{< math >}}0<\alpha\le1{{< /math >}}，正函数 {{< math >}}L{{< /math >}} 在零点缓变。令 {{< math >}}Q_n=\mathbb P(Z(n)>0){{< /math >}}，{{< math >}}Z(m,n){{< /math >}} 表示第 {{< math >}}m{{< /math >}} 代中在第 {{< math >}}n{{< /math >}} 代仍有后代的个体数。

**主要定理**　固定 {{< math >}}0\le a<b<\infty{{< /math >}}，取正整数序列 {{< math >}}k=\varphi(n)\to\infty{{< /math >}} 且 {{< math >}}k=o(n){{< /math >}}。定理 1 给出小偏差概率 {{< math >}}\mathbb P(a<Q_k Z(n)\le b)\sim (b^\alpha-a^\alpha)kQ_n/[\alpha\Gamma(1+\alpha)n]{{< /math >}}。条件于这一区间，定理 3 表明向后观察的 {{< math >}}Z(n-\lfloor xk\rfloor,n){{< /math >}} 在任意 {{< math >}}0<x_0\le x\le x_1<\infty{{< /math >}} 的非退化紧区间上收敛到整数值、路径非增的时非齐次马尔可夫过程。

定理 2 换用 {{< math >}}a<Q_n Z(n)\le b{{< /math >}}，在 {{< math >}}0\le t\le T<1{{< /math >}} 上观察 {{< math >}}Z(\lfloor nt\rfloor,n){{< /math >}}，极限则从一出发，路径非减。两种收敛均为 Skorokhod 空间中 {{< math >}}J_1{{< /math >}} 拓扑下的弱收敛，这里取原文允许的零时间偏移。

**方法与证明思路**　作者先求出双侧条件事件的概率和约化过程的转移规律。正向时间窗可从条件存活时的分布转移紧性，靠近末代的反向时间窗则直接使用 Aldous 紧性判据。

**与研究主线的关联**　定理允许后代方差无穷。两个时间窗中的单调方向相反，原因在于一个沿世代向前数支系，另一个从末代向后数祖先。

**值得进一步研究的问题**　本期提问，若末代规模区间随代数逐渐缩窄，怎样的缩窄速度仍能保留上述谱系极限？

---

### Microscopic weak selection principle for a rank-based particle system across the pulled-pushed transition

{{< paper-meta authors="Frank Eduardo Bravo Lozano, Nahuel Soprano-Loto" source="arXiv 预印本" date="2026-12-23 · v1" arxiv="2612.39963" fulltext="https://arxiv.org/html/2612.39963v1" fulltextLabel="全文 v1" directions="分支过程、前沿选择" >}}

**研究问题与背景**　反应扩散方程通常允许多种行波速度。有限粒子系统经过长时间演化后，当粒子数再趋于无穷，是否会选中其中的最小速度？

**核心模型与数学设定**　实线上 {{< math >}}N\ge3{{< /math >}} 个粒子独立作布朗运动。系统以总速率 {{< math >}}N/3{{< /math >}} 均匀抽取三个粒子，最左者以概率 {{< math >}}\theta\in(0,1){{< /math >}} 跳到最右者的位置，否则跳到中间者的位置。令 {{< math >}}\rho=(1-\theta)/\theta{{< /math >}}。固定 {{< math >}}N{{< /math >}}，最右位置除以时间的长期极限记为 {{< math >}}w_N{{< /math >}}。

**主要定理**　定理 1.1 证明 {{< math >}}w_N\to c_\rho^*{{< /math >}}。当 {{< math >}}\rho\le2{{< /math >}} 时，最小行波速度为 {{< math >}}\sqrt{2/(1+\rho)}{{< /math >}}，对应由前缘拉动的波。当 {{< math >}}\rho>2{{< /math >}} 时，速度为 {{< math >}}(\rho+2)/(2\sqrt{\rho(1+\rho)}){{< /math >}}，对应由内部推动的波。分界为 {{< math >}}\theta=1/3{{< /math >}}。前人的工作已给出下极限估计，本篇命题 1.2 补齐了上极限不超过最小速度的证明。

**方法与证明思路**　某个粒子被复制的机会取决于排序。最右粒子未必最容易被复制，统一按最大繁殖率比较会高估前沿速度。作者把靠近前沿的粒子与主体分开分析，分别控制局部繁殖优势与主体对前沿的贡献。

**与研究主线的关联**　一次跳跃可视为一个粒子被复制、另一个被移除。这种保持总人数的分支选择机制，在两类行波下都选中了相应的最小速度。

**值得进一步研究的问题**　本期提问，在临界值附近，有限粒子速度误差的阶会怎样随 {{< math >}}\theta{{< /math >}} 改变？

---

### Transport by Rough Ornstein-Uhlenbeck Flows: Well-Posedness and Turbulent Properties

{{< paper-meta authors="Eliseo Luongo, Umberto Pappalettera" source="arXiv 预印本（math.PR 跨分类）" date="2026-12-24 · v1" arxiv="2612.40727" fulltext="https://arxiv.org/html/2612.40727v1" fulltextLabel="全文 v1" directions="随机流、随机输运" >}}

**研究问题与背景**　光滑不可压缩流输运被动标量时会保持平方积分。若速度场在空间上很粗糙，方程还能有唯一的适应解，同时出现严格能量损失吗？

**核心模型与数学设定**　在 {{< math >}}d{{< /math >}} 维环面上，平稳、空间齐次、不可压缩的高斯速度场由 Ornstein–Uhlenbeck 模态组成。模态满足 {{< math >}}du_i=-\lambda_i u_i\,dt+\lambda_i\sqrt{q_i}\,dW_i{{< /math >}}。假设 2.3 要求相反波矢的参数对称，除有限个模态外 {{< math >}}q_{k,\ell}=|k|^{-d-2\alpha}{{< /math >}}，其中 {{< math >}}0<\alpha<1{{< /math >}}。去相关速率在二进频带上的下界与平均上界须满足式 (2.32)，并符合式 (2.33) 或 (2.34) 的指数限制。

**主要定理**　以满足上述条件的 Hölder 速度场情形为例，定理 2.4 在 {{< math >}}0\le\beta<1-\alpha{{< /math >}} 时给出指定适应解空间 {{< math >}}\mathcal X_{\dot H^\beta}{{< /math >}} 中的概率强存在性和路径唯一性。定理 2.9 进一步证明，对于连续、非零、零均值的初始标量，每个固定 {{< math >}}T>0{{< /math >}} 都有 {{< math >}}\mathbb P(\|\theta_T\|_2<\|\theta_0\|_2)=1{{< /math >}}。对于一般零均值平方可积初值，存在只依赖于时间与模型的 {{< math >}}\delta>0{{< /math >}}，使 {{< math >}}\mathbb E\|\theta_T\|_2^2\le(1-\delta)\|\theta_0\|_2^2{{< /math >}}。

**方法与证明思路**　正阶 Sobolev 空间向平方可积空间的紧嵌入，限制了一大组正交初值同时保留能量的可能性。作者再选取初值的多项式，将单个连续初值保持能量的事件与这组估计联系起来。

**与研究主线的关联**　这里的唯一性针对适应于噪声信息的输运方程解。不能由此推断每个固定速度场实现都产生唯一的经典微分同胚流。

**值得进一步研究的问题**　本期提问，若只有部分频带满足快速去相关条件，能否按频带分布给出耗散比例的下界？

## 本期观察

前两篇都强调时间尺度。大象随机游走把被回忆的时刻除以当前步数，约化分支则把回溯距离与末代规模联系起来。第三篇还要求先取长时间极限，再让粒子数增加。第四篇的严格耗散结论则对每个固定正时间成立。

## 阅读建议

- 读第一篇时，先用均匀密度算出临界值，再看定理 2.2 如何处理正负强化。
- 读第二篇时，把式 (7) 和式 (8) 的条件事件写在一起，比较定理 2 与定理 3 的时间方向。
- 读第四篇时，先对照定理 2.4 和定理 2.9，区分适应解的唯一性与能量守恒。
