---
title: "Math 每日速递 · 2026-12-09"
date: 2026-12-09T03:53:07+08:00
description: "三篇论文：大象随机游走的退出时间矩、Volterra 方程的路径非唯一性，以及守恒奇异 SPDE 的随机吸引子。"
categories: ["Math"]
tags: ["math.PR", "自相互作用随机游走", "非马尔可夫过程", "随机流"]
draft: false
showToc: true
tocopen: false
math: true
---

本期精选三篇论文，分别讨论记忆如何改变离开区间所需的时间、同一噪声能否唯一确定 Volterra 方程的路径，以及奇异随机方程的长期轨道落在怎样的随机集合中。阅读时需要区分三件事：典型时间尺度与期望的尺度、核函数的幂次与临界点上的慢变修正、原过程的粗糙性与减去共同噪声后的正则性。以下依据各篇 v1 全文介绍主要结果及其适用边界。

## 今日论文

### Escape times of the elephant random walk: moments, the critical constant, and the density of the limit at the origin

{{< paper-meta authors="Hanene Mohamed" source="arXiv 预印本" date="2026-12-05 · v1" arxiv="2612.09061" fulltext="https://arxiv.org/html/2612.09061v1" fulltextLabel="全文 v1" directions="自相互作用随机游走、非马尔可夫过程" >}}

**研究问题与背景。** 大象随机游走每一步随机回顾一次过去的步长，再以概率 {{< math >}}p{{< /math >}} 重复、以概率 {{< math >}}1-p{{< /math >}} 反向。论文研究它首次走到区间边界的时间。超扩散时，多数路径较早离开，但少数停留很久的路径能主导高阶矩，因此不能由典型尺度直接推出平均退出时间。

**核心模型与数学设定。** 令 {{< math >}}S_n{{< /math >}} 为一维位置，第一步向右的概率为任意 {{< math >}}q\in[0,1]{{< /math >}}，{{< math >}}a=2p-1{{< /math >}}，并定义

{{< math display="block" >}}
\tau_N=\inf\{n\geq1:|S_n|=N\}.
{{< /math >}}

本文重点是 {{< math >}}1/2<a<1{{< /math >}} 和临界情形 {{< math >}}a=1/2{{< /math >}}，即 {{< math >}}p>3/4{{< /math >}} 与 {{< math >}}p=3/4{{< /math >}}。在超扩散区间，已有结果给出 {{< math >}}S_n/n^a\to W{{< /math >}} 几乎必然；其密度在零点的值记作 {{< math >}}f_a(0){{< /math >}}，与初始偏向 {{< math >}}q{{< /math >}} 无关。尽管模型通过历史定义，位置过程本身满足

{{< math display="block" >}}
\mathbb P(X_{n+1}=1\mid\mathcal F_n)
=\frac12\left(1+\frac{aS_n}{n}\right),
{{< /math >}}

所以是时间非齐次马尔可夫链；“记忆游走”并不意味着在这个状态描述下完全没有马尔可夫结构。

**主要定理或理论结果。** 定理 1.5 对全部正阶矩给出三个区间：当 {{< math >}}0<r<a{{< /math >}}，

{{< math display="block" >}}
\mathbb E\tau_N^r\sim\mathbb E|W|^{-r/a}\,N^{r/a};
{{< /math >}}

当 {{< math >}}r=a{{< /math >}}，

{{< math display="block" >}}
\mathbb E\tau_N^a\sim2(2a-1)f_a(0)N\log N;
{{< /math >}}

当 {{< math >}}r>a{{< /math >}}，则 {{< math >}}\mathbb E\tau_N^r\sim f_a(0)J_{a,r}N^{2r+1-2a}{{< /math >}}。这里 {{< math >}}J_{a,r}{{< /math >}} 是论文用高斯桥存活轮廓定义的有限积分常数，而非任意拟合系数。具体地，令

