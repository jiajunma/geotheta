# 论文总体目标和主定理

## 背景

Ben-Zvi, Sakellaridis, Venkatesh 的相对 Langlands 纲领将分支问题与 theta 对应统一在超球簇 (hyperspherical variety) 的框架下。对偶性：

$$G \circlearrowright \mathscr{X} \longleftrightarrow \mathscr{X}^{\vee} \circlearrowleft G^{\vee}$$

Finkelberg-Ginzburg-Travkin (FGT) 将此对偶提升为范畴层面的 Koszul 对偶猜想。

## FGT 猜想（数值版）

**Conjecture (FGT conjecture numerical)** `[KD] L1391`

1. 对 $G$-超球簇 $\mathscr{X}$，$\mathrm{St}_{\mathscr{X}}$ 是 $\mathscr{X}\times \widetilde{\mathcal{N}}$ 的 Lagrangian 子簇。卷积给出 $\mathbb{C}[W]$ 在 $H^{BM}(\mathrm{St}_{\mathscr{X}},\mathbb{C})$ 上的作用。
2. 存在 $W=W^\vee$-模同构 $H^{BM}(\mathrm{St}_{\mathscr{X}},\mathbb{C}) \cong H^{BM}(\mathrm{St}_{\mathscr{X}^\vee},\mathbb{C})$。

## FGT 猜想（范畴版 / Koszul 对偶）

**Conjecture (Con Koszual dual)** `[KD] L1422` (引自 FGT)

设 $\mathscr{X}=T^*(X)$, $\mathscr{X}^\vee=T^*(X^\vee)$ 极化。存在三角范畴等价：
$$\Psi: D^b_m(B\backslash X) \xrightarrow{\sim} \widehat{D}^b_m(B^\vee \dashedbackslash X^\vee)$$
$$\Psi': \widehat{D}^b_m(B \dashedbackslash X) \xrightarrow{\sim} D^b_m(B^\vee \backslash X^\vee)$$
与 Bezrukavnikov-Yun Koszul 对偶 $\Phi: D^b_m(B\backslash G/B) \to \widehat{D}^b_m(B^\vee \dashedbackslash G^\vee \dashedslash B^\vee)$ 下的 Hecke 范畴作用交换。

## 主定理

**Theorem (Main theorem)** `[KD] L1464`

上述 Koszul 对偶猜想在以下情形成立：

- $G = G_1 \times G_2 = \mathrm{GL}(W) \times \mathrm{GL}(V)$，$\dim V = n$，$V = W \oplus L$
- GGP 侧 (Bessel case)：$X = \mathrm{GL}(V)$，$(g_1,g_2)\cdot g = g_1 g g_2^{-1}$
- Theta 侧 (Type II)：$X^\vee = \mathrm{Hom}(W,V)$，$(g_1,g_2)\cdot T = g_1^{-1} T g_2$
- $\mathscr{X} = T^*(X)$ 与 $\mathscr{X}^\vee = T^*(X^\vee)$ 在 BZSV 对偶下互为对偶

## 证明策略概要

1. 两侧分别建立 Hecke 双模的几何化（sheaf category with Hecke action）
2. 通过 Soergel 函子将 sheaf category 约化到有限维代数
3. 等变 Soergel 函子：$D^b_m(B\backslash X) \to \mathcal{E}\text{-mod}$（取 $I^\heartsuit$ 上 IC 层的 RHom）
4. Monodromic Soergel 函子：$\widehat{D}^b_m(B \dashedbackslash X) \to \mathcal{E}'\text{-mod}$（取 $I_\heartsuit$ 上的对应）
5. 验证两侧 Soergel 代数匹配，建立等价

## 关键对偶对

| GGP 侧 | Theta 侧 |
|---------|-----------|
| $D^b_m(B_1 \backslash \mathrm{GL}(V) / B_2)$ | $\widehat{D}^b_m(\bar{B}_1^\vee \backslash \mathcal{N}_{L_1} / B_2^\vee)$ |
| Bessel GGP: $\mathrm{GL}_{n-1} \times \mathrm{GL}_n$ | Type II theta: $\mathrm{GL}_{n-1} \times \mathrm{GL}_n$ |
| FJ GGP: $\mathrm{GL}_n \times \mathrm{GL}_n$ | Type II theta (equal rank): $\mathrm{GL}_n \times \mathrm{GL}_n$ |
| 轨道参数化: $\mathrm{DRB}(n-1,n)$ 或 $\mathrm{DRB}(n)$ | 轨道参数化: $\mathrm{PM}(m,n)$ |
