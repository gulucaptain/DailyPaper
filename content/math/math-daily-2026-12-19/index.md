---
title: "Math 每日速递 · 2026-12-19"
date: 2026-12-19T03:52:55+08:00
description: "四篇论文讨论稳定分支方程的路径唯一性、沿树枝抽样的谱系，以及连续和离散 Hawkes 过程的长期波动。"
categories: ["Math"]
tags: ["math.PR", "分支过程", "Galton–Watson 树", "非马尔可夫过程", "Hawkes 过程"]
draft: false
showToc: true
tocopen: true
---

本期精选四篇论文。前两篇讨论**分支系统中哪些信息足以确定演化**。固定初值和驱动噪声，能否唯一确定解？沿树枝陆续取样，又能看见怎样的祖先关系？后两篇来自同一组作者，分别研究连续和离散时间的 Hawkes 过程。把它们放在一起读，可以看清缺失的初始历史怎样影响中心极限定理。

## 今日论文

### A Sharp Threshold for Pathwise Uniqueness in the Stochastic Heat Equation with Stable Branching

{{< paper-meta authors="Lina Ji, Xu Yang, Wenjing Zhang, Xiaowen Zhou" source="arXiv 预印本" date="2026-12-17 · v1" arxiv="2612.29204" fulltext="https://arxiv.org/html/2612.29204v1" fulltextLabel="全文 v1" directions="分支过程、随机热方程" >}}

**研究问题与背景**　稳定分支过程的分布可以由其概率律刻画。进一步固定所有驱动跳跃后，同一初值能否仍然产生两条不同的解路径？

**核心模型与数学设定**　在一维实线上，初值为有限非负测度，考虑由谱正的 {{< math >}}\alpha{{< /math >}} 稳定噪声驱动的非负解，其中 {{< math >}}1<\alpha<2{{< /math >}}。

{{< math display="block" >}}
\partial_t u=\tfrac12\Delta u+u^{1/\alpha}\dot L .
{{< /math >}}

**主要定理**　定理 1.2 确定了唯一临界指数 {{< math >}}\alpha_c\approx1.91668358684{{< /math >}}。当 {{< math >}}1<\alpha\le\alpha_c{{< /math >}} 时，任意上述初值都满足路径唯一性。当 {{< math >}}\alpha_c<\alpha<2{{< /math >}} 时，对每个非零初值，作者在同一滤过概率空间上构造出由同一个泊松随机测度驱动的两个弱解，且

{{< math display="block" >}}
\int_1^3\mathbb P\{X_s^1\ne X_s^2\}\,ds>0 .
{{< /math >}}

两解仍有相同的概率律。零初值在整个指数范围内都只有零解。

**方法与证明思路**　作者用带杀死项的 Ornstein–Uhlenbeck 算子的最低特征值刻画分界，临界点对应特征值一。临界情形使用两个局部鞅的几何平均。非唯一性构造则追踪改变单个泊松标记大小所造成的差异，最终得到式 (1.4) 的分离估计。

**与研究主线的关联**　分支机制同时决定稳定噪声的指数和质量系数的幂次。定理把这两个参数联动变化时的路径唯一性分成两个区间，并判定了端点。

**值得进一步研究的问题**　本期提问，若将热算子替换成对称稳定运动的生成元，刻画临界点的谱问题会如何变化？

---

### Individuals sampled at constant rate along branches of Galton-Watson trees

{{< paper-meta authors="Simon C. Harris, Alexis Kagan, Juan Carlos Pardo" source="arXiv 预印本" date="2026-12-17 · v1" arxiv="2612.27801" fulltext="https://arxiv.org/html/2612.27801v1" fulltextLabel="全文 v1" directions="分支过程、抽样谱系" >}}

**研究问题与背景**　只在终点抽样时，样本来自同一时刻的存活个体。若在生长过程中也取样，一个已被记录的个体还可能成为后来样本的祖先。谱系重建必须保留这类内部节点。

