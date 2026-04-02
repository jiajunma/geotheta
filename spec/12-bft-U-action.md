# How $U$ and $\bar{U}$ Act on $W = T^*(X^\vee)$

Source: `BFT conjecture.pdf` §2, detailed analysis

## Setup

$G = \mathrm{SL}_2 \times \mathrm{O}(V)$, $W = V \otimes \mathbb{C}^2$, polarization $W = X \oplus X^\vee$.

Use coordinates: $q = (q_1, \ldots, q_n)$ for $X^\vee = V \otimes \langle f_1\rangle$ (base/position), and $p = (p_1, \ldots, p_n)$ for $X = V \otimes \langle e_1\rangle$ (fiber/momentum).

Under the identification $\mathcal{W}(W) \cong D(X^\vee)$: $q_i \leftrightarrow$ multiplication by $q_i$, $p_i \leftrightarrow \partial_{q_i}$.

## The $\mathrm{SL}_2$-action on $\mathbb{C}^2 = \langle e_1, f_1 \rangle$

Standard basis of $\mathfrak{sl}_2$:

$$e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}: \; e_1 \mapsto 0,\; f_1 \mapsto e_1$$

$$f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}: \; e_1 \mapsto f_1,\; f_1 \mapsto 0$$

$$h = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}: \; e_1 \mapsto e_1,\; f_1 \mapsto -f_1$$

## Action on $W = X \oplus X^\vee$

For $v \in V$, the element $v \otimes e_1 \in X$ has coordinates $(0, \ldots, 0, p_1, \ldots, p_n)$ and $v \otimes f_1 \in X^\vee$ has coordinates $(q_1, \ldots, q_n, 0, \ldots, 0)$.

### $U = \exp(\mathbb{C} \cdot e)$: upper unipotent

$$\exp(te): v \otimes e_1 \mapsto v \otimes e_1, \quad v \otimes f_1 \mapsto v \otimes f_1 + t(v \otimes e_1)$$

In coordinates:
$$\exp(te): (q, p) \mapsto (q, \; p + tq)$$

**$U$ fixes $X^\vee$ (position) pointwise and shifts $X$ (momentum) by $tq$.**

### $\bar{U} = \exp(\mathbb{C} \cdot f)$: lower unipotent

$$\exp(sf): v \otimes e_1 \mapsto v \otimes e_1 + s(v \otimes f_1), \quad v \otimes f_1 \mapsto v \otimes f_1$$

In coordinates:
$$\exp(sf): (q, p) \mapsto (q + sp, \; p)$$

**$\bar{U}$ fixes $X$ (momentum) pointwise and shifts $X^\vee$ (position) by $sp$.**

### $L = \mathbb{G}_m \times \mathrm{O}(V)$: Levi

$\mathbb{G}_m$ acts by $t \cdot (q, p) = (t^{-1}q, tp)$ (weight $-1$ on base, weight $+1$ on fiber).

$\mathrm{O}(V)$ acts diagonally: $g \cdot (q, p) = (gq, gp)$.

---

## Comoment Map $\mu^*: \mathfrak{g} \to D(X^\vee)$

| $\xi \in \mathfrak{g}$ | $\mu^*(\xi) \in D(X^\vee)$ | Order | Action on $D(X^\vee)$ by $[\mu^*(\xi), -]$ |
|---|---|---|---|
| $e \in \mathfrak{u}$ | $Q = \sum q_i^2$ | 0 (mult. operator) | $[Q, \partial_i] = 2q_i$, $[Q, q_i] = 0$ |
| $f \in \bar{\mathfrak{u}}$ | $\Delta = \sum \partial_i^2$ | 2 (Laplacian) | $[\Delta, q_i] = 2\partial_i$, $[\Delta, \partial_i] = 0$ |
| $h \in \mathfrak{l}$ | $E + n/2 = \sum q_i\partial_i + n/2$ | 1 (Euler) | $[E, q_i] = q_i$, $[E, \partial_i] = -\partial_i$ |
| $E_{ij} - E_{ji} \in \mathfrak{o}(V)$ | $L_{ij} = q_i\partial_j - q_j\partial_i$ | 1 | rotations |

