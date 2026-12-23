---
title: "Math 每日速递 · 2026-12-24"
date: 2026-12-24T03:52:57+08:00
description: "五篇论文讨论弱自回避与历史最大值如何改变游走速度，以及变环境分支的生存尺度、树上距离分布和群上的位置熵。"
categories: ["Math"]
tags: ["math.PR", "自相互作用随机游走", "非马尔可夫过程", "分支过程", "分支随机游走"]
draft: false
showToc: true
tocopen: true
---

本期精选五篇论文，先看**历史怎样改变游走速度**。加重自交惩罚，逃逸速度会严格增加吗？如果每次重定位都参考历史最高点，何时能得到有限速度？再把视角转向分支系统，分别考察存活时的种群规模、粒子离根有多远，以及同一代粒子分散在多少位置上。

## 今日论文

### Discrete-time weakly self-avoiding walk on {{< math >}}\mathbb{Z}{{< /math >}} has strictly monotone escape speed {#weakly-self-avoiding-walk}

{{< paper-meta authors="Yucheng Liu" source="arXiv 预印本" date="2026-12-22 · v1" arxiv="2612.36170" fulltext="https://arxiv.org/html/2612.36170v1" fulltextLabel="全文 v1" directions="自相互作用随机游走、弱自回避" >}}

**研究问题与背景**　一维弱自回避游走具有正的逃逸速度。直观上，加重自交惩罚应当让终点离原点更远，但惩罚同时改变了所有路径的相对权重。如何证明极限速度在每个参数处都严格增加？

**核心模型与数学设定**　以整数线上的简单对称游走为基准，令 {{< math >}}\ell_n(x){{< /math >}} 表示到时刻 {{< math >}}n{{< /math >}} 在点 {{< math >}}x{{< /math >}} 的访问次数。给路径赋予相对权重 {{< math >}}\exp(-g\sum_x\ell_n(x)^2){{< /math >}} 并归一化，其中 {{< math >}}g>0{{< /math >}}。重复访问同一位置会带来额外代价。

**主要定理**　文中定理 1.1 回顾已知结论，在上述路径测度下，{{< math >}}|\omega_n|/n{{< /math >}} 依概率收敛到解析函数 {{< math >}}\theta(g)\in(0,1){{< /math >}}。本篇定理 1.2 证明对每个 {{< math >}}g>0{{< /math >}} 都有 {{< math >}}\theta'(g)>0{{< /math >}}，解决了 Greven 与 den Hollander 提出的单调性猜想。这里取终点的绝对值，左右两个逃逸方向都计入速度。

**方法与证明思路**　作者用转移矩阵的主特征值 {{< math >}}\lambda(g,\nu){{< /math >}} 确定临界曲线 {{< math >}}\lambda(g,\nu_c(g))=1{{< /math >}}。式 (1.5) 将速度倒数写成曲线上 {{< math >}}-\partial_\nu\lambda{{< /math >}} 的值。隐式求导后，再借助正特征函数构造的马尔可夫链判断混合偏导数组合的符号。

**与研究主线的关联**　这是由全路径局部时产生的自排斥。定理给出排斥强度与宏观速度之间的严格关系。

**值得进一步研究的问题**　本期提问，若把局部时的平方换成其他严格凸函数，哪些条件仍能保证速度导数处处为正？

---

### Random walk with relocation around its running maximum

{{< paper-meta authors="Zheng Fang" source="arXiv 预印本" date="2026-12-21 · v1" arxiv="2612.36005" fulltext="https://arxiv.org/html/2612.36005v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、历史依赖随机游走" >}}

**研究问题与背景**　重定位可以让游走者落在历史纪录之后，也可以直接创造新纪录。纪录的增长速度与当前位置的速度何时一致？

**核心模型与数学设定**　从零出发，记 {{< math >}}M_n=\max_{0\le k\le n}S_k{{< /math >}}。每步以固定概率 {{< math >}}p\in(0,1){{< /math >}} 加上整数步长 {{< math >}}X{{< /math >}}，否则跳到 {{< math >}}M_n-R{{< /math >}}。选择变量、步长和偏移量分别独立同分布，三个序列彼此独立。偏移量 {{< math >}}R{{< /math >}} 可以为负。

**主要定理**　定理 1.2 证明，{{< math >}}S_n/n{{< /math >}} 几乎必然收敛到有限速度的充要条件是 {{< math >}}\mathbb E|X|<\infty{{< /math >}} 且 {{< math >}}\mathbb E|R|<\infty{{< /math >}}。按文中式 (1.3)，若 {{< math >}}Z_1{{< /math >}} 和 {{< math >}}L_1{{< /math >}} 分别为一个完整周期的纪录增量与长度，则 {{< math >}}v=\mathbb E Z_1/\mathbb E L_1=(1-p)\mathbb E Z_1{{< /math >}}。

