---
title: "Math 每日速递 · 2026-12-05"
date: 2026-12-05T03:50:50+08:00
description: "三篇论文：密度依赖分支噪声、临界分支过程的精细生存渐近，以及分数 Volterra 方程的路径非唯一性。"
categories: ["Math"]
tags: ["math.PR", "分支过程", "非马尔可夫过程"]
draft: false
showToc: true
tocopen: true
---

本期精选三篇论文，围绕分支、记忆与唯一性的不同层次展开：当分支速率依赖局部密度，粒子系统能否收敛到分布唯一的连续模型？临界种群的生存概率在首阶规律之后，还有哪些慢变修正？奇异记忆核又如何改变幂次扩散系数的路径唯一性阈值？以下依据全文核对模型、参数与主要定理，分别说明弱解的分布、同噪声下的路径，以及长期生存渐近，避免混淆不同意义的结论。

## 今日论文

### Well-posedness and particle approximation for a stochastic heat equation with density-dependent branching noise

{{< paper-meta
 authors="Pei-Sen Li、Jie Xiong、Xu Yang"
 source="arXiv 预印本"
 date="2026-12-03 · v1"
 arxiv="2612.06210"
 fulltext="https://arxiv.org/html/2612.06210v1"
 fulltextLabel="全文 v1"
 directions="分支过程"
>}}

**研究问题与背景。** 常数分支速率下，一维超布朗运动的密度可以用随机热方程描述，分支性质使确定性 log-Laplace 对偶方程闭合。若速率依赖当前局部密度，独立分支结构被破坏，对偶表达不再直接成立。本文研究这种局部相互作用下的弱适定性与粒子逼近。

**核心模型与数学设定。** 在空间 {{< math >}}\mathbb R{{< /math >}} 上考虑

{{< math display="block" >}}
\partial_tu=\tfrac12\partial_{xx}u
+\sqrt{uG(x,u)}\,\dot W.
{{< /math >}}

这里 {{< math >}}\dot W{{< /math >}} 是时空白噪声。假设 (H1)–(H2) 要求 {{< math >}}G{{< /math >}} 连续、有界、处处严格为正，并且在每个有界空间区间上关于空间变量局部 Lipschitz，该估计在有界密度区间上一致。不要求它关于密度变量 Lipschitz，也不要求全局统一的正下界。

**主要定理或理论结果。** 定理 1.2 对非负、有界连续且可积的初值证明非负弱解存在，并且其有限测度值路径的分布唯一。解在正时间与空间上连续。这是**依分布唯一性**，不是给定同一白噪声后的路径唯一性。

定理 1.3 进一步取非负连续紧支撑初始密度，构造粒子质量为 {{< math >}}N^{-1}{{< /math >}}、空间网格为 {{< math >}}h_N{{< /math >}} 的临界分支随机游走，要求

{{< math display="block" >}}
h_N\to0,\qquad Nh_N\to\infty.
{{< /math >}}

每个粒子向左右邻点的跳率分别为 {{< math >}}(2h_N^2)^{-1}{{< /math >}}；在格点 {{< math >}}x_i{{< /math >}} 以速率 {{< math >}}NG(x_i,U_i^N){{< /math >}} 分支，等概率死亡或变成两个后代，局部密度为 {{< math >}}U_i^N=Z_i^N/(Nh_N){{< /math >}}。初始数目按每个网格单元内初始质量乘以 {{< math >}}N{{< /math >}} 后向下取整。经验测度路径与分片常数密度联合依分布收敛：前者使用有限测度弱拓扑对应的 Skorokhod {{< math >}}J_1{{< /math >}} 路径空间，后者使用整个有限时空区间上的 {{< math >}}L^2{{< /math >}} 范数拓扑。该结论没有给出收敛速度。

**方法与证明思路。** 粒子逼近、质量矩与空间尾部控制提供紧性，随后识别极限鞅问题。唯一性证明不依赖闭合的经典对偶：先构造有限格点辅助扩散，取得后向方程的网格一致导数估计，再建立任意弱解的联合 Laplace 泛函上下界。局部空间缩放与短时间半群估计使两侧一致；最后通过截断去掉辅助的全局正下界及全局空间 Lipschitz 条件。

**与研究主线的关联。** 论文直接连接相互作用临界分支系统与测度值极限，展示分支性质失效后如何仍然确定极限分布。