{{< math display="block" >}}
Y_s^{t,x}=(s/t)^a x-s^a\int_s^t u^{-a}\,dB_u,
\qquad 0<s\leq t,
{{< /math >}}

{{< math >}}h_a(t,x)=\mathbb P(\sup_{0<s\leq t}|Y_s^{t,x}|<1){{< /math >}}，再令 {{< math >}}\Gamma_a(t)=t^{-a}\int_{-1}^1h_a(t,x)\,dx{{< /math >}}，则 {{< math >}}J_{a,r}=\int_0^\infty rt^{r-1}\Gamma_a(t)\,dt{{< /math >}}。低阶矩由极限变量控制，高阶矩受扩散时间尺度上的稀有存活路径支配，阈值阶数出现对数修正。

临界点上，定理 1.7 给出

{{< math display="block" >}}
\mathbb E\tau_N\sim\kappa\frac{N^2}{\sqrt{\log N}},
\qquad \kappa=\frac{J_{1/2,1}}{2\sqrt\pi}.
{{< /math >}}

文中的 {{< math >}}\kappa\approx1.023{{< /math >}} 是数值计算，作者明确不把这一小数近似列为定理。已有工作已确定均值的阶数；本篇进一步识别常数、其他阶矩及存活轮廓。

**方法与证明思路。** 作者结合局部极限定理、被杀死转移递推的显式次解和宏观时刻重启：先在 {{< math >}}\varepsilon N^2{{< /math >}} 时刻描述位置分布，再以时间非齐次高斯扩散近似后续路径，用 Lebesgue 测度下的时间反演得到存活轮廓，并控制早已出界又返回的路径。对尾概率积分时，恰好在 {{< math >}}r=a{{< /math >}} 出现临界可积性变化。

**与研究主线的关联。** 这是历史强化游走首次通过问题的直接结果，也提醒研究带记忆过程时先检查是否存在可利用的状态压缩。全文没有把典型退出时间的收敛误当成所有阶矩的收敛。

**值得进一步研究的问题。** 本期提出：有限记忆或非均匀回顾权重下，矩阈值是否仍由极限变量在零点附近的密度决定？推广时必须重新建立局部极限定理，不能直接沿用当前重启估计。

---

### When does pathwise uniqueness fail for stochastic Volterra equations? A kernel criterion and the Mytnik-Salisbury threshold

{{< paper-meta authors="Florian Huber" source="arXiv 预印本" date="2026-12-07 · v1" arxiv="2612.11270" fulltext="https://arxiv.org/html/2612.11270v1" fulltextLabel="全文 v1" directions="非马尔可夫过程" >}}

**研究问题与背景。** 随机 Volterra 方程把过去状态通过奇异核累积到现在。扩散系数在零点只有 Hölder 连续性时，同一个布朗运动是否仍能确定唯一的非负路径？本文研究路径唯一性失败的区域，并把纯幂核的阈值与一般核的积分条件联系起来。

**核心模型与数学设定。** 考察非负连续解

{{< math display="block" >}}
X_t=x_0+\int_0^t k(t-s)\mathfrak b(X_s)\,ds
+\nu\int_0^t k(t-s)(X_s^+)^\xi\,dB_s.
{{< /math >}}

对于纯幂核 {{< math >}}k(t)=t^{-\alpha}{{< /math >}}，假设 {{< math >}}0<\alpha<1/2{{< /math >}}、{{< math >}}\nu>0{{< /math >}}、{{< math >}}x_0\geq0{{< /math >}}，漂移 {{< math >}}\mathfrak b:[0,\infty)\to\mathbb R{{< /math >}} 为 Lipschitz 函数且 {{< math >}}\mathfrak b(0)\geq0{{< /math >}}。设 {{< math >}}\xi_*=1/[2(1-\alpha)]{{< /math >}}。

