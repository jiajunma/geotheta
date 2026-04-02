# Bessel GGP 的 Hecke 双模

来源：`[KD]` Section 4 (L3258–L3645)

## 设定

$V = W \oplus L$，$\dim V = n$，$\dim W = n-1$，$L = \langle e_n \rangle$。
$G = G_1 \times G_2 = \mathrm{GL}(W) \times \mathrm{GL}(V)$，$X = \mathrm{GL}(V)$。
作用：$(g_1,g_2)\cdot g = g_1 g g_2^{-1}$。

这是主定理中 GGP 侧的情形。

## 轨道参数化

通过嵌入到 FJ 情形来参数化轨道。

**Definition** `[KD] L3296`
$$\mathrm{DRB}(n-1,n) = \{(w,\sigma) \in \mathrm{DRB}(n) \mid n \in w(\sigma)\}$$

### 嵌入映射

**嵌入 $\iota$** `[KD] L3344`：
$$\iota: \mathrm{FL}(W) \times \mathrm{FL}(V) \hookrightarrow \mathrm{FL}(V) \times \mathrm{FL}(V) \times V, \quad (F_1, F_2) \mapsto (F_1, F_2, e_n)$$

**Lemma (iota lemma)** `[KD] L3350`
1. $\mathrm{Stab}_{\mathrm{GL}(W)}(F_1,F_2) = \mathrm{Stab}_{\mathrm{GL}(V)}(F_1,F_2,e_n) \cap \mathrm{GL}(W)$
2. $\widetilde{\iota}$ 将 $\mathrm{GL}(W)\backslash \mathrm{FL}(W)\times\mathrm{FL}(V)$ 嵌入 $\mathrm{GL}(V)\backslash \mathrm{FL}(V)\times\mathrm{FL}(V)\times V$，与 Hecke 范畴作用相容
3. 与 $\mathrm{DRB}(n-1,n)$ 一致

**Lemma (Hecke embedding Be to FJ)** `[KD] L3326`：Hecke 范畴的嵌入 $\mathcal{H}_{\mathrm{Be}} \hookrightarrow \mathcal{H}_{\mathrm{FJ}}$。

## 轨道类型分类

**Lemma (type G or U Be)** `[KD] L3400`

由 FJ 情形的限制决定。所有 $(s, \mathcal{O}_\sigma)$ 只有 type (G) 和 type (U)。

## 关键子集

### $I_\diamond$

**Lemma (I diamond for Bessel)** `[KD] L3438`

$$\mathrm{DRB}(n-1,n)_\diamond = \{\sigma^i_\diamond \mid 1 \le i \le n\}$$

其中 $\sigma^i_\diamond = (w_i, \{i\})$，$w_i = (1,\ldots,i-1, n, i,\ldots,n-1)$。

**状态**：证明标记 "To be wroten"。

**例 ($n=5$)**：
$$\sigma^1 = ((5,1,2,3,4),\{1\}), \quad \sigma^2 = ((1,5,2,3,4),\{2\}), \quad \ldots$$

### $I^\heartsuit$ 和 $I_\heartsuit$

**Lemma** `[KD] L3488`：$\mathrm{DRB}(n-1,n)^\heartsuit = \{\sigma^\heartsuit\}$（唯一）

**Lemma** `[KD] L3500`：
$$\mathrm{DRB}(n-1,n)_\heartsuit = \begin{cases} \{\sigma^n_\heartsuit\} & m \ne n \\ \{\sigma^n_\heartsuit, \sigma^{n-1}_\heartsuit\} & m = n \end{cases}$$

## Bruhat 序

`[KD] L3445`：$I_\diamond$ 上的元素都是 0 维的，彼此之间没有闭包关系。

## 维数

**Lemma (dimension for Bessel)** `[KD] L3450`

$$d_{(w,\alpha)} = \ell(w) + |\beta| - n$$

**状态**：证明标记 `\zjl{to wrote}`。

## KL 多项式与 bar 对合

**Lemma (bar on I diamond Bessel)** `[KD] L3463`

## Torus rank 过滤

**Lemma (Bessel torus rank filtration)** `[KD] L3524`

## Knop 作用与退化

**Lemma (knop action Bessel)** `[KD] L3563`

**Theorem (degenerate Hecke module Bessel)** `[KD] L3626`

Bessel 情形 Hecke 模退化到 Weyl 群表示的显式分解。

**状态**：引用 FJ 情形的证明。
