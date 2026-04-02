# 球簇 Hecke 模的通用框架

来源：`[KD]` Section 2 (L1472–L2270)

## 设定

$G$ 分裂约化群 over $\mathbb{F}_q$，$B=TU$ Borel 子群，$W$ Weyl 群，$\Delta \subset W$ 单反射集。
$X$ 为 $G$-球簇（正规 $G$-簇，$B$-轨道有限），$B$-轨道 $\{X_\alpha\}_{\alpha\in I}$。

### 基本不变量

**Definition (length and rank)** `[KD] L1492`
- 长度: $\ell(\alpha) = \dim X_\alpha$
- 环面秩: $\mathrm{rank}(\alpha) = \dim T - \dim T_{x_\alpha}$

### Knop 的轨道类型分类

**Definition** `[KD] L1516–1536`

设 $s \in \Delta$，$P_s$ 对应抛物子群，$D_{x_\alpha} = \widetilde{a}_s^{-1}(x_\alpha) \cong \mathbb{P}^1$。按 $Q_{x_\alpha} \subset \mathrm{PGL}_2$ 分类：
- **Type (G)**：$Q_{x_\alpha} = \mathrm{PGL}_2$，$D_{x_\alpha}$ 单轨道
- **Type (U)**：$Q_{x_\alpha}$ 含在 Borel 子群的酉根中，$D_{x_\alpha}$ 分为 $\mathbb{A}^1 \cup \{\infty\}$
- **Type (T)**：$Q_{x_\alpha}$ 是极大环面，$D_{x_\alpha}$ 分为 $\mathbb{G}_m \cup \{0\} \cup \{\infty\}$

细分 U+/U-（按维数大小），T+/T-（类似）。

### 关键子集

**Definition (I heartsuit, I diamond)** `[KD] L1558, L1575`
- $I^\heartsuit = \{\alpha \mid \mathcal{D}(\alpha) = \Delta\}$ — 所有单反射都是下降的
- $I_\heartsuit = \{\alpha \mid \mathcal{D}(\alpha) = \emptyset\}$ — 所有单反射都不是下降的
- $I^\diamond = \{\alpha \mid \forall s, (s,X_\alpha) \text{ is U+ or T+}\}$
- $I_\diamond = \{\alpha \mid \forall s, (s,X_\alpha) \text{ is G, U- or T-}\}$

## Hecke 作用公式

### 一般 Hecke 作用（标准基）

`[KD] L1765` Equation (Hecke standard basis)

$$\mathsf{T}_s \mathbf{1}_\alpha = \begin{cases}
v^2 \mathbf{1}_\alpha & \text{type (G)} \\
(v^2-1)\mathbf{1}_\alpha + v^2 \sum_{\beta\sim_s\alpha} \mathbf{1}_\beta & \text{type (U+)} \\
(v^2-2)\mathbf{1}_\alpha + (v^2-1)\sum_{\beta\sim_s\alpha} \mathbf{1}_\beta & \text{type (T+)} \\
\sum_{\beta\sim_s\alpha} \mathbf{1}_\beta & \text{type (U-) or (T-)}
\end{cases}$$

### 退化到 Weyl 群作用 ($v \to 1$)

**Corollary (W action sph orb)** `[KD] L1779`

$\mathbb{Z}[W]$ 在 $\mathbb{Z}[\underline{B\backslash X}]$ 上的作用。

**Lemma (filtration by torus rank)** `[KD] L1810`

$\mathbb{Z}[I^{\ge k}]$ 在 $\mathbb{Z}[W]$-作用下稳定，给出 torus rank 过滤。

**Corollary (W action sph orb graded)** `[KD] L1839`

Graded 模上的 $W$-作用恢复 Knop 作用 `[KD] L1863`。

## 对偶与 Kazhdan-Lusztig 多项式

**Bar involution** `[KD] L1892`：$\overline{v} = v^{-1}$，$\overline{T_w} = (T_{w^{-1}})^{-1}$

来自 $D^\mathrm{mix}_B(X)$ 上的 Grothendieck-Verdier 对偶。

IC 基 $\{C'_\alpha\}$ 由 bar 不变性和标准基展开中低阶项条件唯一确定 (KL 多项式)。

## Purity 与 Parity

**Lemma (parity Weight)** `[KD] L1675`：$\mathrm{ch}(\mathrm{IC}_\alpha)_\beta$ 的次数奇偶性由 $d(\alpha)$ 决定。

### Purity 传播策略 `[KD] L1601–1644`

1. **初始 parity**：对 $\alpha \in I_\diamond$ 证明 $\mathrm{IC}_{X_\alpha}$ 纯
2. **卷积传播**：若 $\mathrm{IC}_{X_\alpha}$ 纯且 $\alpha$ 对 $s$ 为 U- 或 T-，验证 $\mathrm{IC}_s \star \mathrm{IC}_{X_\alpha}$ 纯
3. 关键：当 $\beta \le \alpha$ 且 $\beta$ 对 $s$ 为 T+ 时传播可能失败

## W-graph

**Definition** `[KD] L2105`

$I$-标记图 $\Gamma = (V, \mu, \tau)$：
- $V$ 顶点集，$\mu: V \to 2^I$ 标记函数，$\tau: V \times V \to \mathbb{Z}[v^{-1}]$ 边权
- 所有 W-graph 默认 reduced 且 edge-symmetric

## Soergel 函子

### 等变 Soergel 函子

**Assumption** `[KD] L2222`：$\forall \alpha \in I$，$\mathrm{IC}_\alpha$ 是 $*$-pure of weight zero 且 $*$-parity。

**Definition** `[KD] L2243`
$$\mathbb{V}_{eq}: D^b_m(B\backslash X) \to \mathcal{E}\text{-mod}, \quad \mathcal{F} \mapsto \mathrm{SRHom}(\bigoplus_{\alpha \in I^\heartsuit} \mathrm{IC}_{X_\alpha}, \mathcal{F})$$

**Theorem (Soergel full faithful)** `[KD] L2251`：在纯性假设下，$\mathbb{V}_{eq}$ 在 IC 层上忠实。

**状态**：证明未完成 (`sdd`)。
