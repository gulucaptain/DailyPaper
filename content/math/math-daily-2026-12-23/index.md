---
title: "Math 每日速递 · 2026-12-23"
date: 2026-12-23T03:58:25+08:00
description: "四篇论文讨论一次强化游走的扩散极限、分数布朗运动的持久性、超布朗运动的高峰与保体积随机流的指数增长。"
categories: ["Math"]
tags: ["math.PR", "自相互作用随机游走", "非马尔可夫过程", "分支过程", "随机流"]
draft: false
showToc: true
tocopen: true
---

本期精选四篇论文，分别考察**走过的边、过去的轨道、分支形成的高峰和噪声引起的拉伸**。前两篇问，记忆何时仍允许布朗扩散，又怎样改变长时间不越界的概率？后两篇把局部信息与整体行为联系起来，从单点尾概率读出空间最大值，从噪声场的几何性质判断轨道是否指数分离。

## 今日论文

### Transience and diffusion for once-reinforced random walk on periodic lattices

{{< paper-meta authors="Andrea Collevecchio, Pierre Tarrès" source="arXiv 预印本" date="2026-12-19 · v1" arxiv="2612.32408" fulltext="https://arxiv.org/html/2612.32408v1" fulltextLabel="全文 v1" directions="自相互作用随机游走、一次强化" >}}

**研究问题与背景**　走过的边更容易被再次选中，游走便会受到自身历史的吸引。即使这种偏好很弱，要证明游走能逃向远方，也得控制它与整段过去的相遇。作者把弱强化下的暂留性与扩散极限推进到四维和五维。

**核心模型与数学设定**　每条边起始权重为一，第一次沿任一方向穿过后变成 {{< math >}}1/a{{< /math >}}，此后保持不变。每步按邻边权重比例选择方向。周期格的秩为 {{< math >}}d\ge4{{< /math >}}，并要求式 (1.1) 中各对称变换的线性部分只有零向量这个公共不动向量。最近邻整数格通过中心反射满足该条件。

**主要定理**　定理 1.1 给出依赖格子的 {{< math >}}a_G\in(0,1){{< /math >}}。当 {{< math >}}a_G\le a\le1{{< /math >}}，任意有限预强化边集 {{< math >}}H{{< /math >}} 都给出暂留游走。从顶点 {{< math >}}v{{< /math >}} 出发，访问胞元 {{< math >}}x{{< /math >}} 的期望次数至多为 {{< math >}}C_G a^{-|H|}(1+|x-\pi v|)^{-2}{{< /math >}}，其中 {{< math >}}\pi v{{< /math >}} 是起点的胞元坐标。当 {{< math >}}H=\varnothing{{< /math >}}，将胞元位移按时间 {{< math >}}n{{< /math >}}、空间 {{< math >}}\sqrt n{{< /math >}} 缩放并线性插值，所得过程在紧时间区间一致收敛的拓扑下依分布趋于协方差正定的布朗运动。

**方法与证明思路**　作者把游走与渗流簇上的运动比较，在重新出发时作测度变换。关键是按距离给过去访问过的区域加权，控制它对未来路径的累积影响。这个估计使四维情形也能纳入归纳。

**与研究主线的关联**　一次强化把记忆保存在边集里。定理分别量化了有限初始记忆对访问次数的影响，以及从空边集出发时的大尺度波动。

**值得进一步研究的问题**　本期提问，固定一个有限的非空预强化边集，能否证明扩散矩阵与空边集时相同？

---

### Sharp persistence asymptotics for fractional Brownian motion

{{< paper-meta authors="Enkelejd Hashorva, Svyatoslav Novikov" source="arXiv 预印本" date="2026-12-20 · v1" arxiv="2612.33510" fulltext="https://arxiv.org/html/2612.33510v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、持久性" >}}

**研究问题与背景**　分数布朗运动在很长一段时间内始终不越过高度一的概率有多小？只知道对数衰减指数，还无法判断除以相应幂函数后是否有正的有限极限。

