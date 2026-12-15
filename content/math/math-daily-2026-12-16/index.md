---
title: "Math 每日速递 · 2026-12-16"
date: 2026-12-16T03:55:19+08:00
description: "三篇论文分别追踪最左粒子的祖先、双象游走的记忆来源，以及乘性分数噪声下的离散误差。"
categories: ["Math"]
tags: ["math.PR", "分支布朗运动", "自相互作用随机游走", "象随机游走", "非马尔可夫过程", "分数布朗运动"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，关注**路径的哪一段决定了最终结果**。最左粒子的祖先为什么先在右半轴停留？一头象反复借用伙伴过去的步子，会给位置方差增加多少？在分数噪声驱动的方程里，多保留一个网格区间内的噪声增量，能把逼近速度提高到什么程度？

## 今日论文

### Branching Brownian motion with increased branching rate on the half-line

{{< paper-meta authors="Pascal Hanigk, Lisa Hartung" source="arXiv 预印本" date="2026-12-14 · v1" arxiv="2612.22700" fulltext="https://arxiv.org/html/2612.22700v1" fulltextLabel="全文 v1" directions="分支过程、极值点过程" >}}

**研究问题与背景**　在原点左边分支较慢，右边分支较快。若要在给定时间内让某个后代尽量靠左，先向右走有一个潜在好处，即让更多后代有机会尝试一次罕见的长距离左移。

**核心模型与数学设定**　一维分支布朗运动从原点出发，非负半轴与负半轴的分支率满足 {{< math >}}\mu_+>2\mu_->0{{< /math >}}。按式 (1.1)，子代数至少为一，均值为二，二阶矩有限。记 {{< math >}}\lambda=\mu_+-\mu_-{{< /math >}}，{{< math >}}\rho_0=\sqrt{2\lambda}{{< /math >}}。将全部粒子的位置向右平移

{{< math display="block" >}}
m_\mu(t)=\frac{\mu_+}{\rho_0}t-\frac{3}{2\rho_0}\log t .
{{< /math >}}

**主要定理**　定理 1.2 证明，平移后的点过程在模糊拓扑下依分布收敛。给定由正半轴祖先路径构造的鞅极限变量 {{< math >}}\mathcal D{{< /math >}}，极限中的簇中心构成强度为 {{< math >}}C_*\mathcal D\rho_0 e^{\rho_0 x}\,dx{{< /math >}} 的泊松点过程。每个中心再独立附加一簇粒子，簇内相对位置来自低分支率系统中最小值的大偏差条件分布。

定理 1.4 把祖先从右向左的过渡定位在 {{< math >}}r_*t{{< /math >}} 附近，其中

{{< math display="block" >}}
r_*=\frac{\mu_+-2\mu_-}{2(\mu_+-\mu_-)} .
{{< /math >}}

对固定 {{< math >}}y{{< /math >}}，考察终点不高于 {{< math >}}-m_\mu(t)-y{{< /math >}} 的粒子。按定理的逐次极限，取足够大的 {{< math >}}K{{< /math >}} 和初始观察时刻后，祖先在过渡窗前保持非负，在窗后保持负值，窗口半宽为 {{< math >}}K\sqrt t{{< /math >}}。窗内可以多次过零。

**方法与证明思路**　先用多对一与多对二公式估计满足路径约束的粒子数及其二阶矩，再把前期留在右侧的粒子群与后期向左的大偏差分开处理。前者决定随机强度，后者决定簇内结构。

**与研究主线的关联**　该结果把分支过程的谱系和空间极值联系起来。即使只观察左端，极限强度仍保留右侧粒子群的随机性。

**值得进一步研究的问题**　本期提问，若让分支率之比随观察时间趋近二，右侧停留时长与窗口宽度变得可比时，应如何重新中心化？

---

### Step-reinforced random walks with two interacting elephants

{{< paper-meta authors="Rafik Aguech, Philippe Marchal" source="arXiv 预印本" date="2026-12-14 · v1" arxiv="2612.22070" fulltext="https://arxiv.org/pdf/2612.22070v1" fulltextLabel="PDF v1" directions="自相互作用随机游走、非马尔可夫过程" >}}

**研究问题与背景**　两名行走者都可以借用对方过去的步子，也可以独立迈出新的一步。如果其中一名完全独立，另一名还会因为反复抽到同一段历史而产生额外波动吗？

**核心模型与数学设定**　聚焦第 4.1 节的单向情形。第二名做简单对称随机游走。第一名以概率 {{< math >}}\beta{{< /math >}} 取独立新步，均值为 {{< math >}}\mu{{< /math >}}、方差为 {{< math >}}\sigma^2<\infty{{< /math >}}。否则从第二名走过的步子中均匀抽取一步，以概率 {{< math >}}p{{< /math >}} 照走，余下概率反向走。记 {{< math >}}\alpha=2p-1{{< /math >}}。

**主要定理**　定理 4.1(i) 给出第一名位置的中心极限定理。

{{< math display="block" >}}
\frac{S_n^{(1)}-n\beta\mu}{\sqrt n}
\ \xrightarrow{d}\ \mathcal N(0,\gamma^2),
\qquad
\gamma^2=1-\beta+\beta\sigma^2+\beta(1-\beta)\mu^2+2\alpha^2(1-\beta)^2 .
{{< /math >}}

最后一项正是位置极限方差与式 (24) 中补偿鞅方差系数的差。将照走概率从 {{< math >}}p{{< /math >}} 换成 {{< math >}}1-p{{< /math >}} 会改变记忆偏向的符号，却保持这项贡献不变。

**方法与证明思路**　式 (23) 中，给定历史的下一步均值为 {{< math >}}\beta\mu+\alpha(1-\beta)S_n^{(2)}/n{{< /math >}}。逐步减去条件均值得到鞅。对位置本身，作者利用式 (7) 的谱系分解，把追溯到同一个来源的步子分组，计算这些组在中心化后对波动的贡献。

**与研究主线的关联**　这是象随机游走中由伙伴历史产生的强化。即使伙伴各步独立，重复引用同一步也能使第一名的增量相关。

**值得进一步研究的问题**　本期提问，若抽取旧步时对较近的时刻赋予更高权重，记忆贡献还能否由一个显式的二阶矩公式给出？

---

### Singular Drifts and Multiplicative Fractional Noise: Euler and Milstein schemes

{{< paper-meta authors="Ke Song, Chengcheng Ling, Haiyi Wang, Sheng Wang" source="arXiv 预印本" date="2026-12-14 · v1" arxiv="2612.21290" fulltext="https://arxiv.org/html/2612.21290v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、强逼近" >}}

**研究问题与背景**　当漂移只有 Hölder 连续性时，直接用 Lipschitz 估计传播误差的办法失效。此时给 Euler 格式增加一项乘性噪声修正，还能提高精度吗？

**核心模型与数学设定**　这里选取论文覆盖的 {{< math >}}1/2<H<1{{< /math >}} 情形。在 {{< math >}}[0,1]{{< /math >}} 上考虑 {{< math >}}dX_t=b(X_t)\,dt+\sigma(X_t)\,dB_t^H{{< /math >}}，状态在 {{< math >}}\mathbb R^d{{< /math >}} 中，噪声积分按 Young 意义理解。假设 (1.4) 要求

{{< math display="block" >}}
b\in C^\alpha,\quad 1-\frac{1}{2H}<\alpha<1,\quad
\sigma\in C_b^3,\quad \sigma(x)\sigma(x)^\top\ge\lambda I_d\quad(\lambda>0).
{{< /math >}}

**主要定理**　取相同确定初值和相同噪声。定理 2.1 给出对每个 {{< math >}}p\ge2{{< /math >}} 的强误差上界。记 {{< math >}}E=C^{1/2}([0,1];L^p(\Omega)){{< /math >}}，分别以 {{< math >}}X^n,Y^n{{< /math >}} 表示 Euler 与 Milstein 近似，则

{{< math display="block" >}}
\|X-X^n\|_E\le Cn^{-(2H-1)},\qquad
\|X-Y^n\|_E\le Cn^{-\min(1/2+\alpha H,1)} .
{{< /math >}}

这里先对随机增量取矩范数，再度量时间正则性。例如 {{< math >}}H=3/4,\ \alpha=2/3{{< /math >}} 时，两项上界的阶分别为二分之一和一。

**方法与证明思路**　Euler 在网格左端冻结扩散系数。式 (1.6) 的 Milstein 修正通过扩散系数的导数保留区间内噪声增量的一阶影响。证明利用随机缝合估计累积误差，以处理漂移正则性不足的问题。

**与研究主线的关联**　分数布朗运动的相关增量让单步误差随历史变化。结果具体展示了噪声正则性和漂移正则性如何共同限制强逼近速度。

**值得进一步研究的问题**　本期提问，若只在某些方向有噪声，能否借助漂移在方向间传递的正则性，恢复部分强收敛阶？

## 本期观察

前两篇都按共同祖先组织随机量。分支布朗运动中，一个祖先可以留下多个相邻的极端粒子。双象游走中，一个旧步可以被反复引用。第三篇则保留单个网格区间内的变化，让近似过程更准确地跟随同一条噪声路径。

## 阅读建议

1. 对照第一篇式 (1.13) 和定理 1.4，区分停留时间比例与过渡窗口宽度。
2. 对照第二篇式 (23)–(25)，辨认位置和补偿鞅各自的方差。
3. 对照第三篇式 (1.5)–(1.6) 与定理 2.1，检查新增的积分项改变了哪个误差指数。