**核心模型与数学设定**　连续时间 Galton–Watson 树由一个祖先出发。个体寿命服从速率 {{< math >}}r>0{{< /math >}} 的指数分布，死亡时独立地产生子代，子代概率生成函数记作 {{< math >}}G{{< /math >}}。在 {{< math >}}(0,T){{< /math >}} 沿枝以速率 {{< math >}}\psi{{< /math >}} 取样，每次取样后以概率 {{< math >}}1-\kappa{{< /math >}} 移除该个体。终点再以概率 {{< math >}}\rho{{< /math >}} 独立抽取存活个体。

**主要定理**　记途中样本数为 {{< math >}}k{{< /math >}}，其中没有被抽中后代的样本数为 {{< math >}}k'{{< /math >}}，终点样本数为 {{< math >}}k^\star{{< /math >}}。当 {{< math >}}k'+k^\star\ge2{{< /math >}} 时，定理 1.1 在文中定义的条件加权测度 {{< math >}}\mathbb P_\kappa{{< /math >}} 下，给出指定样本祖先关系、取样时刻与谱系分裂时刻的联合密度。要求相应条件事件有正概率，且若 {{< math >}}\kappa=0{{< /math >}}，须有 {{< math >}}k'=k{{< /math >}}。违反祖先先于后代被取样等时间约束的配置，密度为零。

**方法与证明思路**　先看不移除个体的基础抽样。给定整棵树，式 (1) 中沿枝样本数的泊松参数为 {{< math >}}\psi\int_0^T N_s\,ds{{< /math >}}，终点样本数则服从 {{< math >}}\operatorname{Bin}(N_T,\rho){{< /math >}}。作者通过多类型脊柱换测度追踪被标记的祖先线，并把移除机制计入样本权重。联合密度按分裂事件分解，一次分出多条样本祖先线时会出现生成函数的高阶导数。

**与研究主线的关联**　树的总枝长和终点种群大小决定了两种不同的抽样偏向。区分它们有助于理解为什么观察到的样本树可能偏向某些繁殖史。

**值得进一步研究的问题**　本期提问，如果抽样率随个体年龄变化，联合密度还可以按分裂事件分解吗？

---

### Functional Central Limit Theorems for Multivariate Nonlinear Hawkes Processes

{{< paper-meta authors="Zailei Cheng, Haixu Wang" source="arXiv 预印本" date="2026-12-17 · v1" arxiv="2612.27784" fulltext="https://arxiv.org/html/2612.27784v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、多维 Hawkes 过程" >}}

**研究问题与背景**　多类事件之间既可以互相激励，也可以互相抑制。从空历史开始观察时，计数过程能否获得与平稳系统相同的长期波动？

**核心模型与数学设定**　连续时间 {{< math >}}d{{< /math >}} 维系统的第 {{< math >}}i{{< /math >}} 个强度由基线与各类历史事件的核积分相加后，再经非负 Lipschitz 函数 {{< math >}}\phi_i{{< /math >}} 得到。核允许变号且绝对可积。设 {{< math >}}L_i{{< /math >}} 为 Lipschitz 常数，要求矩阵

{{< math display="block" >}}
A_{ij}=L_i\int_0^\infty |h_{ij}(s)|\,ds
{{< /math >}}

的谱半径严格小于一。

**主要定理**　定理 2.3 对平稳启动和空历史启动都成立。分别减去各自的实际期望后，在 {{< math >}}D([0,1],\mathbb R^d){{< /math >}} 中有

{{< math display="block" >}}
\frac{N^\star(Tt)-\mathbb E N^\star(Tt)}{\sqrt T}
\Rightarrow \Sigma^{1/2}B(t).
{{< /math >}}

这里 {{< math >}}B{{< /math >}} 是标准多维布朗运动。两种启动方式共用同一个协方差矩阵，由平稳单位时间块计数的所有滞后协方差绝对收敛求和得到。命题 2.4 进一步指出，若每个强度函数都有严格正的一致下界，则矩阵正定。

