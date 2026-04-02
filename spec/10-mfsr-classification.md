# Classification of Multiplicity Free Symplectic Representations (Knop 2006)

Source: Friedrich Knop, "Classification of multiplicity free symplectic representations", J. Algebra 301(2):531–553, 2006. [arXiv:math/0505268](https://arxiv.org/abs/math/0505268)

PDF saved at: `references/Knop2006-multiplicity-free-symplectic.pdf`

---

## Context: Relation to Hyperspherical Varieties

By the BFT conjecture note (Def 1.1), a symplectic representation $W$ of $G$ is a hyperspherical variety if and only if $W$ is a **multiplicity free symplectic representation (MFSR)**. So Knop's classification gives the **complete list of hyperspherical varieties of symplectic representation type**.

The other class of hyperspherical varieties is $M = T^*X$ where $X$ is a spherical variety. These are classified separately (e.g., by Brion, Luna, Vust, etc.).

---

## Definition

A symplectic representation $G \to \mathrm{Sp}(V)$ is **multiplicity free (MFSR)** if any of the following equivalent conditions holds:
- $\mathcal{W}(V)^G$ is commutative (Weyl algebra invariants)
- $\mathbb{C}[V]^G$ is Poisson-commutative
- $U(\tilde{\rho})^G: Z(\mathfrak{g}) \to \mathcal{W}(V)^G$ is "almost surjective" ($\mathcal{W}(V)^G$ is a finitely generated $Z(\mathfrak{g})$-module)

**Key structural theorem** (Knop, Thm 1.1): Every MFSR is **cofree**: $\mathbb{C}[V]^G$ is a polynomial ring and $\mathbb{C}[V]$ is a free $\mathbb{C}[V]^G$-module.

---

## Two Well-Known Families

### Howe dual pairs (type 1 examples)

$\langle 1.1 \rangle$: $G = \mathrm{Sp}_{2m} \times \mathrm{SO}_p$ acting on $V = \mathbb{C}^{2m} \otimes \mathbb{C}^p$

This is the **theta correspondence** case. The $\mathrm{SL}_2 \times \mathrm{O}(V)$ example in the BFT note is the special case $m = 1$.

### Cotangent type (type 2 examples)

$V = U \oplus U^*$ with the standard symplectic form. Then $\mathcal{W}(V) \cong D(U)$ (polynomial-coefficient differential operators), and $V$ is an MFSR iff $\mathbb{C}[U]$ is multiplicity free as a $G$-module.

These were previously classified by Kac, Benson-Ratcliff, and Leahy.

---

## Terminology

- **Type 1**: $V$ is irreducible as a $\mathfrak{g}$-module (symplectic irreducible)
- **Type 2**: $V = U \oplus U^*$ where $U$ is irreducible and not symplectic. Denoted $T(U)$.
- **Indecomposable**: Not a direct sum of two non-trivial symplectic representations
- **Saturated**: $\rho(\mathfrak{g})$ is self-normalizing in $\mathfrak{sp}(V)$ (maximal among MFSR with the same semisimple part)

Every MFSR is a direct sum of indecomposables (Thm 2.1), and every MFSR can be uniquely "saturated" (Thm 2.3).

---

## Classification Tables

### Table 1: Indecomposable MFSRs of Type 1

| Label | $(\mathfrak{g}, V)$ | Conditions | rank | $W_V$ | generic isotropy $\mathfrak{l}$ |
|-------|---------------------|------------|------|--------|------|
| $\langle 1.1 \rangle$ | $\mathfrak{sp}_{2m} \otimes \mathfrak{so}_p$ | $2m \ge p = 2n \ge 4$ | $n$ | $D_n$ | $\mathfrak{sp}_{2m-p} + \mathfrak{t}_n$ |
| | | $2m \ge p = 2n+1 \ge 3$ | $n$ | $B_n$ | $\mathfrak{sp}_{2m-p} + \mathfrak{t}_n$ |
| | | $2 \le 2m < p$ | $m$ | $C_m$ | $\mathfrak{so}_{p-2m} + \mathfrak{t}_m$ |
| $\langle 1.2 \rangle$ | $\mathfrak{sp}_{2m}$ (defining) | $m \ge 1$ | $0$ | — | $\mathfrak{sp}_{2m-1}$ |
| $\langle 1.3 \rangle$ | $\mathfrak{sp}_{2m} \otimes \mathfrak{spin}_7$ | $m=1$ | $1$ | $A_1$ | $\mathfrak{sl}_3 + \mathfrak{t}_1$ |
| | | $m=2$ | $3$ | $C_2 + A_1$ | $\mathfrak{t}_2$ |
| | | $m=3$ | $6$ | $C_3 + B_3$ | $0$ |
| | | $m \ge 4$ | $7$ | $D_4 + B_3$ | $\mathfrak{sp}_{2m-8}$ |
| $\langle 1.4 \rangle$ | $\mathfrak{sl}_2 \otimes \mathfrak{spin}_9$ | | $2$ | $2A_1$ | $\mathfrak{sl}_3 + \mathfrak{t}_1$ |
| $\langle 1.5 \rangle$ | $\mathfrak{spin}_n$ | $n=11$ | $1$ | $A_1$ | $\mathfrak{sl}_5$ |
| | | $n=12$ | $1$ | $A_1$ | $\mathfrak{sl}_6$ |
| | | $n=13$ | $2$ | $B_2$ | $\mathfrak{sl}_3 + \mathfrak{sl}_3$ |
| $\langle 1.6 \rangle$ | $S^3\mathfrak{sl}_2$ | | $1$ | $A_1$ | $0$ |
| $\langle 1.7 \rangle$ | $\wedge^3 \mathfrak{sl}_6$ | | $1$ | $A_1$ | $\mathfrak{sl}_3 + \mathfrak{sl}_3$ |
| $\langle 1.8 \rangle$ | $\wedge^3_0 \mathfrak{sp}_6$ | | $1$ | $A_1$ | $\mathfrak{sl}_2$ |
| $\langle 1.9 \rangle$ | $\mathfrak{sl}_2 \otimes G_2$ | | $1$ | $A_1$ | $\mathfrak{sl}_2 + \mathfrak{t}_1$ |
| $\langle 1.10 \rangle$ | $\mathfrak{sp}_4 \otimes G_2$ | | $4$ | $C_2 + G_2$ | $0$ |
| $\langle 1.11 \rangle$ | $E_7$ (minuscule) | | $1$ | $A_1$ | $E_6$ |

**Note**: $\langle 1.1 \rangle$ is the **Howe dual pair** family — the theta correspondence. The BFT note example $\mathrm{SL}_2 \times \mathrm{O}(V)$ is $\langle 1.1 \rangle$ with $m = 1$.

### Table 2: Indecomposable MFSRs of Type 2

| Label | $(\mathfrak{g}, V)$ | Conditions | rank | $W_V$ | generic isotropy $\mathfrak{l}$ |
|-------|---------------------|------------|------|--------|------|
| $\langle 2.1 \rangle$ | $T(\mathfrak{sl}_m \otimes \mathfrak{sl}_n)$ | $m \ge n \ge 2$ | $n$ | $A_{n-1}$ | $\mathfrak{gl}_{m-n} + \mathfrak{t}_{n-1}$ |
| $\langle 2.2 \rangle$ | $T(\wedge^2 \mathfrak{sl}_n)$ | $n = 2m \ge 4$ | $m$ | $A_{m-1}$ | $\mathfrak{sl}_m^2$ |
| | | $n = 2m+1 \ge 5$ | $m$ | $A_{m-1}$ | $\mathfrak{sl}_m^2 + \mathfrak{t}_1$ |
| $\langle 2.3 \rangle$ | $T(S^2 \mathfrak{sl}_n)$ | $n \ge 2$ | $n$ | $A_{n-1}$ | $0$ |
| $\langle 2.4 \rangle$ | $T(\mathfrak{sl}_n)$ | $n \ge 2$ | $1$ | — | $\mathfrak{gl}_{n-1}$ |
| $\langle 2.5 \rangle$ | $T(\mathfrak{sp}_{2m})$ | $m \ge 2$ | $1$ | — | $\mathfrak{sp}_{2m-2} + \mathfrak{t}_1$ |
| $\langle 2.6 \rangle$ | $T(\mathfrak{sp}_{2m} \otimes \mathfrak{sl}_n)$ | $m \ge 2, n=2$ | $3$ | $2A_1$ | $\mathfrak{sp}_{2m-4} + \mathfrak{t}_1$ |
| | | $m=2, n=3$ | $5$ | $C_2+A_2$ | $0$ |
| | | $m=2, n \ge 4$ | $6$ | $C_2+A_3$ | $\mathfrak{gl}_{n-4}$ |
| | | $m \ge 3, n=3$ | $6$ | $A_3+A_2$ | $\mathfrak{sp}_{2m-6}$ |
| $\langle 2.7 \rangle$ | $T(\mathfrak{so}_m)$ | $m \ge 5$ | $2$ | $A_1$ | $\mathfrak{so}_{m-2}$ |
| $\langle 2.8 \rangle$ | $T(\mathfrak{spin}_n)$ | $n=7$ | $2$ | $A_1$ | $\mathfrak{sl}_3$ |
| | | $n=9$ | $3$ | $2A_1$ | $\mathfrak{sl}_3$ |
| | | $n=10$ | $2$ | $A_1$ | $\mathfrak{sl}_4 + \mathfrak{t}_1$ |
| $\langle 2.9 \rangle$ | $T(G_2)$ | | $2$ | $A_1$ | $\mathfrak{sl}_2$ |
| $\langle 2.10 \rangle$ | $T(E_6)$ | | $3$ | $A_2$ | $\mathfrak{so}_8$ |

**Note**: $\langle 2.1 \rangle$ with $m = n$ or $m = n+1$ is the **Rankin-Selberg / GGP for GL** case. Specifically:
- $T(\mathfrak{sl}_n \otimes \mathfrak{sl}_n)$: FJ GGP for $\mathrm{GL}_n \times \mathrm{GL}_n$
- $T(\mathfrak{sl}_{n+1} \otimes \mathfrak{sl}_n)$: Bessel GGP for $\mathrm{GL}_n \times \mathrm{GL}_{n+1}$

---

## Decomposable MFSRs (Tables 11, 12, 22, S)

There are also decomposable MFSRs (direct sums of two or more indecomposables that are still multiplicity free). These are classified in:

- **Table 11**: type 1 + type 1 (15 families)
- **Table 12**: type 1 + type 2 (12 families)
- **Table 22**: type 2 + type 2 (5 families)
- **Table S**: building blocks with $\mathfrak{sl}_2$-links (12 entries), combined via Thm 2.6

Highlights relevant to the theta correspondence / GGP:

| Label | $(\mathfrak{g}, V)$ | Notes |
|-------|---------------------|-------|
| $\langle 11.1 \rangle$ | $\mathfrak{sl}_2 \otimes \mathfrak{so}_n \oplus \mathfrak{so}_n \otimes \mathfrak{sl}_2$ | Two copies of theta, diagonal $\mathrm{SO}_n$ |
| $\langle 11.11 \rangle$ | $\mathfrak{so}_p \otimes \mathfrak{sp}_{2m} \oplus \mathfrak{sp}_{2m}$ | Theta + defining rep |
| $\langle 12.9 \rangle$ | $\mathfrak{sp}_{2m} \oplus T(\mathfrak{sp}_{2m})$ | Type I theta + cotangent of defining |
| $\langle 22.3 \rangle$ | $T(\mathfrak{sl}_m \otimes \mathfrak{sl}_n) \oplus T(\mathfrak{sl}_n)$ | GGP + extra piece |

---

## Connection to BZSV Duality

The BZSV duality pairs hyperspherical varieties:
$$G \circlearrowright \mathscr{X} \longleftrightarrow \mathscr{X}^\vee \circlearrowleft G^\vee$$

For the Koszul duality paper:
- **Theta side** ($\mathscr{X}^\vee$): $\langle 1.1 \rangle$ with $G = \mathrm{Sp}_{2m} \times \mathrm{SO}_p$, acting on $V = \mathbb{C}^{2m} \otimes \mathbb{C}^p$ (type 1, symplectic representation). For $\mathrm{GL}$: this is $\langle 2.1 \rangle$ with $G = \mathrm{GL}_m \times \mathrm{GL}_n$ acting on $V = (\mathbb{C}^m \otimes \mathbb{C}^n) \oplus (\mathbb{C}^m \otimes \mathbb{C}^n)^*$ (type 2).
- **GGP side** ($\mathscr{X}$): $T^*(\mathrm{GL}_n)$ with $\mathrm{GL}_{n-1} \times \mathrm{GL}_n$ action (polarized, spherical variety type)

The BZSV duality maps between these two classes:
- Type 2 MFSR $\langle 2.1 \rangle$: $T(\mathfrak{sl}_m \otimes \mathfrak{sl}_n)$ ↔ $T^*(\mathrm{GL}_n)$ with $\mathrm{GL}_m \times \mathrm{GL}_n$ (Bessel/FJ GGP)

This is exactly the duality proved in `Kozual duality.tex`.

---

## Data in the Tables

For each MFSR the tables list:
- **rank**: $\dim \mathbb{C}[V]^{\mathfrak{g}}$ (number of independent invariants)
- **$W_V$**: the "little Weyl group" — a reflection group such that $\mathbb{C}[V]^G \cong \mathbb{C}[\mathfrak{a}^*]^{W_V}$
- **$\mathfrak{l}$**: the generic isotropy algebra (stabilizer of a generic point)
- **$i$** column: rank $[N:W_V]$ and whether $\phi^G: \mathbb{C}[\mathfrak{g}^*]^G \to \mathbb{C}[V]^G$ is surjective ($+$) or not ($-$)

The surjectivity of $\phi^G$ (marked $1+$) means $Z(\mathfrak{g}) \twoheadrightarrow \mathcal{W}(V)^G$, i.e., **all invariant differential operators come from the center of $U(\mathfrak{g})$**. This is exactly the Howe duality property.

For the theta case $\langle 1.1 \rangle$: always $1+$, confirming that $\mu^*: U(\mathfrak{g}_2) \twoheadrightarrow D(X^\vee)^{G_1}$ as used in the BFT example analysis.