**方法与证明思路**　引入差距 {{< math >}}G_n=M_n-S_n{{< /math >}}。普通步后差距变为 {{< math >}}(G_n-X)^+{{< /math >}}，重定位后变为 {{< math >}}R^+{{< /math >}}。后者清除了此前的差距，所以可以按重定位时刻划分周期。控制纪录增长只需看能推进纪录的尾部，恢复当前位置还需排除线性量级的落后。

**与研究主线的关联**　位置过程依赖历史最大值。这个例子说明，提取一个合适的历史统计量，就能把非马尔可夫问题转化为差距链与周期增量的问题。

**值得进一步研究的问题**　本期提问，若重定位概率随当前差距衰减，周期长度在什么条件下仍有有限均值？

---

### Yaglom's limit for critical Galton-Watson processes in power-law tail varying environments

{{< paper-meta authors="Natalia Cardona-Tobón, Simon C. Harris, Sandra Palau, Juan Carlos Pardo" source="arXiv 预印本" date="2026-12-22 · v1" arxiv="2612.36033" fulltext="https://arxiv.org/html/2612.36033v1" fulltextLabel="全文 v1" directions="分支过程、变环境" >}}

**研究问题与背景**　临界种群最终灭绝，但条件于第 {{< math >}}n{{< /math >}} 代仍存活，种群规模却可能越来越大。当后代分布逐代变化且方差可能无穷时，如何找到统一的归一化尺度？

**核心模型与数学设定**　从一个祖先出发，记第 {{< math >}}k{{< /math >}} 代繁殖均值为 {{< math >}}m_k{{< /math >}}，令 {{< math >}}\mu_0=1{{< /math >}}、{{< math >}}\mu_n=\prod_{k=1}^n m_k{{< /math >}}。生成函数满足式 (5)，即 {{< math >}}f_k(s)=1-m_k(1-s)+C_k(1-s)^{1+\alpha}\ell_k(1-s){{< /math >}}，其中 {{< math >}}0<\alpha\le1{{< /math >}}、{{< math >}}C_k>0{{< /math >}}。正函数满足 {{< math >}}\ell_k(1)=1{{< /math >}}，在零点有有限正极限，且按式 (8)，{{< math >}}\ell_k(u/(1+m_k))/\ell_k(0){{< /math >}} 在 {{< math >}}u\downarrow0{{< /math >}} 时关于代数 {{< math >}}k{{< /math >}} 一致趋于一。

**主要定理**　令 {{< math >}}A_n=\sum_{k=1}^n\alpha C_k\ell_k(0)/(m_k^{1+\alpha}\mu_{k-1}^{\alpha}){{< /math >}}，{{< math >}}d_n=\mu_n A_n^{1/\alpha}{{< /math >}}。定理 1 证明，几乎必然灭绝且存活条件均值趋于无穷，等价于 {{< math >}}A_n{{< /math >}} 与 {{< math >}}d_n{{< /math >}} 都趋于无穷。此时 {{< math >}}\mathbb P(Z_n>0)\sim\mu_n/d_n{{< /math >}}。条件于 {{< math >}}Z_n>0{{< /math >}}，{{< math >}}Z_n/d_n{{< /math >}} 依分布趋于 {{< math >}}W_\alpha{{< /math >}}，其拉普拉斯变换为 {{< math >}}\mathbb E e^{-\lambda W_\alpha}=1-(1+\lambda^{-\alpha})^{-1/\alpha}{{< /math >}}，其中 {{< math >}}\lambda>0{{< /math >}}。取 {{< math >}}\alpha=1{{< /math >}} 即得到均值为一的指数分布。

**方法与证明思路**　作者考察生成函数偏离一的量的负幂，减去线性近似对应的项，得到式 (6) 的形状函数。复合生成函数时，各代修正量可以加权求和。一致性假设控制以端点值替换这些修正量的误差。

**与研究主线的关联**　两个发散条件分管生存概率与条件规模。仅跟踪无条件均值 {{< math >}}\mu_n{{< /math >}} 会遗漏后代分布尾部的累积影响。

**值得进一步研究的问题**　本期提问，若不同代的尾指数在两个固定值间交替，能否仍用单一尺度描述条件极限？

---

### Stam-type limit theorems for branching random walks on Galton-Watson trees

{{< paper-meta authors="Nadia Fellin, Robin Kaiser" source="arXiv 预印本" date="2026-12-22 · v1" arxiv="2612.37297" fulltext="https://arxiv.org/html/2612.37297v1" fulltextLabel="全文 v1" directions="分支过程、随机树" >}}

**研究问题与背景**　一棵随机树充当运动空间，另一棵树记录粒子的亲缘关系。固定前一棵树后，单粒子的距离极限能否描述整代粒子的空间分布？