**方法与证明思路**　作者把驱动噪声按时间分块，估计一个块对未来计数的累计影响，再通过投影构造鞅逼近。命题 2.5 给出另一种有用的比较，减去随机补偿子后，极限协方差变成由各分量平稳平均强度组成的对角阵。

**与研究主线的关联**　减去确定性期望仍会保留累计强度的随机波动，历史相互作用因此能进入计数过程的长期协方差。

**值得进一步研究的问题**　本期提问，当某些分量的强度可以降至零时，能否通过相互作用结构判断极限协方差是否退化？

---

### Limit Theorems for Discrete-Time Nonlinear Marked Hawkes Processes

{{< paper-meta authors="Zailei Cheng, Haixu Wang" source="arXiv 预印本" date="2026-12-17 · v1" arxiv="2612.27772" fulltext="https://arxiv.org/html/2612.27772v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、带标记 Hawkes 过程" >}}

**研究问题与背景**　如果从空历史启动，却直接用平稳平均速率预测累计事件数，缺失的过去会不会在中心极限定理的尺度上留下偏差？

**核心模型与数学设定**　给定历史，第 {{< math >}}t{{< /math >}} 步的计数 {{< math >}}Z_t{{< /math >}} 服从泊松分布，参数为 {{< math >}}\phi(\sum_{j\ge1}\alpha_j X_{t-j}){{< /math >}}。其中 {{< math >}}X_t{{< /math >}} 是该步所有事件的标记之和。标记条件独立同分布，取正值，均值为 {{< math >}}m{{< /math >}} 且二阶矩有限。非负核可求和，非负强度函数的 Lipschitz 常数为 {{< math >}}K{{< /math >}}，要求 {{< math >}}Km\sum_j\alpha_j<1{{< /math >}}。

**主要定理**　记累计计数和累计标记组成的向量为 {{< math >}}S_n{{< /math >}}，平稳单步均值为 {{< math >}}\theta{{< /math >}}。定理 2.2 给出两种启动方式下的强大数律 {{< math >}}S_n/n\to\theta{{< /math >}}，以及减去各自实际期望、除以 {{< math >}}\sqrt n{{< /math >}} 后的二维布朗运动型函数极限。命题 2.3 引入累计核尾

{{< math display="block" >}}
B_n=\sum_{j\ge1}\min(j,n)\alpha_j .
{{< /math >}}

若 {{< math >}}B_n=o(\sqrt n){{< /math >}}，空历史下仍可用 {{< math >}}\lfloor ns\rfloor\theta{{< /math >}} 代替实际期望。若再有 {{< math >}}\phi(0)>0{{< /math >}}，并且所有非负区间上的割线斜率都有共同的严格正下界，这个核尾条件也是获得同一布朗极限的必要条件。

**方法与证明思路**　把两个系统放在相同的泊松随机测度上，让各自的强度决定接纳哪些事件。缺失历史对第几步产生影响，取决于核的滞后长度。逐步累加后，滞后 {{< math >}}j{{< /math >}} 的权重恰好出现 {{< math >}}\min(j,n){{< /math >}} 次。

**与研究主线的关联**　核可求和足以配合收缩条件控制长期平均。要把平稳均值直接用于波动分析，还要比较累计记忆误差和平方根尺度。

**值得进一步研究的问题**　本期提问，在累计核尾恰好与平方根同阶时，能否从核尾的渐近常数直接读出中心化偏差曲线？

## 本期观察

两篇分支论文都需要说明哪些随机信息已经固定。前者固定驱动跳跃来比较两条解路径，后者固定抽样条件来计算谱系密度。两篇 Hawkes 论文则提醒我们，即使两种启动方式有相同的长期平均，也得单独检查有限时间的期望偏差。

## 阅读建议

1. 对读第一篇定理 1.2 和注记 1.3，区分路径分离与概率律唯一。
2. 先从第二篇式 (1) 算出两种样本数，再回到定理 1.1 看祖先关系如何限制抽样时刻。
3. 将第三篇定理 2.3 与第四篇命题 2.3 并读，比较减去实际期望和平稳均值需要的条件。