**主要定理或理论结果。** 定理 1.4（正文定理 11.6）说明：若 {{< math >}}1/2\leq\xi<\xi_*{{< /math >}} 且 {{< math >}}(x_0,\mathfrak b(0))\neq(0,0){{< /math >}}，路径唯一性在非负连续解类中失败。也就是说，可在同一过滤概率空间、同一布朗运动上得到以正概率不同的两条解。结论并非“解不存在”，也不等价于依分布唯一性失败；本文不据此宣称后者。

对于在零点奇异的完全单调核，定理 10.1 与 11.7 在双侧 O-正则变化控制（指数均在 {{< math >}}(0,1/2){{< /math >}} 内）及小漂移限制下，用

{{< math display="block" >}}
\int_0^1 t^{-1/2}K(t)^{-\xi}\,dt<\infty,
\qquad K(t)=\int_0^t k(s)\,ds
{{< /math >}}

推出零初值的非唯一性。这里的一般核结果不能省略“小漂移”：纯幂核可通过缩放移除的限制，并未自动对所有核消失。对纯幂核，上述积分条件恰好等价于 {{< math >}}\xi<\xi_*{{< /math >}}。

推论 10.7 进一步展示临界点对核的精细形状敏感：以 {{< math >}}x^{\alpha-1}\log(e+x)^\gamma/\Gamma(\alpha){{< /math >}} 为谱密度构造的完全单调核，在 {{< math >}}\gamma>2(1-\alpha){{< /math >}} 时，积分条件可在 {{< math >}}\xi=\xi_*{{< /math >}} 成立，从而得到相应小漂移范围内的反例。这不解决纯幂核的等号情形；作者对纯幂核端点唯一性的讨论仍是猜想。

**方法与证明思路。** 用有限指数和逼近核，把问题提升成有限维马尔可夫系统；将零点漂移替换为 Poisson 移民，构造共享布朗运动、移民相互独立的两份近似。带标记的 Paley–Zygmund 论证给出条件方差下界，使两份解在联合极限中仍能分离。非零初值则结合条件均值下界和 Girsanov 换测度下的低管道事件得到矛盾。这里的“移民”是证明工具，不能因此把原模型误列为分支过程。

**与研究主线的关联。** 结果直接涉及记忆核、低正则扩散系数与强解理论的边界。论文也明确交代与 Xiong–Zheng 在线性漂移、纯幂核结果上的独立重合；本篇值得关注的增量包括非线性漂移和更一般核的判据。

**值得进一步研究的问题。** 作者提出的关键问题是纯幂核在 {{< math >}}\xi=\xi_*{{< /math >}} 的路径唯一性。本文证明当前类型的标记估计不能跨过端点，这只是方法的障碍，不能当作唯一性证明。

---

### Random Attractor and Pathwise Structure of the Φ⁴₂ Measure for the 2D Conservative Stochastic Cahn-Hilliard Equation

{{< paper-meta authors="Hang Zeng、Shuyuan Fan、Qi Zhang" source="arXiv 预印本" date="2026-12-06 · v1" arxiv="2612.09500" fulltext="https://arxiv.org/html/2612.09500v1" fulltextLabel="全文 v1" directions="随机流" >}}

**研究问题与背景。** 不变测度描述分布的长期平衡，随机吸引子则描述固定噪声样本下长期轨道所在的集合。本文把二维守恒奇异 SPDE 的这两种视角联系起来，并确定其吸引子的粗糙部分和较光滑余项。

**核心模型与数学设定。** 在二维环面 {{< math >}}\mathbb T^2{{< /math >}}、零均值空间 {{< math >}}H^{-1}_0{{< /math >}} 上考虑

{{< math display="block" >}}
\partial_t\phi=-\tfrac12\Delta^2\phi
+\tfrac12\Delta\bigl({:}\phi^3{:}-a{:}\phi^2{:}-b\phi+\lambda\bigr)
+\operatorname{div}\xi.
{{< /math >}}