**核心模型与数学设定**　令 {{< math >}}B{{< /math >}} 为双侧标准分数布朗运动，Hurst 指数 {{< math >}}H\in(0,1){{< /math >}}。记 {{< math >}}p(L,T)=\mathbb P(\sup_{-L\le t\le T}B(t)\le1){{< /math >}}，并令 {{< math >}}m=\min(H,1-H){{< /math >}}。

**主要定理**　定理 1.1 给出 {{< math >}}p(0,T)=C_H T^{H-1}(1+O(T^{-m})){{< /math >}}，其中 {{< math >}}0<C_H<\infty{{< /math >}}。固定 {{< math >}}\tau>0{{< /math >}}，令 {{< math >}}L=\tau T^\alpha{{< /math >}}，其中 {{< math >}}0\le\alpha\le1{{< /math >}}。此时衰减指数为 {{< math >}}1-H+\alpha H{{< /math >}}。在内部区间 {{< math >}}0<\alpha<1{{< /math >}}，首项系数为 {{< math >}}K_H\tau^{-H}{{< /math >}}，相对误差为 {{< math >}}O(T^{-m\min(\alpha,1-\alpha)}){{< /math >}}。两个端点的相对误差均为 {{< math >}}O(T^{-m}){{< /math >}}，首项系数须按端点公式理解。

**方法与证明思路**　把时间离散化后，不越界要求高斯向量的每个坐标都低于给定上界。附录 A 构造这种条件分布的三角耦合，用逐坐标的比较处理新增观测点对原有约束的影响。

**与研究主线的关联**　除 {{< math >}}H=1/2{{< /math >}} 外，过去与未来的增量存在相关性。左侧窗口从固定长度增长到与右侧同阶时，衰减指数从 {{< math >}}1-H{{< /math >}} 变为一。

**值得进一步研究的问题**　本期提问，若左窗口只按对数增长，能否得到带有显式对数修正的持久性渐近式？

---

### Spatial extremes and high peaks of one-dimensional super-Brownian motion

{{< paper-meta authors="Jieliang Hong" source="arXiv 预印本" date="2026-12-21 · v1" arxiv="2612.33884" fulltext="https://arxiv.org/html/2612.33884v1" fulltextLabel="全文 v1" directions="分支过程、空间极值" >}}

**研究问题与背景**　固定一个时刻，把观测区间不断扩大。一维超布朗运动的最高密度会怎样增长？邻近位置可能共享祖先，单点出现高峰的概率还不足以保证大区间里一定能找到高峰。

**核心模型与数学设定**　初始测度为 {{< math >}}q\,dx{{< /math >}}，其中 {{< math >}}q>0{{< /math >}}。空间运动的生成元为 {{< math >}}\tfrac12\partial_{xx}{{< /math >}}，分支机制为 {{< math >}}\psi(\lambda)=\lambda^2/2{{< /math >}}。以 {{< math >}}u(t,x){{< /math >}} 表示密度，固定 {{< math >}}t>0{{< /math >}}，记 {{< math >}}M_t(R)=\sup_{|x|\le R}u(t,x){{< /math >}}。

**主要定理**　定理 1.1 找到与初始常密度无关的常数 {{< math >}}\rho\in[(4\pi)^{-1/2},(2\pi)^{-1/2}]{{< /math >}}。单点尾概率满足 {{< math >}}-\sqrt t\log\mathbb P(u(t,0)>y)/y\to1/\rho{{< /math >}}，其中 {{< math >}}y\to\infty{{< /math >}}。几乎必然有 {{< math >}}M_t(R)/(\sqrt t\log R)\to\rho{{< /math >}}。对所有 {{< math >}}a>0{{< /math >}}，满足 {{< math >}}x\ge e{{< /math >}} 且 {{< math >}}u(t,x)\ge a\sqrt t\log x{{< /math >}} 的点集，其宏观 Hausdorff 维数为 {{< math >}}(1-a/\rho)_+{{< /math >}}。当 {{< math >}}a>\rho{{< /math >}} 时，该集合还有界。

