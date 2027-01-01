---
title: "Math 每日速递 · 2027-01-02"
date: 2027-01-02T03:52:31+08:00
description: "分支游走中的地点耗竭、随机环境下首次分裂的临界窗口与分数积分电报过程的高斯极限。"
categories: ["Math"]
tags: ["math.PR", "分支过程", "分支随机游走", "非马尔可夫过程", "长程依赖"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，均已核对预印本全文。更快的繁殖为什么反而会令种群灭绝？当种群异常小时，第一次分裂通常推迟了多久？第三篇从一个只有两种速度的信号出发，解释积分核怎样让久远的历史影响今天的位移。

## 今日论文

### Branching random walk with site exhaustion

{{< paper-meta authors="Andreas Mignon, Alexandre Stauffer" source="arXiv 预印本" date="2026-12-31 · v1" arxiv="2612.50288" fulltext="https://arxiv.org/pdf/2612.50288v1" fulltextLabel="全文 v1" directions="分支过程、非马尔可夫过程" >}}

**研究问题与背景**　一个地点每多接纳一个粒子，后来的粒子就更难在那里活下去。快速繁殖既能增加向外扩散的机会，也会加速耗尽脚下的资源。哪一种效应占上风？

**核心模型与数学设定**　从原点一个粒子开始，在无限有界度图上以速率 1 作简单随机游走，以速率 {{< math >}}\lambda>0{{< /math >}} 一分为二。地点 {{< math >}}v{{< /math >}} 的计数 {{< math >}}\Psi_t(v){{< /math >}} 从初始粒子数起算，每发生一次出生或跳入就加一，粒子离开时不扣减。该点每个粒子的死亡率为 {{< math >}}\rho\Psi_t(v)^\alpha{{< /math >}}，其中 {{< math >}}\rho,\alpha>0{{< /math >}}。以下假设伯努利点渗流阈值满足 {{< math >}}0<p_c(G)<1{{< /math >}}。

**主要定理或理论结果**　定理 1 表明，固定 {{< math >}}\rho{{< /math >}}，当繁殖率充分大时，{{< math >}}\alpha<1{{< /math >}} 给出正的全局生存概率，{{< math >}}\alpha>1{{< /math >}} 则几乎必然灭绝。后一个区间仍可能出现生存。定理 2 给出有限的 {{< math >}}\lambda_1{{< /math >}}，对任意 {{< math >}}\alpha>1{{< /math >}} 和有限的 {{< math >}}\lambda_2>\lambda_1{{< /math >}}，只要 {{< math >}}\rho{{< /math >}} 充分小，整个 {{< math >}}[\lambda_1,\lambda_2]{{< /math >}} 上都有正生存概率。另一方面，{{< math >}}\lambda\le\rho{{< /math >}} 时由临界或次临界分支比较可知必然灭绝。三段合起来说明生存概率可以随繁殖率非单调变化。

**方法与证明思路**　作者把一个地点能否在资源耗竭前向邻点送出粒子转化为渗流问题。次线性耗竭时，能向外传播的好点可以连成无限簇。超线性耗竭且繁殖过快时，能够跳出的地点可由次临界点渗流控制。

**与研究主线的关联**　死亡率记住了整个种群的到访史。定理 7 还证明，每个固定地点几乎必然最终永久空置。因此，种群即使全局生存，也必须不断向新地点扩展。

**值得进一步研究的问题**　本期提出，在超线性耗竭下，固定一个允许生存的 {{< math >}}\rho{{< /math >}}，使生存概率为正的繁殖率集合是否一定是单个区间？


---

### Sharp lower deviations and the first split time for branching processes in a random environment

{{< paper-meta authors="Panyi Chen, Mei Zhang" source="arXiv 预印本" date="2026-12-31 · v1" arxiv="2612.50139" fulltext="https://arxiv.org/pdf/2612.50139v1" fulltextLabel="全文 v1" directions="分支过程、随机环境" >}}

**研究问题与背景**　超临界种群到了第 {{< math >}}n{{< /math >}} 代仍然很小，可能是最初很久都只有一个个体，也可能是连续遇到了不利环境。论文通过首次分裂时间量化两种机制怎样共同作用。

**核心模型与数学设定**　从 {{< math >}}Z_0=1{{< /math >}} 出发，各代环境独立同分布。给定首代环境，记子代概率为 {{< math >}}p_j{{< /math >}}，均值为 {{< math >}}m_0{{< /math >}}。假设 {{< math >}}p_0=0{{< /math >}} 几乎处处，{{< math >}}P(0<p_1<1)>0{{< /math >}}，{{< math >}}\log m_0{{< /math >}} 非格且方差有限、严格为正，并对某个 {{< math >}}\eta>0{{< /math >}} 有 {{< math >}}\mathbb E[Z_1^{1+\eta}/m_0]<\infty{{< /math >}}。令 {{< math >}}r>0{{< /math >}} 满足 {{< math >}}\mathbb E[m_0^{-r}]=\mathbb E[p_1]{{< /math >}}，以 {{< math >}}m_0^{-r}{{< /math >}} 为权重归一化后，记 {{< math >}}\log m_0{{< /math >}} 的均值和标准差为 {{< math >}}\theta_r,\sigma_r{{< /math >}}。

**主要定理或理论结果**　设 {{< math >}}D_n=\{Z_n\le e^{t_n}\}{{< /math >}}，取 {{< math >}}t_n=n\theta_r+u\sqrt n+o(\sqrt n){{< /math >}}，其中 {{< math >}}u{{< /math >}} 固定。定理 1.1 给出对环境和繁殖同时平均后的渐近式 {{< math >}}P(D_n)\sim C_*(\mathbb E[p_1])^n e^{rt_n}\Phi(-u/\sigma_r){{< /math >}}，其中 {{< math >}}\Phi{{< /math >}} 为标准正态分布函数，{{< math >}}C_*{{< /math >}} 为文中常数。令 {{< math >}}\tau=\inf\{k\ge1:Z_k\ge2\}{{< /math >}}。推论 1.1 表明，对 {{< math >}}y\ge0{{< /math >}}，{{< math >}}P(\tau>y\sqrt n\mid D_n)\to\Phi(-(u+\theta_r y)/\sigma_r)/\Phi(-u/\sigma_r){{< /math >}}。在窗口中心，极限是尺度为 {{< math >}}\sigma_r/\theta_r{{< /math >}} 的半正态分布。

**方法与证明思路**　作者按首次分裂的代数分解事件。分裂前每代只有一个个体，分裂后至少有两个个体，因而能对后一段使用更强的负矩估计。对倾斜环境下的局部概率作一致估计后，再对分裂时刻求和。

**与研究主线的关联**　同一高斯尾既修正种群下偏差概率，又给首次分裂的条件分布提供归一化因子。只看指数衰减率会遗漏这一联系。

**值得进一步研究的问题**　本期提出，若环境有短程相关性，窗口中心是否还能通过倾斜环境的长期平均来定位？


---

### Dependence structure and scaling limit of the Riemann-Liouville integrated telegraph process

{{< paper-meta authors="Alessandra Meoli" source="arXiv 预印本" date="2026-12-31 · v1" arxiv="2612.50853" fulltext="https://arxiv.org/pdf/2612.50853v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、长程依赖" >}}

**研究问题与背景**　两态电报信号只记录当前方向。对它作分数积分后，即便两个粒子在各个方向停留的总时长相同，停留的先后顺序仍会改变位移。

**核心模型与数学设定**　信号 {{< math >}}Y{{< /math >}} 从 {{< math >}}+1{{< /math >}} 出发，在 {{< math >}}+1{{< /math >}} 和 {{< math >}}-1{{< /math >}} 之间交替，各段停留时间独立，指数速率分别为正数 {{< math >}}\lambda_0,\lambda_1{{< /math >}}。定义 {{< math >}}X_1^\alpha(t)=\Gamma(\alpha)^{-1}\int_0^t(t-s)^{\alpha-1}Y(s)\,ds{{< /math >}}。下标记录初始方向。

**主要定理或理论结果**　定理 8 和推论 9 表明，当 {{< math >}}1/2<\alpha<1{{< /math >}} 时，中心化过程 {{< math >}}T^{1/2-\alpha}(X_1^\alpha(Tt)-\mathbb E X_1^\alpha(Tt)){{< /math >}} 在带一致范数的 {{< math >}}C([0,1]){{< /math >}} 中依分布收敛到 {{< math >}}\sigma\Gamma(\alpha)^{-1}\int_0^t(t-s)^{\alpha-1}dB_s{{< /math >}}。这里 {{< math >}}B{{< /math >}} 为标准布朗运动，{{< math >}}\sigma^2=8\lambda_0\lambda_1/(\lambda_0+\lambda_1)^3{{< /math >}}。

**方法与证明思路**　先截去靠近积分上端的奇异核，用交替过程的极限定理处理剩余部分，再以二阶矩估计控制截断误差。高阶增量矩界给出紧性，才把有限维收敛提升为连续路径空间上的收敛。

**与研究主线的关联**　推论 7 固定早期时刻 {{< math >}}s>0{{< /math >}}，考察与远期时刻 {{< math >}}t{{< /math >}} 的相关系数。其幂衰减指数在 {{< math >}}0<\alpha<1/2{{< /math >}} 时为 {{< math >}}1-\alpha{{< /math >}}，在 {{< math >}}1/2<\alpha<1{{< /math >}} 时为 {{< math >}}1/2{{< /math >}}。临界点有对数修正，不能直接套用两侧的纯幂律。

**值得进一步研究的问题**　作者在结语中提出临界情形的归一化问题。此时方差按对数增长，但核在上端已不平方可积，前述高斯积分论证无法直接沿用。

## 本期观察

前两篇都把种群大小之外的量放到分析中心。地点的累计到访次数决定下一刻的死亡率，首次分裂的时刻则帮助解释一次罕见的低增长事件。第三篇给出了另一种记忆机制，历史信息由积分核连续加权。

## 阅读建议

- 关注生存相变，可对照第一篇定理 1、2、7，注意固定参数的次序和局部灭绝的含义。
- 关注随机环境，可把第二篇式 (11) 的高斯因子与推论 1.1 的条件尾概率并排阅读。
- 关注函数极限，可从第三篇推论 9 的紧性证明回看核的平方可积条件。