**值得进一步研究的问题。** 本期提出：能否对粒子逼近给出随 {{< math >}}N{{< /math >}} 与 {{< math >}}h_N{{< /math >}} 变化的误差界？若允许分支速率在正密度处退化为零，当前严格正性所支持的比较论证需要怎样改变？

---

### Asymptotic Behavior of Critical Galton-Watson Branching Processes with Possibly Infinite Variance

{{< paper-meta
 authors="Ya. M. Khusanbaev"
 source="arXiv 预印本"
 date="2026-12-03 · v1"
 arxiv="2612.04980"
 fulltext="https://arxiv.org/html/2612.04980v1"
 fulltextLabel="全文 v1"
 directions="分支过程"
>}}

**研究问题与背景。** 临界 Galton–Watson 过程的首阶生存渐近由经典理论给出；无限方差时，慢变函数会影响归一化。本文关注首阶之后的精细修正，并区分两种积分收敛情形。经典条件极限分布在文中作为背景回顾，不应当作本文新证明的贡献。

**核心模型与数学设定。** 过程从一个祖先出发，后代均值为 1，排除每代必定恰有一个后代的退化过程。后代概率生成函数满足

{{< math display="block" >}}
f(s)=s+(1-s)^{1+\alpha}L(1-s),
\quad 0<\alpha\leq1,
{{< /math >}}

其中 {{< math >}}L{{< /math >}} 在零点正且慢变。记 {{< math >}}Q_n=1-f_n(0){{< /math >}} 为第 {{< math >}}n{{< /math >}} 代存活概率，{{< math >}}f_n{{< /math >}} 是生成函数迭代。定义沿生存序列取值的阶梯函数及其累积修正：

{{< math display="block" >}}
\begin{aligned}
L^*(t)&=L(Q_{\lfloor t\rfloor}),\\
M(n)&=\int_1^n L^*(t)\,\frac{dt}{t},\\
\ell_n&=\sum_{k=0}^{n-1}\{L(Q_k)-L(Q_n)\}.
\end{aligned}
{{< /math >}}

**主要定理或理论结果。** 定理 1 在上述正则变化假设下给出 {{< math >}}B_n=Q_n^{-\alpha}{{< /math >}} 的展开。若 {{< math >}}M(\infty)=\infty{{< /math >}}，则

{{< math display="block" >}}
\begin{aligned}
B_n={}&\alpha nL^*(n)+\alpha\ell_n\\
&+\tfrac{1+\alpha}{2}M(n)+o(M(n)).
\end{aligned}
{{< /math >}}

若该积分收敛，定义尾积分 {{< math >}}\gamma(n)=\int_n^\infty L^*(t)\,dt/t{{< /math >}}，则存在论文给出的收敛级数常数 {{< math >}}\Lambda>1{{< /math >}}，使

{{< math display="block" >}}
\begin{aligned}
B_n={}&\alpha nL^*(n)+\alpha\ell_n+\Lambda\\
&-\tfrac{1+\alpha}{2}\gamma(n)+o(\gamma(n)).
\end{aligned}
{{< /math >}}

取负 {{< math >}}1/\alpha{{< /math >}} 次幂即可得到相应的生存概率表示。这里 {{< math >}}L^*{{< /math >}} 本身依赖 {{< math >}}Q_n{{< /math >}}，不是已经化成仅含 {{< math >}}n{{< /math >}} 的显式闭式公式；不能擅自用 {{< math >}}L(n^{-1/\alpha}){{< /math >}} 替代。慢变差分修正 {{< math >}}\ell_n{{< /math >}} 也不能省略。定理 2 将相应展开推广到生成函数迭代，并在每个固定 {{< math >}}[0,1-\delta]{{< /math >}} 上一致成立；这不等于直至 {{< math >}}s=1{{< /math >}} 的全区间一致性。文中指出积分收敛情形只能发生在 {{< math >}}\alpha<1{{< /math >}}。

**方法与证明思路。** 从精确生存递推式出发，对 {{< math >}}B_{n+1}-B_n{{< /math >}} 作 Taylor 展开。扣除首项后的正余项渐近为 {{< math >}}(1+\alpha)L^*(n)/(2n){{< /math >}}，其求和或尾和对应两种积分情形。慢变函数表示、正则变化求和及生成函数导数控制，进一步处理不同初始生成参数下的一致余项。

**与研究主线的关联。** 这是临界分支过程灭绝速度的直接精化，尤其强调无限方差与慢变因子如何改变次阶项。

