---
title: "Math 每日速递 · 2026-12-03"
date: 2026-12-03T03:55:12+08:00
description: "三篇论文：象随机游走的分数布朗极限、粗糙 Heston 的路径非唯一性，以及随机环境分支过程的祖先均值恢复相变。"
categories: ["Math"]
tags: ["math.PR", "非马尔可夫过程", "自相互作用随机游走", "分支过程"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，分别考察记忆如何改变极限过程、解的唯一性和观测所需的样本规模。最近邻象随机游走如何产生具有长程依赖的分数布朗运动？粗糙方差模型即使确定了分布，同一噪声是否仍能产生不同轨道？随机环境中的种群虽然给出无偏观测，为什么平均值仍可能只恢复祖先均值的一部分？以下核对了三篇预印本的主要定理、模型条件与证明思路。

## 今日论文

### Elephant random walks and fractional Brownian motions

{{< paper-meta
  authors="Yuzaburo Nakano"
  source="arXiv 预印本"
  date="2026-12-01 · v1"
  arxiv="2612.01525"
  fulltext="https://arxiv.org/html/2612.01525v1"
  fulltextLabel="全文 v1"
  directions="自相互作用随机游走、非马尔可夫过程"
>}}

**研究问题与背景。** 经典象随机游走的扩散区间产生噪声强化布朗运动，超扩散区间则通常出现非高斯极限。本文改变抽取历史步长的分布与随时间变化的记忆参数，研究最近邻步长仍为正负一的游走，能否以分数布朗运动作为路径空间极限。

**核心模型与数学设定。** 在无漂移情形，每一步先按确定性概率阵列 {{< math >}}\mu_{n,k}{{< /math >}} 选取过去的增量，再以概率 {{< math >}}p_n{{< /math >}} 复制、以其余概率反向，记 {{< math >}}\alpha_n=2p_n-1{{< /math >}}。定理 3.1 固定 {{< math >}}0<\gamma<1/2{{< /math >}}，定义

{{< math display="block" >}}
u_n=\frac{\Gamma(n-\gamma)}{\Gamma(n)\Gamma(1-\gamma)},\qquad v_n=\frac{\gamma}{n}u_n.
{{< /math >}}

这里用 {{< math >}}u_n,v_n{{< /math >}} 分别表示原文式 (3.1) 的两个确定性序列，以免与概率阵列混淆。具体记忆规则是

{{< math display="block" >}}
\alpha_n=\frac{\sum_{k=1}^{n}u_kv_{n+1-k}}{u_{n+1}},\qquad
\mu_{n,k}=\frac{u_kv_{n+1-k}}{\sum_{j=1}^{n}u_jv_{n+1-j}}.
{{< /math >}}

**主要定理或理论结果。** 定理 3.1 证明，上述规则确实定义合法游走，且 {{< math >}}S_{\lfloor nt\rfloor}/\sqrt{\operatorname{Var}(S_n)}{{< /math >}} 在带 Skorokhod 拓扑的 {{< math >}}D[0,1]{{< /math >}} 中依分布收敛到标准分数布朗运动，Hurst 参数为 {{< math >}}H=\gamma+1/2\in(1/2,1){{< /math >}}。定理 3.2 则使用 {{< math >}}\alpha_n=\sum_{k=1}^{n}v_k{{< /math >}} 和仅依赖滞后的归一化权重 {{< math >}}\mu_{n,k}\propto v_{n+1-k}{{< /math >}}，得到 Riemann–Liouville 分数布朗运动。两种极限不能混称：后者一般没有平稳增量。这些结论针对给定记忆阵列，不能推广为所有象随机游走都收敛到分数布朗运动。

**方法与证明思路。** 命题 2.4 将中心化位移精确表示为创新鞅差的离散 Volterra 积分。一般极限定理 3.4 要求最大单项权重经归一化后消失、条件协方差收敛，以及离散核增量的平方和满足一致幂次控制；前两项导出有限维高斯极限，后一项用于紧性。两类分数布朗极限通过显式核渐近落实这些条件。

**与研究主线的关联。** 这是自相互作用游走与非马尔可夫高斯过程之间的直接构造。关键不只是增加记忆强度，还在于历史抽样权重的滞后结构：它决定极限保留何种长程依赖。

**值得进一步研究的问题。** 本期提出：对上述确定性记忆阵列作小扰动后，哪些核收敛与紧性条件能够保留？这可用于区分分数布朗极限的稳定性与特殊精确参数带来的现象。

---

### Pathwise Nonuniqueness in the Rough Heston Model

{{< paper-meta
  authors="Eyal Neuman"
  source="arXiv 预印本"
  date="2026-12-01 · v1"
  arxiv="2612.02277"
  fulltext="https://arxiv.org/html/2612.02277v1"
  fulltextLabel="全文 v1"
  directions="非马尔可夫过程"
>}}

**研究问题与背景。** 粗糙 Heston 模型的方差方程属于仿射 Volterra 方程，已知的弱存在性与依分布唯一性确定了它的分布。但路径唯一性要求更强：在同一概率空间，给定同一布朗运动和初值，两个解必须几乎必然处处相同。本文针对这一问题给出非唯一构造。

**核心模型与数学设定。** 方差过程满足

{{< math display="block" >}}
\begin{aligned}
V_t={}&v_0+\kappa\int_0^t K_\alpha(t-s)(\theta-V_s)\,ds\\
&+\sigma\int_0^t K_\alpha(t-s)\sqrt{V_s}\,dB_s,\\
K_\alpha(t)={}&\frac{t^{\alpha-1}}{\Gamma(\alpha)}.
\end{aligned}
{{< /math >}}

定理 1.1 假定 {{< math >}}\alpha\in(1/2,1){{< /math >}}、{{< math >}}v_0,\kappa,\theta,\sigma>0{{< /math >}}，讨论连续、非负、适应的解。这里的 {{< math >}}\alpha{{< /math >}} 是核的阶数，对应粗糙参数 {{< math >}}H=\alpha-1/2{{< /math >}}，不是上一文的记忆参数。

**主要定理或理论结果。** 定理 1.1 陈述：对任意有限时域 {{< math >}}T>0{{< /math >}}，存在一个满足所需条件的滤过概率空间及其布朗运动，在其上可以构造同一初始方差、同一驱动噪声的两个上述解 {{< math >}}X,Y{{< /math >}}，满足

{{< math display="block" >}}
\mathbb P\!\left(\sup_{0\le t\le T}|X_t-Y_t|>0\right)>0.
{{< /math >}}

因此路径唯一性失败；这不与依分布唯一性矛盾，也不是说任意预先指定的概率空间上都已经构造出两个解。原文同时将结论传递到价格与方差噪声相关系数位于 {{< math >}}[-1,1]{{< /math >}} 的完整模型。这里不把正参数结论延伸到退化边界参数。

**方法与证明思路。** 作者用脉冲移民近似常数移民项，将一个过程分解成移民的贡献，再用偏向某个移民生长的测度变换形成分离。关键是控制另一个过程从零边界再次变正的条件概率：原文式 (1.2) 在远离零时刻的紧区间上给出统一的小时间幂次上界，来自分数 Riccati 方程的奇异极限。随后建立不随脉冲网格消失的分离概率，并通过子序列弱极限得到共同布朗噪声下的两个解。

**与研究主线的关联。** 奇异记忆核改变了平方根扩散系数在经典 CIR 方程中的路径唯一性图景。对历史依赖动力学，确定边际分布或仿射变换并不足以确定同噪声耦合下的轨道。

**值得进一步研究的问题。** 本期提出：常用指数和核近似所产生的路径耦合，在奇异核极限中究竟选择何种解？这一问题应与弱收敛、依概率收敛分开研究，不能仅凭路径非唯一性否定所有数值分布近似。

---

### Phase Transitions for the Ancestral Limit in Replicated Branching Processes in Random Environments

{{< paper-meta
  authors="Xiaoran Jiang、Anand N. Vidyashankar"
  source="arXiv 预印本"
  date="2026-11-30 · v1；12月2日公告"
  arxiv="2612.00563"
  fulltext="https://arxiv.org/html/2612.00563v1"
  fulltextLabel="全文 v1"
  directions="分支过程"
>}}

**研究问题与背景。** 若观测多个独立种群的晚期规模，能否恢复它们的祖先平均数量？单次观测的期望可以正确，但随机环境造成的少数巨大种群可能主导均值。论文研究重复观测数随世代数增长时，平均值和波动极限如何改变。

**核心模型与数学设定。** 每个重复种群是独立同分布随机环境中的分支过程，不同重复之间的环境也独立。初始祖先数为正整数值且与环境独立；给定环境后，后代数条件独立。假设 2.1 要求初始种群及一代后代数有有限二阶矩、环境后代均值 {{< math >}}m_0{{< /math >}} 满足 {{< math >}}\mathbb E m_0^{-2}<\infty{{< /math >}}、{{< math >}}\mathbb E\log m_0>0{{< /math >}} 且非退化，允许灭绝。记 {{< math >}}m^*=\mathbb E m_0{{< /math >}}、{{< math >}}m_A=\mathbb E Z_0{{< /math >}}，并假定祖先均值为正。对末端窗口 {{< math >}}[\tau_n,n]{{< /math >}}，定义

{{< math display="block" >}}
X_{n,j}=\frac{\sum_{\ell=\tau_n}^{n}Z_{\ell,j}}{\sum_{\ell=\tau_n}^{n}(m^*)^\ell},\qquad
A_n=\frac1{J_n}\sum_{j=1}^{J_n}X_{n,j}.
{{< /math >}}

这是使用真实 {{< math >}}m^*{{< /math >}} 的 oracle 统计量，并未把未知均值替换为估计值。各代均有 {{< math >}}\mathbb E A_n=m_A{{< /math >}}。

**主要定理或理论结果。** 设窗口长度 {{< math >}}n-\tau_n{{< /math >}} 趋于固定非负整数或无穷，重复数 {{< math >}}J_n\to\infty{{< /math >}}。定义 {{< math >}}\psi(s)=\log\mathbb E m_0^s-s\log m^*{{< /math >}}、{{< math >}}h(s)=s\psi'(s)-\psi(s){{< /math >}}、{{< math >}}\sigma_1^2=\psi''(1){{< /math >}}。定理 5.7 在 {{< math >}}n^{-1}\log J_n\to h(1){{< /math >}} 且

{{< math display="block" >}}
\frac{\log J_n-nh(1)}{\sigma_1\sqrt n}\longrightarrow\theta
{{< /math >}}

时给出 {{< math >}}A_n\to m_A\Phi(\theta){{< /math >}}（依概率），其中 {{< math >}}\Phi{{< /math >}} 是标准正态分布函数，允许 {{< math >}}\theta=\pm\infty{{< /math >}}。特别地，在临界中心 {{< math >}}\log J_n=nh(1)+o(\sqrt n){{< /math >}}，极限为祖先均值的一半。无偏性与此结论相容，因为不能在缺少一致可积性的情况下交换期望与极限。定理 6.13 进一步描述内部指数增长区间 {{< math >}}0<\ell<h(2-){{< /math >}}（{{< math >}}\ell=\lim n^{-1}\log J_n{{< /math >}}）：在 {{< math >}}h(1){{< /math >}} 以下平均值趋零、以上恢复祖先均值；非高斯稳定波动结论另需假设 4.4 的非格点条件，不能只保留二阶矩假设。

**方法与证明思路。** 精确分解把归一化观测写成环境乘积与包含分支鞅、末端窗口的随机因子之积。环境指数倾斜和分块方法控制两者依赖，得到尖锐尾概率，再用三角阵列极限定理分析多次重复之和。临界均值恢复比例由一阶大小偏置下的高斯过渡给出，窗口与分支贡献进入尾常数。

**与研究主线的关联。** 本文直接研究随机环境分支过程的极限理论：环境大偏差与重复观测增长率的竞争决定何时看得到维持期望的稀有巨大种群。结论依赖不同重复间环境独立，不能直接套用于共享同一环境的多个种群。

**值得进一步研究的问题。** 本期提出：将 oracle 归一化中的 {{< math >}}m^*{{< /math >}} 换成估计值后，估计误差如何影响临界窗口？尤其需要控制它经过世代数放大后是否改变 {{< math >}}\sqrt n{{< /math >}} 级过渡，而不能直接宣称本文已解决统计估计问题。

## 阅读建议

- 关注象随机游走：先读定理 3.1、3.2，再比较两种记忆阵列对应的极限核。
- 关注随机 Volterra 方程：先读粗糙 Heston 定理 1.1，并沿零边界估计理解分离构造。
- 关注分支过程：先读观测量定义与定理 5.7，区分无偏、一致性及波动极限所需条件。
