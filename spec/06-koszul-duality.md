# Koszul 对偶性 — 主定理的证明结构

来源：`[KD]` Introduction + 各节的 Soergel 函子部分，`[TG]` Section "Kozual duality" (L4994) + Section "The Koszul duality of GGP and theta lifts" (L5643)

## 数值层面的对偶

### Weyl 群表示的对偶 (Aubert 对偶)

**Theorem** `[TG] L5766`

$$(\mathsf{M}^{\theta}_{\nu=1})^D \cong \mathsf{M}^{\mathrm{GGP}}_{\nu=1}$$

作为 $W_1 \times W_2$-模，其中 $(\mathsf{M}^{\theta}_{\nu=1})^D = \mathsf{M}^{\theta}_{\nu=1} \otimes (\varepsilon_n \otimes \varepsilon_n)$ 是 Aubert 对合。

### 退化公式的对比

| | FJ GGP (`[KD]` Thm L3148) | Theta (`[TG]` analogue) |
|---|---|---|
| $W$-表示 | $\bigoplus_k \mathrm{Ind}_{S_{n-k}\times\Delta(S_k)\times S_{n-k}}^{S_n\times S_n}(\mathrm{sgn}_{n-k}\otimes 1_k\otimes \mathrm{sgn}_{n-k})$ | $\bigoplus_k \mathrm{Ind}_{\Delta(S_k)\times S_{n-k}\times S_{m-k}}^{S_m\times S_n}(1_k\otimes \varepsilon_{n-k}\otimes \varepsilon_{m-k})$ |
| 轨道参数 | $\mathrm{DRB}(n)$ | $\mathrm{PM}(m,n)$ |

GGP 的退化 (`[TG]` Thm L5730，$\mathrm{SO}$ 版本):
$$\mathsf{M}^{\mathrm{GGP}}_{\nu=1} \cong \sum_{k=0}^n \mathrm{Ind}_{W_{n-k}\times\Delta(W_k)\times W_{n-k}}^{W_n\times W_n}(\eta_{n-k}\otimes 1\otimes \eta_{n-k})$$

## Hecke 代数层面的对偶

**Conjecture** `[TG] L5782`

$$(\mathsf{M}^{\theta})^D \cong \mathsf{M}^{\mathrm{GGP}}$$

作为 $\mathsf{H}_1 \times \mathsf{H}_2$-模。

### Baby case 验证

**$\mathrm{GL}_1 \times \mathrm{GL}_2$ 例** `[TG] L5008–L5138`

显式构造 $\kappa: M_\theta \to M_{\mathrm{GGP}}$ 交换图：
$$\begin{array}{ccc} M_\theta & \xrightarrow{\kappa} & M_{\mathrm{GGP}} \\ \downarrow \rho_\theta & & \downarrow \rho^\iota_{\mathrm{GGP}} \\ M_\theta & \xrightarrow{\kappa} & M_{\mathrm{GGP}} \end{array}$$

- Theta 侧 IC 基：$\mathrm{IC}_{\mathcal{O}_\emptyset}$, $\mathrm{IC}_{\mathcal{O}_{1\to 2}}$, $\mathrm{IC}_{\mathcal{O}_{1\to 1}}$
- GGP 侧用 projective cover $\mathrm{PI}$ 基匹配
- 匹配需要 $\lambda = \frac{q^{1/2}}{q-1}$（非 $R$-整！需要 $\frac{1}{q-1}$）

**$\mathrm{GL}_2 \times \mathrm{GL}_2$ 例** `[TG] L5140–L5204`

7 个轨道的完整 Hecke 作用和 W-graph 计算。

## 范畴层面的对偶

**Theorem (categorification)** `[TG] L5816`

$$\Phi: D^{\mathrm{mix}}(B_1\backslash X / B_2) \to D^{\mathrm{mix}}(\bar{B}_1^\vee \backslash \mathcal{N}_{L_1} / B_2^\vee)$$

交换 Bezrukavnikov-Yun 的 Hecke 范畴 Koszul 对偶。

**开放问题** `[TG] L5821`：
- 是否需要将一侧改为 $U$-不变且 $T$-作用下单幂 monodromy？
- Aubert 对偶在范畴层面如何体现？

## 证明策略（综合 `[KD]`）

### 第一步：两侧几何化

- GGP 侧（Bessel）：$\mathcal{M}_{\mathrm{Be}} = D^{\mathrm{mix}}_{B_1\times B_2}(\mathrm{GL}(V))$，轨道 $\leftrightarrow$ $\mathrm{DRB}(n-1,n)$
- Theta 侧：$\mathcal{M}_\theta = D^{\mathrm{mix}}_{\bar{B}_1\times\bar{B}_2}(\mathrm{Hom}(L_1,L_2))$，轨道 $\leftrightarrow$ $\mathrm{PM}(m,n)$

### 第二步：Soergel 约化

两侧分别应用等变和 monodromic Soergel 函子，约化到有限维代数。

GGP 侧：
- 等变：$I^\heartsuit$ 上唯一最高 IC 层
- Monodromic：$I_\heartsuit$ 上的层

Theta 侧：
- 等变：$\mathrm{PM}(m,n)^\heartsuit$ 上唯一 IC 层
- Monodromic：$\mathrm{PM}(m,n)_\heartsuit$ 上的层

### 第三步：匹配 Soergel 代数

验证两侧的 endomorphism 代数 $\mathcal{E}$ 同构。

### 第四步：验证 Hecke 交换性

等价与 Bezrukavnikov-Yun Koszul 对偶的交换性。

## 关键技术输入

1. **Purity**：两侧所有 IC 层纯（在球簇框架下由通用理论或逐类验证）
2. **轨道类型**：两侧都只有 type (G) 和 type (U)（没有 type (T)）—— 大大简化
3. **前一篇文章 `[GF]`**：提供 theta 侧的 Springer 对应、轨道分类、Hecke 作用公式
4. **Travkin (MR2511197)**：提供 FJ GGP 侧的轨道参数化和 Hecke 作用