**值得进一步研究的问题。** 本期提出：对具体重尾后代分布，何种可验证的二阶正则变化条件能把隐式展开转成便于计算的显式修正？多类型过程中的类似分解是否需要额外的谱结构条件？

---

### Pathwise nonuniqueness for fractional Volterra equations in the subcritical regime

{{< paper-meta
 authors="Jie Xiong、Jiayu Zheng"
 source="arXiv 预印本"
 date="2026-12-03 · v1"
 arxiv="2612.05782"
 fulltext="https://arxiv.org/html/2612.05782v1"
 fulltextLabel="全文 v1"
 directions="非马尔可夫过程"
>}}

**研究问题与背景。** 本文研究奇异记忆核与扩散系数的边界正则性如何共同决定路径唯一性。与此前平方根模型的非唯一性工作相比，它处理严格次临界区间内的一般幂次扩散，以及任意实数线性漂移参数；这是独立的新论文，而非旧文章的更新版本。

**核心模型与数学设定。** 一维非负过程满足

{{< math display="block" >}}
\begin{aligned}
X_t={}&x_0+\int_0^tK_a(t-s)(b+\beta X_s)\,ds\\
&+\sigma\int_0^tK_a(t-s)X_s^\gamma\,dW_s,\\
K_a(t)={}&t^{a-1}/\Gamma(a).
\end{aligned}
{{< /math >}}

参数为 {{< math >}}1/2<a<1{{< /math >}}、{{< math >}}x_0,b\geq0{{< /math >}} 且 {{< math >}}x_0+b>0{{< /math >}}、{{< math >}}\beta\in\mathbb R{{< /math >}}、{{< math >}}\sigma>0{{< /math >}}，以及 {{< math >}}0<\gamma<1/(2a){{< /math >}}。漂移与随机积分都带同一个记忆核，这与只对漂移施加分数核、外加普通布朗运动的模型不同。

**主要定理或理论结果。** 定理 1.1 构造满足通常条件的滤过概率空间、共同布朗运动，以及两个同初值的全局非负连续适应解 {{< math >}}X,Y{{< /math >}}。存在仅依赖固定模型参数的正数 {{< math >}}T_*,r_*,c_*{{< /math >}}，满足

{{< math display="block" >}}
\mathbb P\!\left(\sup_{0\leq t\leq T_*}(Y_t-X_t)
\geq r_*\right)\geq c_*.
{{< /math >}}

因此该解类中的路径唯一性失败。还可以预先指定 {{< math >}}(X,W){{< /math >}} 为任意给定全局非负弱解及其驱动的联合分布，但结论并非保证在任意既有概率空间上直接加入第二个解。该定理包括平方根情形，也覆盖部分 {{< math >}}\gamma>1/2{{< /math >}} 的参数。临界等号 {{< math >}}\gamma=1/(2a){{< /math >}} 不在证明范围内；非零输入条件亦不可删去。一般幂次情形的路径非唯一性不能自动推出依分布唯一性；平方根仿射特例可结合已有弱唯一性理论理解二者的区别。

**方法与证明思路。** 将初值和移民输入分成小质量谱系，并按每个谱系占总状态的比例分配噪声方差，解决一般幂次下方差不具可加性的问题。条件概率核把谱系系统与给定弱解耦合在共同噪声下；漂移修正的预解核与指数测试控制历史贡献，大小偏置及 Bessel 时间变换给出新生谱系质量下界。严格次临界指数差用于质量比例估计，聚合后获得不随近似参数消失的分离概率，最后在联合极限中保留共同驱动与分离事件。

**与研究主线的关联。** 论文直接刻画非马尔可夫方程中记忆奇异性与零边界噪声之间的竞争，说明经典一维扩散的正则性阈值不能直接沿用到奇异卷积模型。

**值得进一步研究的问题。** 本期提出：临界等号处如何替代严格指数间隙？对偏离纯幂形式的记忆核，哪些局部渐近与预解核条件足以保留相同的非唯一机制？

## 阅读建议

- 分支测度值过程：从第一篇假设 (H1)–(H2) 与定理 1.2、1.3 入手，区分分布唯一与路径唯一。
- 临界分支渐近：对照第二篇定理 1 的两种积分情形，保留慢变差分项。
- 随机记忆方程：先看第三篇定理 1.1 的非零输入和严格指数范围，再读谱系耦合构造。
