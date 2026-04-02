# Type II Theta 对应的 Hecke 双模

来源：`[KD]` Section 6 (L3801–L4048)，`[TG]` Section "Theta type II" (L4435–L4993)

## 设定

$L_1, L_2$ 为 $\mathbb{F}_q$ 上向量空间，$\dim L_1 = m$, $\dim L_2 = n$。
$G = \bar{G}_1 \times \bar{G}_2 = \mathrm{GL}(L_1) \times \mathrm{GL}(L_2)$。
$X^\vee = \bar{\mathbf{L}}_1 = \mathrm{Hom}(L_1, L_2)$。

## 轨道参数化

### 部分匹配 (Partial Matching)

轨道由 $\mathrm{PM}(m,n)$ 参数化（前一篇文章 `[GF]` 中建立）。

$\sigma = (I, J, \mu)$：$I \subset [m]$, $J \subset [n]$, $|I|=|J|$, $\mu: I \to J$ 双射。

### Bruhat 序与 $I_\diamond$

**Lemma (I0 for PM type II)** `[KD] L3814`

$$\mathrm{PM}(m,n)_\diamond = \{\sigma^i_\diamond \mid 0 \le i \le \min(m,n)\}$$

其中 $\sigma^i_\diamond = (\{m-i+1,\ldots,m\} \xrightarrow{\mu_i} \{1,2,\ldots,i\})$，$\mu_i$ 保序。

**状态**：引用 `[GF]` Lemma 4.11。

### 部分对 (Partial Pair)

**Definition (PP)** `[KD] L3825`

$$\mathrm{PP}(m,n) = \{(I,J) \mid I \subset [m], J \subset [n], |I|=|J|\}$$

对每个 $\mu = (I,J) \in \mathrm{PP}(m,n)$，定义线性子空间 $\bar{\mathbf{L}}_1^\mu \subset \bar{\mathbf{L}}_1$（阶梯形矩阵空间），使得 $\bar{\mathbf{L}}_1^\mu = \overline{\mathcal{O}_\sigma}$ 对某个 $\sigma \in \mathrm{PM}(m,n)$。

### Bruhat 序的显式描述

**Lemma (Bruhat order on basis set)** `[KD] L3945`

$\mathrm{PP}(m,n)$ 上的偏序由块矩阵包含关系给出：$\mu_1 < \mu_2 \iff A(\mu_1) \subseteq A(\mu_2)$。

**状态**：标记 `\zjl{give Bruhat order on PM(m,n)_diamond}`。

### 维数

**Lemma** `[KD] L3962`

$$\dim(X_\sigma) = \ell(\pi_\sigma) + \left(km + \sum_{a=1}^k j_a - \sum_{a=1}^k i_a - \binom{k}{2}\right)$$

## Soergel 函子

### 等变 Soergel 函子

`[KD] L3969`

**Lemma** `[KD] L3975`：$\mathrm{PM}(m,n)^\heartsuit = \{\sigma^\heartsuit\}$（唯一最高元，$(w_0, \{1,\ldots,n\})$）

### Monodromic Soergel 函子

`[KD] L3983`

**Lemma** `[KD] L3985`：
$$\mathrm{PM}(m,n)_\heartsuit = \begin{cases} \{\sigma^{\min(m,n)}_\heartsuit\} & m \ne n \\ \{\sigma^{\min(m,n)}_\heartsuit, \sigma^{\min(m,n)-1}_\heartsuit\} & m = n \end{cases}$$

## 来自 `[TG]` 的结果

### Hecke 作用的显式计算

**Theorem (thm Type II theta)** `[TG] L4618`

对 $\mathrm{PM}(m,n)$ 中所有 $\sigma$ 和所有单反射 $s$，$(s, \mathcal{O}_\sigma)$ 只有 type (G) 和 type (U)。给出完整的伴随轨道公式。

**Lemma (PM theta)** `[TG] L4472`：部分匹配的组合性质。

**Lemma (generator type II)** `[TG] L4706`

**Lemma (Involution PM)** `[TG] L4793`：$\mathrm{PM}(m,n)$ 上的对合。

**Proposition (Fourier transform)** `[TG] L4813`：Fourier 变换在轨道上的作用。

## 退化公式

退化到 $W$-表示的公式可从 `[TG]` L3370 读出：

$\mathrm{GL}_n \times \mathrm{GL}_{n+1}$ theta 对应的 Hecke 代数退化（与 Bessel GGP 的退化对比）。