其中 {{< math >}}a,b\in\mathbb R{{< /math >}}，{{< math >}}\lambda\in H^1(\mathbb T^2){{< /math >}} 为确定且时间不变的化学势，{{< math >}}\xi{{< /math >}} 为双分量时空白噪声。Wick 重整化使用平稳协方差 {{< math >}}(-\Delta)^{-1}{{< /math >}}。平稳随机卷积 {{< math >}}Z(t){{< /math >}} 在每个时刻服从零均值高斯自由场；时间不变的重整化约定使方程与噪声平移相容。

**主要定理或理论结果。** 定理 1.1 构造 {{< math >}}H^{-1}_0{{< /math >}} 上的连续随机动力系统和紧随机拉回吸引子 {{< math >}}\mathcal A(\omega){{< /math >}}。其吸引性质对整个无界初值空间一致，而不只对每个有界集合成立；结论在同一个噪声平移不变的满概率集合上成立。

定理 1.2 指出，对每个 {{< math >}}0<\gamma<2{{< /math >}}，

{{< math display="block" >}}
\sup_{t\geq3}\sup_{\phi_0\in H^{-1}_0}
\|\varphi(t,\theta_{-t}\omega)\phi_0-Z(0,\omega)\|_{\mathcal C^\gamma}
\leq R_\gamma(\omega)<\infty.
{{< /math >}}

因此平移后的吸引子 {{< math >}}\mathcal A(\omega)-Z(0,\omega){{< /math >}} 在 {{< math >}}\mathcal C^\gamma_0{{< /math >}} 中紧，拉回吸引也可在这一正则性下表述。关键是比较的轨道共享相同的粗糙部分；原吸引子本身只被证明在每个 {{< math >}}\mathcal C^{-\beta}_0{{< /math >}}（{{< math >}}\beta>0{{< /math >}}）中紧，不能称为正 Hölder 正则的集合。

定理 1.3 把规范 {{< math >}}\Phi^4_2{{< /math >}} Gibbs 测度分解为支撑在随机吸引子上的样本测度，并给出与高斯自由场的平稳耦合，使二者之差几乎必然属于 {{< math >}}\bigcap_{0<\gamma<2}\mathcal C^\gamma_0{{< /math >}}。这不是独立分解，也没有断言吸引子退化成单点或所有轨道同步。

**方法与证明思路。** 首先用守恒结构对应的 {{< math >}}H^{-1}{{< /math >}} 能量估计与立方耗散获得不依赖初值大小的吸收界，再由紧嵌入构造吸引子。随后使用分数阶 {{< math >}}H^{-s}{{< /math >}} 估计、双调和半群平滑和线性—非线性分解提升余项正则性。最后把不变测度与 cocycle 的样本测度联系起来，得到路径层面的耦合。

**与研究主线的关联。** 本篇直接研究无限维随机解流的长期结构、紧性和正则性，补充了仅考察分布收敛的视角。这里的随机流是随机动力系统意义的 cocycle，并非声称构造有限维微分同胚流。

**值得进一步研究的问题。** 本期提出：在进一步的参数约束下，能否证明随机吸引子上的收缩或单点化？现有紧吸引与平稳耦合尚不足以推出这一结论。

## 本期观察

三篇论文都要求把不同层次的结论分开：极限分布不自动控制高阶矩；核的主幂次不完全决定临界唯一性；不变测度和紧吸引子也不自动意味着路径同步。本期没有为了覆盖四条主线而额外加入分支论文。

## 阅读建议

- 研究强化游走可先读第一篇定理 1.5，再看宏观重启如何识别稀有存活路径的贡献。
- 研究随机 Volterra 方程可对照第二篇定理 1.4、11.7 与端点讨论，尤其注意一般核的小漂移限制。
- 研究奇异 SPDE 解流可从第三篇定理 1.1–1.3 入手，区分原吸引子、平移吸引子和样本测度。