**方法与证明思路**　作者从单位初始密度、单位时刻的单点累积量入手。将第 {{< math >}}n{{< /math >}} 阶累积量除以 {{< math >}}n!{{< /math >}} 再取 {{< math >}}n{{< /math >}} 次方根，极限正是上述常数。单点尾率给出候选高度，空间下界还要证明相隔足够远的位置能提供足够多的高峰。

**与研究主线的关联**　二次分支塑造了密度的单点大偏离。这里同一个常数还决定高峰在大尺度上的稀疏程度。

**值得进一步研究的问题**　本期提问，若初始密度在两个正常数之间周期振荡，最大值的首阶常数是否保持不变？

---

### Lyapunov exponents of volume-preserving stochastic flows: quantitative lower bounds and positivity criteria

{{< paper-meta authors="Zhenxin Liu, Ziting Liu, Lixin Zhang" source="arXiv 预印本" date="2026-12-19 · v1" arxiv="2612.31843" fulltext="https://arxiv.org/html/2612.31843v1" fulltextLabel="全文 v1" directions="随机流、Lyapunov 指数" >}}

**研究问题与背景**　保体积意味着局部膨胀与收缩相互抵消，却仍允许某些方向指数拉伸。只知道噪声向量场，能否保证无论怎样选取无散漂移，最大 Lyapunov 指数都严格为正？

**核心模型与数学设定**　在维数 {{< math >}}n\ge2{{< /math >}} 的紧致连通无边界光滑黎曼流形上，考虑光滑无散漂移和光滑无散噪声场驱动的 Stratonovich 方程。各独立布朗驱动的系数含因子 {{< math >}}\sqrt\epsilon{{< /math >}}。式 (2.4) 要求仅由噪声场在单位切丛上的提升生成的 Lie 代数，在每一点张成该处整个切空间。

**主要定理**　定理 3.7 对任意上述漂移及 {{< math >}}\epsilon>0{{< /math >}} 给出 {{< math >}}\lambda_1^\epsilon\ge 2\epsilon\rho/n{{< /math >}}。这里的 {{< math >}}\rho{{< /math >}} 由提升噪声场决定，与上一篇常数无关。在强 Hörmander 条件下，{{< math >}}\rho>0{{< /math >}}、不存在使全部噪声场同时成为 Killing 场的光滑黎曼度量、提升噪声流没有共同不变概率测度，以及对所有上述漂移和噪声强度最大指数均为正，四者等价。

**方法与证明思路**　作者同时追踪位置与归一化切向量。式 (3.18) 把下界写成单位切丛上的变分问题，在平方积分为一的光滑实函数中，最小化各提升方向导数加半散度修正后的平方积分之和。零能量情形把问题转化为寻找共同不变结构。

**与研究主线的关联**　这个随机流判据区分了由噪声本身保证的拉伸和可能依赖漂移的拉伸。若下界为零，不能据此断言给定漂移的指数等于零。

**值得进一步研究的问题**　本期提问，当一族噪声场逐渐接近共同保距的情形，能量下界会以怎样的速度退化？

## 本期观察

前两篇都研究历史依赖，却选择了不同的观测量。一次强化游走在弱强化下仍有布朗尺度的典型波动，分数布朗运动的研究则量化整条路径避开障碍的罕见事件。后两篇分别从单点累积量和切向量演化出发，把局部信息转化为空间或时间上的渐近估计。

## 阅读建议

- 研究自相互作用游走，可先比较第一篇定理 1.1 的前两项，注意预强化边集的限制。
- 研究非马尔可夫过程，可在第二篇定理 1.1 中分别代入固定左窗口和等长双侧窗口。
- 研究分支极值，可将第三篇式 (1.5) 的尾率代入式 (1.3) 的峰值门槛，再看式 (1.7) 的维数为何线性下降。
