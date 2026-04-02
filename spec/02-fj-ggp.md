# Fourier-Jacobi GGP 的 Hecke 双模

来源：`[KD]` Section 3 (L2272–L3257)

## 设定

$V$ 为 $n$ 维 $\mathbb{F}_q$-向量空间。
$G = G_1 \times G_2 = \mathrm{GL}(V) \times \mathrm{GL}(V)$，$X = \mathrm{GL}(V) \times V$。
作用：$(g_1,g_2)\cdot(g,v) = (g_1 g g_2^{-1}, g_2 v)$。

Hecke 双模：$M_{\mathrm{FJ}} = \mathbb{C}[X(\mathbb{F}_q)]^{B_1 \times B_2}$ 作为 $H_1 \otimes H_2$-模。

## 轨道参数化

### 定义

**Definition (RB, DRB)** `[KD] L2328`（引自 Travkin-MR2511197）

- $\mathrm{RB}(n)$：带 order ideal 的置换 $(w,\beta)$，$w \in S_n$，$\beta \subset [n]$，条件：$i \in \beta, j \in \beta^c \Rightarrow i > j$ 或 $w(i) > w(j)$
- $\mathrm{DRB}(n)$：带 antichain 的置换 $(w,\alpha)$，$w \in S_n$，$\alpha \subset [n]$，条件：$i,j \in \alpha, i < j \Rightarrow w(i) > w(j)$

**可视化**：红蓝着色的单词 $(w(1),\ldots,w(n))$。

**Lemma (antichain vs lower set)** `[KD] L2338`：$\mathrm{RB}(n)$ 与 $\mathrm{DRB}(n)$ 之间有自然双射。

**Lemma (RB vs orbits / PM vs orbits)** `[KD] L2377`：$B_1 \times B_2$-轨道 $\leftrightarrow$ $\mathrm{DRB}(n)$（或 $\mathrm{RB}(n)$）。

### 维数

**Lemma (dimension for FJ)** `[KD] L2420`：$d_{(w,\alpha)} = \ell(w) + |\beta|$。

## 轨道类型分类

**Lemma (type G or U FJ)** `[KD] L2444`

对 $(w,\alpha) \in \mathrm{DRB}(n)$，所有轨道对只有 type (G) 和 type (U)（没有 type (T)）。

左作用 $s_i$：
- Type (G)：$\{i,i+1\} \subseteq w(\alpha)$
- Type (U)：否则，伴随为 $(s_i w, \alpha)$

右作用 $s'_i$：类似。

**Lemma (involution)** `[KD] L2641`：存在对合 $\iota: \mathrm{DRB}(n) \to \mathrm{DRB}(n)$。

## 关键子集

**Lemma (lower heart for FJ GGP)** `[KD] L2662, L2923, L2982`

- $\mathrm{DRB}(n)_\diamond$：由 torus rank 为 0 的元素组成
- $\mathrm{DRB}(n)^\heartsuit = \{\sigma^\heartsuit\}$（唯一最高元）
- $\mathrm{DRB}(n)_\heartsuit$：一个或两个元素（取决于 $m=n$ 与否）

## Bruhat 序

**Lemma (Bruhat order on miminam)** `[KD] L2700`

$I_\diamond$ 上的 Bruhat 序。

## KL 多项式与 W-graph

**Lemma (bar on I diamond FJ)** `[KD] L2713`

$I_\diamond$ 上元素的 bar 对合性质。

**Corollary (M1 IC typeII)** `[KD] L2707`

IC 基的构造。

## Soergel 函子

### 等变 Soergel 函子

`[KD] L2910`：对 FJ GGP 的等变 Soergel 函子。

### Monodromic Soergel 函子

`[KD] L2973`：$I_\heartsuit$ 上的 monodromic Soergel 函子。

## Knop 作用与退化

**Lemma (knop action FJ)** `[KD] L3085`

$W_1 \times W_2$ 在 $\mathrm{DRB}(n)$ 上的 Knop 作用：
$$s_i * (w,\alpha) = \begin{cases} (w,\alpha) & \{i,i+1\} \subseteq w(\alpha) \\ (s_i w, \alpha) & \text{otherwise} \end{cases}$$

$\mathrm{DRB}(n)^k$ 是单个 $W_1 \times W_2$-轨道，稳定子为 $S_{n-k} \times \Delta(S_k) \times S_{n-k}$。

**Theorem (degenerate Hecke module FJ)** `[KD] L3148`

$$\mathsf{M}_{\mathrm{FJ}, \nu \to 1} \otimes \mathbb{C} \cong \bigoplus_{k=0}^n \mathrm{Ind}_{S_{n-k} \times \Delta(S_k) \times S_{n-k}}^{S_n \times S_n} (\mathrm{sgn}_{n-k} \otimes 1_k \otimes \mathrm{sgn}_{n-k})$$

**状态**：已证。

## 投影映射

`[KD] L3178`：$\mathrm{GL}(V)$ 在 $V$ 上的球簇作用给出 $[n]^\diamond = \{0,1,\ldots,n\}$ 的参数化。

**Lemma (orbits for V)** `[KD] L3185`
**Lemma (Bruhat order [n]dagger)** `[KD] L3201`
**Lemma (type V)** `[KD] L3208`
**Lemma (Pi12 combitorics)** `[KD] L3250`

这些引理建立从 FJ GGP 到 Bessel GGP 的投影关系。