**核心模型与数学设定**　环境为无叶的 Galton–Watson 树，后代均值 {{< math >}}m>1{{< /math >}} 且有有限指数矩。粒子从根出发，按照偏置参数 {{< math >}}0<\lambda\le m{{< /math >}} 的随机游走移动。粒子自身繁殖均值为 {{< math >}}\rho>1{{< /math >}}，后代数有有限二阶矩。记第 {{< math >}}n{{< /math >}} 代人数为 {{< math >}}Z_n{{< /math >}}，种群鞅极限为 {{< math >}}W=\lim_n Z_n/\rho^n{{< /math >}}。

**主要定理**　定理 1.2 表明，对几乎每棵环境树，将每个粒子的根距离减去 {{< math >}}nv_\lambda{{< /math >}} 再除以 {{< math >}}\sigma_\lambda\sqrt n{{< /math >}}，每个粒子赋质量 {{< math >}}\rho^{-n}{{< /math >}}，所得随机有限测度依概率弱收敛到 {{< math >}}W\nu_\lambda{{< /math >}}。当 {{< math >}}0<\lambda<m{{< /math >}} 时速度为正，极限形状为标准正态分布。当 {{< math >}}\lambda=m{{< /math >}} 时速度为零，极限形状为标准正态变量绝对值的分布。

**方法与证明思路**　定理 1.1 先对可数连通图建立传递原理，要求每个起点的单粒子距离都有相同参数的极限。二阶矩恒等式按共同祖先分解粒子对的相关性，再用种群鞅的平方可积收敛控制随机总质量。

**与研究主线的关联**　分支随机游走中，运动决定归一化后的距离形状，繁殖留下随机总质量。若直接将极限写成概率分布，就会丢掉这个因子。

**值得进一步研究的问题**　本期提问，如果粒子后代数只有有限的一阶对数矩，能否通过截断保留这一传递原理？

---

### Asymptotic Rényi entropies of branching random walks on groups

{{< paper-meta authors="Nadia Fellin, Martin Klötzer, Ecaterina Sava-Huss" source="arXiv 预印本" date="2026-12-22 · v1" arxiv="2612.37150" fulltext="https://arxiv.org/html/2612.37150v1" fulltextLabel="全文 v1" directions="分支过程、分支随机游走" >}}

**研究问题与背景**　两个粒子可以离根同样远，却处于完全不同的位置。要衡量整代粒子的空间多样性，还需要知道有多少粒子落在同一点。

**核心模型与数学设定**　在可数群上，移动分布 {{< math >}}\mu{{< /math >}} 具有有限支撑。后代数 {{< math >}}\xi{{< /math >}} 几乎必然至少为一，均值 {{< math >}}\rho>1{{< /math >}}。把各点粒子数除以当代总数，得到经验分布 {{< math >}}P_n{{< /math >}}。对 {{< math >}}1<\alpha<\infty{{< /math >}}，Rényi 熵为 {{< math >}}H_\alpha(P_n)=(1-\alpha)^{-1}\log\sum_x P_n(x)^\alpha{{< /math >}}。

**主要定理**　定理 1.1 第一部分证明，若 {{< math >}}\mathbb E\xi^\alpha<\infty{{< /math >}}，则几乎必然有 {{< math >}}H_\alpha(P_n)/n\to\min\{\log\rho,\mathsf h_\alpha(\mu)\}{{< /math >}}，后者第二项是单粒子游走的同阶渐近熵率。无穷阶版本要求所有二阶及以上整数阶矩有限。低于一阶的情形另有条件和公式，不能直接套用这个最小值。

**方法与证明思路**　作者将经验分布的幂和与粒子在同一点聚集的程度联系起来，用单粒子转移概率估计加权粒子数，并借助谱系矩公式处理共同祖先带来的依赖。取二阶时，幂和就是从当代独立有放回抽取两个粒子、位置相同的条件概率。

**与研究主线的关联**　高阶熵率受到两种限制。粒子增长慢时，可占据的位置数受人口约束。粒子增长快时，运动自身的空间扩散能力成为限制。

**值得进一步研究的问题**　本期提问，当两种熵率恰好相等时，有限代数的次阶修正是否会保留后代分布的信息？

## 本期观察

前两篇中的速度有不同含义。弱自回避模型取终点绝对值并讨论依概率收敛，重定位模型保留方向并给出几乎必然收敛的条件。后三篇则分别问种群能否存活、存活粒子走了多远、它们是否集中在少数位置。本期没有收录随机流论文。

## 阅读建议

- 关注自排斥机制，可从第一篇式 (1.5) 读到式 (1.6)，看速度问题如何化为谱导数的符号问题。
- 关注临界分支，可对照第三篇式 (8)、式 (9) 和定理 1，区分跨代一致性与临界性。
- 关注分支随机游走，可先读第四篇的传递原理，再看第五篇二阶熵如何记录仅凭距离分布看不到的位置重合。