**Verification of $\mathfrak{sl}_2$-commutation**:
- $[Q, \Delta] = [\sum q_i^2, \sum \partial_j^2] = -4\sum q_i\partial_i - 2n = -4E - 2n$
- So $[\Delta, Q] = 4E + 2n = 4(E + n/2) + 2n - 2n = 4\mu^*(h)$ ✓ (matches $[f, e] = -h$ with appropriate normalization)

---

## $U$-Invariance vs $\bar{U}$-Invariance in $D(X^\vee)$

### $D(X^\vee)^U = $ centralizer of $Q$

$$D(X^\vee)^U = \{D \in D(X^\vee) \mid [D, Q] = 0\} = \{D \mid [D, \sum q_i^2] = 0\}$$

This means: $D$ commutes with multiplication by $Q$. Equivalently, $D(\sum q_i^2 \cdot h) = \sum q_i^2 \cdot D(h)$ for all $h$.

**Key consequence**: If $D \in D(X^\vee)^U$ and $h \in (Q)$, then $D(h) \in (Q)$. So $D(X^\vee)^U \subseteq \widetilde{D}_{X^\vee}(N_{X^\vee})$.

**This is exactly Lemma 1.10 (first claim)** — it works because $U$ doesn't move the base, so $U$-invariant operators preserve the ideal of $N_{X^\vee}$.

Examples: $L_{ij} \in D(X^\vee)^U$ since $[L_{ij}, Q] = 0$ (angular momentum commutes with $r^2$). Also $E \in D(X^\vee)^U$... wait: $[E, Q] = [\sum q_i\partial_i, \sum q_j^2] = 2\sum q_i^2 = 2Q \ne 0$. So $E \notin D(X^\vee)^U$!

More carefully: $D(X^\vee)^U = \{D \mid [D, Q] = 0\}$. The $L_{ij}$ satisfy $[L_{ij}, Q] = 0$ ✓. But $[E, Q] = 2Q$, so $E \notin D(X^\vee)^U$. However, $E \in \widetilde{D}$ since $[E, Q] = 2Q \in (Q)$. So $\widetilde{D} \supsetneq D(X^\vee)^U$.

**Corrected inclusion**: $D(X^\vee)^U \subseteq \widetilde{D}_{X^\vee}(N_{X^\vee})$, but $\widetilde{D}$ is strictly larger (it also contains $E$ and other operators whose commutator with $Q$ is in $(Q)$ but not zero).

### $D(X^\vee)^{\bar{U}} = $ centralizer of $\Delta$

$$D(X^\vee)^{\bar{U}} = \{D \in D(X^\vee) \mid [D, \Delta] = 0\}$$

Does $D(X^\vee)^{\bar{U}} \subseteq \widetilde{D}$? For $D \in D(X^\vee)^{\bar{U}}$: $[D, \Delta] = 0$, but we need $[D, Q] \in (Q) \cdot D(X^\vee)$ for $D \in \widetilde{D}$.

$L_{ij} \in D(X^\vee)^{\bar{U}}$ since $[L_{ij}, \Delta] = 0$ (angular momentum commutes with Laplacian). And $[L_{ij}, Q] = 0$, so $L_{ij} \in \widetilde{D}$. ✓

But in general, $[D, \Delta] = 0$ does NOT imply $[D, Q] \in (Q)$. So $D(X^\vee)^{\bar{U}} \not\subseteq \widetilde{D}$ in general.

### $D(X^\vee)^{U, \bar{U}} = D(X^\vee)^{\mathrm{SL}_2}$

Since $U$ and $\bar{U}$ generate $\mathrm{SL}_2$:
$$D(X^\vee)^{U, \bar{U}} = D(X^\vee)^{\mathrm{SL}_2} = \{D \mid [D, Q] = [D, \Delta] = 0\}$$

By Howe duality: $D(X^\vee)^{\mathrm{SL}_2} = \mu^*(U(\mathfrak{o}(V)))$ = algebra generated by $L_{ij}$.

We have $D(X^\vee)^{\mathrm{SL}_2} \subset D(X^\vee)^U \subset \widetilde{D}$, so $D(X^\vee)^{\mathrm{SL}_2} \subset \widetilde{D}$.

---

## The Geometric Picture

On $T^*(X^\vee)$ with coordinates $(q, p)$:

| Subvariety | Equation | Meaning |
|------------|----------|---------|
| $\mu_U^{-1}(0) = \mu^{-1}(\mathfrak{u}^\perp)$ | $Q(q) = \sum q_i^2 = 0$ | Position on the quadric cone |
| $\mu_{\bar{U}}^{-1}(0) = \mu^{-1}(\bar{\mathfrak{u}}^\perp)$ | $\Delta \text{ (symbol)} = \sum p_i^2 = 0$ | Momentum on the dual quadric |
| $\mu_L^{-1}(0)$ part from $h$ | $E = \sum q_ip_i = 0$ | Orthogonality of position and momentum |
| $N_{X^\vee} = \Pi(\mu_U^{-1}(0))$ | $\sum q_i^2 = 0$ in $X^\vee$ | The quadric cone (base) |

### $U$-action on $T^*(X^\vee)$: $(q, p) \mapsto (q, p + tq)$

This preserves $\{Q(q) = 0\}$ (since it doesn't move $q$). ✓

The quotient $\mu_U^{-1}(0) / U$: on $\{Q(q) = 0\}$, $U$ acts by $p \mapsto p + tq$. Orbits are $p \mod \mathbb{C}q$. So:

$$\mu_U^{-1}(0) // U = \{(q, [p]) \mid Q(q) = 0, \; p \sim p + tq\}$$

At a smooth point $q \ne 0$ of $N_{X^\vee}$: the quotient fiber is $p / \mathbb{C}q$, which has dimension $n - 1$. The constraint $\sum q_ip_i = 0$ (from $E$) descends to the quotient since $\sum q_i(p_i + tq_i) = \sum q_ip_i + t\sum q_i^2 = \sum q_ip_i$ on $N_{X^\vee}$.

So on the smooth locus: $\mu_U^{-1}(0) // U \cong \{(q, \bar{p}) \mid Q(q) = 0, \bar{p} \in T_q^* N_{X^\vee}\} = T^*(N_{X^\vee}^{\mathrm{sm}})$.

At the singular point $q = 0$: $U$ acts trivially on $p$ (since $q = 0$), so the fiber is all of $\mathbb{C}^n$ — **the fiber jumps**.

### $\bar{U}$-action on $T^*(X^\vee)$: $(q, p) \mapsto (q + sp, p)$

This does NOT preserve $\{Q(q) = 0\}$ in general (since $Q(q + sp) = Q(q) + 2s\sum q_ip_i + s^2 Q(p) \ne 0$).

**$\bar{U}$ moves the base points off $N_{X^\vee}$**. This is why $D(X^\vee)^{\bar{U}} \not\subset \widetilde{D}$ in general.

---

## Summary: Why Lemma 1.10 Goes Wrong

The note's Lemma 1.10 claims $D(X^\vee)^{U, \bar{U}} \cong D_{X^\vee}(N_{X^\vee})$.

The issue is:

1. $D(X^\vee)^U \subset \widetilde{D}_{X^\vee}(N_{X^\vee})$ — **correct**, because $U$ doesn't move the base
2. $D(X^\vee)^{\bar{U}} \not\subset \widetilde{D}_{X^\vee}(N_{X^\vee})$ — because $\bar{U}$ moves the base off $N_{X^\vee}$
3. $D(X^\vee)^{U, \bar{U}} = D(X^\vee)^{\mathrm{SL}_2} \subset D(X^\vee)^U \subset \widetilde{D}$ — so $D(X^\vee)^{U, \bar{U}}$ IS in $\widetilde{D}$, but it's much smaller than $\widetilde{D}$

The map $H: D(X^\vee)^{U, \bar{U}} \to D_{X^\vee}(N_{X^\vee})$ is well-defined and injective (at least in the example — the $L_{ij}$ operators are clearly nonzero on $N_{X^\vee}$). But it is far from surjective: $D_{X^\vee}(N_{X^\vee})$ contains operators like $E = \sum q_i\partial_i$ (which is NOT $\mathrm{SL}_2$-invariant) and multiplication by $q_i$ (which is $\mathrm{SL}_2$-invariant only under $\mathrm{O}(V)$, not $\mathrm{SL}_2$).

After taking $L$-invariants: $H: D(X^\vee)^G \to D_{X^\vee}(N_{X^\vee})^L$ might still be an isomorphism (Thm 1.12), as analyzed in `spec/09-bft-sl2-example.md` via the Casimir.
