# 待完成项与开放问题

## `[KD]` 中标记的未完成项

### Introduction

| 位置 | 内容 | 状态 |
|------|------|------|
| L1468 | Subsection "A baby case" | 空 |
| L1469 | Subsection "Sketch of the proof" | 空 |
| L1470 | Subsection "Organization of the paper" | 空 |

### Section 2: General framework

| 位置 | 内容 | 状态 |
|------|------|------|
| L1554 | Lemma (torus rank and type) 证明 | `\zjl{Double check and write a proof}` |
| L1596 | Lemma (Bruhat order one step) 证明 | `\zjl{find a reference}` |
| L1692 | Parity weight 详细论证 | `\zjl{write in detail}` |
| L1898 | Bar involution $\overline{T_w} = T_{w^{-1}}^{-1}$ | `\zjl{Is it easy to see?}` |
| L1960 | Lemma (heart gen) 完整证明 | 需验证 $I_\diamond$ vs Bruhat 序 |
| L1971 | 某性质是否总成立 | `\zjl{Always true?}` |
| L2209 | 其他情形（Vogan） | `\zjl{Try other cases}` |
| L2251 | Theorem (Soergel full faithful) 证明 | 写了 `sdd`（占位符）|

### Section 3: FJ GGP

| 位置 | 内容 | 状态 |
|------|------|------|
| L2335 | 红蓝着色约定 | `\zjl{paint w(i) red if i ∈ σ?}` |
| L2404 | 与 MR2511197 的差异 | `\zjl{mistake in reference}` |
| L2425 | 某引理证明 | `\zjl{To write}` |
| L2602 | 公式未完成 | `\zjl{to finish}` |
| L2697 | 论证中断 | `\zjl{to continue}` |

### Section 4: Bessel GGP

| 位置 | 内容 | 状态 |
|------|------|------|
| L3360 | stack 层面的开嵌入 | `\zjl{open embedding in stack level}` |
| L3442 | Lemma (I diamond for Bessel) 证明 | "To be wroten" |
| L3457 | 某引理证明 | `\zjl{to wrote}` |
| L3508 | 退化 Hecke 作用 | `\zjl{need revise}` |

### Section 5: Whittaker GGP

| 位置 | 内容 | 状态 |
|------|------|------|
| L3662 | Hecke 代数稳定性 | `\zjl{wrong}` |
| L3709–L3719 | $\mathrm{RB}^\diamond_{m,n}$, $\mathrm{DRB}^\diamond_{m,n}$ 定义 | 空 |
| 整节 | | 大部分未完成 |

### Section 6: Type II theta

| 位置 | 内容 | 状态 |
|------|------|------|
| L3946 | Bruhat order on $\mathrm{PM}(m,n)_\diamond$ | `\zjl{give Bruhat order}` |
| L3950 | $\mathrm{PP}$ 子集是否 Bruhat 封闭 | `\zjl{Is this subset closed?}` |

## `[TG]` 中的开放问题

| 位置 | 内容 |
|------|------|
| L4053 | Fourier duality: `\zjl{To be writen}` |
| L4132 | $\mathrm{DRB}_{m,n}$ 类型计算 ($m < n-1$) | 
| L4990 | Koszul duality for theta and GGP (注释掉) |
| L5045 | Projective cover 猜测 `\zjl{Is this right?}` |
| L5053 | 匹配常数 $\lambda = q^{1/2}/(q-1)$ |
| L5350, L5384 | Type I theta 中某些情形的描述 `\zjl{how to describe this?}` |
| L5762 | $\mathsf{H}_1 = \mathsf{H}_1^*$ 是否 canonical |
| L5790 | 为何出现 Aubert 对偶？同构不定义在 $R$ 上，需要 $1/(q-1)$ |
| L5821 | 范畴等价是否需要一侧为 monodromic |
| L5823 | 如何在范畴层面看到 Aubert 对偶 |

## 核心开放方向

### 1. Soergel 函子全忠实性
`[KD]` Theorem L2251 的证明是关键——需要证明等变 Soergel 函子在 IC 层上忠实。

### 2. Aubert 对偶的范畴化
baby case 中 $\kappa$ 需要 $1/(q-1)$，这意味着 Hecke 代数层面的同构不是 $R$-整的。范畴层面如何处理？

### 3. Type (T) 的缺失
两侧都只有 type (G) 和 type (U)，这是本情形的特殊简化。推广到其他 BZSV 对偶对时 type (T) 可能出现。

### 4. Whittaker 推广
将 Bessel case 推广到一般 Whittaker 情形。
