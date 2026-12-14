---
title: "Math 每日速递 · 2026-12-15"
date: 2026-12-15T03:48:25+08:00
description: "本期精选 2 篇，讨论三点涡碰撞的噪声阈值与生长树的平稳分布。"
categories: ["Math"]
tags: ["math.PR", "非马尔可夫过程", "分数布朗运动", "分支过程", "Galton–Watson 树"]
draft: false
showToc: true
tocopen: true
---

本期精选两篇论文，读它们时可以先问一句，**临界点属于哪一侧？** 三个点涡在噪声扰动下运动，布朗运动恰好处在两个碰撞机制的分界上。另一篇论文里的树一边长出新枝，一边从末端回缩。在回缩率恰好达到临界值时，能否得到平稳分布，还取决于树能不能分叉。

## 今日论文

### Spontaneous stochasticity in three-vortex collapse

{{< paper-meta authors="Francesco Grotto, Milo Viviani" source="arXiv 预印本" date="2026-12-11 · v1" arxiv="2612.18314" fulltext="https://arxiv.org/html/2612.18314v1" fulltextLabel="全文 v1" directions="非马尔可夫过程、分数布朗运动" note="跨分类收录" >}}

**研究问题与背景**　在某些初始构型下，平面上的三个点涡会自相似地收缩到同一点，此时涡之间的速度场出现奇性。给每个涡加上微小扰动，碰撞会消失吗？当扰动趋于零时，坍缩之后的形状还具有随机性吗？

**核心模型与数学设定**　从两两不同的初始位置出发，式 (2) 在点涡相互作用之外加入独立的平面分数布朗运动，各坐标也相互独立。记点涡速度核为 {{< math >}}K{{< /math >}}，取 {{< math >}}0<H<1{{< /math >}}。三个环量均非零，且满足 {{< math >}}\gamma_1\gamma_2+\gamma_1\gamma_3+\gamma_2\gamma_3=0{{< /math >}}。

{{< math display="block" >}}
X_i^\varepsilon(t)=x_i+\int_0^t\sum_{k\ne i}\gamma_k K(X_i^\varepsilon(s)-X_k^\varepsilon(s))\,ds+\varepsilon B_i^H(t).
{{< /math >}}

**主要定理**　定理 11 对每个固定初态和每个 {{< math >}}\varepsilon>0{{< /math >}} 给出分界。若 {{< math >}}H\ge 1/2{{< /math >}}，解几乎必然全局存在且无碰撞。若 {{< math >}}H<1/2{{< /math >}}，对任意 {{< math >}}S>0{{< /math >}}，都有正概率在 {{< math >}}S{{< /math >}} 之前因两个涡单独相撞而终止。后一个结论没有断言碰撞概率为一。

对在时刻 {{< math >}}T{{< /math >}} 坍缩的确定性轨道，还需区分形状和转角。定理 16 要求入射形状正则，即式 (50) 的 {{< math >}}h_0\ne h_{\rm c}{{< /math >}}，其中临界值取形状圆上两个实点的能量较大者。对每个固定的 {{< math >}}t>T{{< /math >}}，约化形状的分布在噪声趋零时弱收敛到

{{< math display="block" >}}
\tfrac12\delta_{u_{+,+}}+\tfrac12\delta_{u_{+,-}} .
{{< /math >}}

两种出射形状各占一半。完整坐标还包含依赖噪声强度的旋转相位，不能由此推出坐标也收敛到两个固定点。

**方法与证明思路**　作者先取相对位置消去共同平移，再把尺度、旋转与形状分开处理。在同一条噪声路径上改变扰动强度，利用引理 8 将出射分支的选择归结为中心高斯变量的符号。其非退化性排除了取零的情形，对称性给出两个相等的权重。

**与研究主线的关联**　分数布朗运动在 {{< math >}}H\ne1/2{{< /math >}} 时有相关增量。这一模型展示了驱动路径的粗糙程度如何改变奇性附近的碰撞行为。

**值得进一步研究的问题**　作者指出，粗糙情形下三个涡能否同时发生首次碰撞仍未解决。一个具体切入点是估计三条边同时进入小尺度区域的概率。

---

### A stochastic tree model of neuronal dendrite development incorporating growth, branching and retraction

{{< paper-meta authors="Andrew Nugent, Karen M. Page, Laura C. Andreae" source="arXiv 预印本" date="2026-12-11 · v1" arxiv="2612.18738" fulltext="https://arxiv.org/html/2612.18738v1" fulltextLabel="全文 v1" directions="分支过程、Galton–Watson 树" >}}

**研究问题与背景**　树突末端可以延长、分叉，也可以回缩。若每次只改变一个局部结构，这些更新能否让整棵树的形状分布稳定下来？

**核心模型与数学设定**　考虑第 5 节不允许灭绝的有根二叉树过程。叶节点以速率 {{< math >}}g>0{{< /math >}} 长出第一个孩子，已有一个孩子的节点以速率 {{< math >}}b{{< /math >}} 添第二个孩子，叶节点以速率 {{< math >}}r{{< /math >}} 回缩。只剩根时禁止删除根。

**主要定理**　定理 5.1 给出了存在唯一平稳分布的充要条件。

{{< math display="block" >}}
\begin{cases}
r\ge g+\sqrt{2bg},& b>0,\\
r>g,& b=0.
\end{cases}
{{< /math >}}

若分叉率为零，树只能长成一条链，等号处没有平稳概率分布。只要允许分叉，临界等号就可以取到。

**方法与证明思路**　命题 5.1 通过细致平衡写出可逆权重。记 {{< math >}}x=g/(2r),\ y=gb/(2r^2){{< /math >}}。按根有零个、一个或两个孩子分解，总权重满足 {{< math >}}S=1+2xS+yS^2{{< /math >}}。当 {{< math >}}b>0{{< /math >}} 时，在临界点二次方程有有限重根。若 {{< math >}}b=0,r=g{{< /math >}}，方程退化为 {{< math >}}S=1+S{{< /math >}}，有限归一化常数无从取得。

**与研究主线的关联**　定理 5.2 将平稳状态下的平面树识别为 Galton–Watson 树，子代概率为

{{< math display="block" >}}
p_0=S^{-1},\qquad p_1=g/r,\qquad p_2=Sgb/(2r^2).
{{< /math >}}

其余子代数的概率为零。代入临界重根可得 {{< math >}}p_0=p_2{{< /math >}}，所以平均子代数恰为一。这一对应描述平稳时刻抽到的树，原过程的时间演化仍包含回缩。

**值得进一步研究的问题**　本期提问，在允许分叉的临界点，从单个根出发，树高分布以多快的速度接近平稳树高分布？

## 本期观察

两篇论文都需要单独处理等号。点涡系统在布朗驱动下仍几乎必然避开碰撞。树模型的临界行为则取决于归一化方程是否保留二次项，直接把分叉率设为零会改变结论。

## 阅读建议

1. 对读第一篇定理 11 和 16，留意固定噪声强度与噪声趋零两个问题的量词差异。
2. 从第二篇式 (7) 推导式 (9)，检查根分解如何转化为子代概率。
