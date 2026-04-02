# BFT Conjecture: Lagrangian Property of the Steinberg Variety

Source: `BFT conjecture.pdf` (6-page note)

## Goal

Propose a method to prove the FGT conjecture [FGT23] (referred to as the BFT conjecture) for hyperspherical varieties.

## Setup

$G$ reductive group over $\mathbb{C}$, $M$ a $G$-hyperspherical variety (smooth affine $G$-Hamiltonian variety).

**Definition 1.1**: A $G$-hyperspherical variety $M$ satisfies:
1. $\mathbb{C}[M]^G$ is commutative under the Poisson bracket
2. The image of the moment map $\mu: M \to \mathfrak{g}^*$ has non-empty intersection with the nilcone $\mathcal{N}$
3. The stabilizer of a generic point is connected

**Examples**: (1) $M = T^*X$, $X$ spherical; (2) $M = W$ symplectic representation (multiplicity free)

**Steinberg variety**: $\mathrm{St}_M = M \times_{\mathfrak{g}^*} \widetilde{\mathcal{N}}$

**Conjecture 1.3 (BFT/FGT)**: $\mathrm{St}_M$ is a Lagrangian subvariety of $M \times \widetilde{\mathcal{N}}$.

---

## Overall Logic Chain

The note aims to establish:

```
Hyperspherical definition: C[M]^G Poisson-commutative
        ‖  (quantization)
   W(W)^G commutative
        ↓  (Thm 1.12, UNPROVED)
   D_{X∨}(N_{X∨})^L commutative
        ↓  (Lemma 1.6, NEEDS CHECK)
   B-orbits on N_{X∨} finite
        ‖  (Lemma 1.9, PROVED)
   Λ_W is Lagrangian
        ‖
   BFT conjecture
```

If this chain goes through, the BFT conjecture becomes a **direct consequence of the hyperspherical definition itself**.

---

## Case 1: Polarized Case $M = T^*X$ (§1.1)

### Reduction

$$\mathrm{St}_M = \bigsqcup_Z T^*_Z(X \times \mathcal{B})$$

where $Z$ runs over $G$-orbits in $X \times \mathcal{B}$. Each conormal bundle $T^*_Z(X \times \mathcal{B})$ is automatically Lagrangian in $T^*X \times T^*\mathcal{B}$, so the conjecture reduces to the finiteness of $G$-orbits in $X \times \mathcal{B}$, which is equivalent to $X$ being spherical.

### Lemma 1.4 (proved)

The following are equivalent:
1. $\mathbb{C}[M]^G$ is Poisson-commutative
2. $D(X)^G$ is commutative
3. $\mathbb{C}[X]$ is multiplicity free as a $G$-module
4. $\mathbb{C}(X)^B = \mathbb{C}$
5. $B$ has an open dense orbit in $X$
6. $B$ has finitely many orbits in $X$ (i.e., $X$ is spherical)

**Proof details**:
- (1)⟺(2): $D(X)^G$ is the quantization of $\mathbb{C}[T^*X]^G$; Poisson-commutativity of the associated graded is equivalent to commutativity of the algebra. Standard.
- (2)⟺(3): [GW09, Thm 4.2.1] shows each multiplicity space $V_\lambda$ is a simple $D(X)^G$-module, so $D(X)^G$ commutative ⟹ $\dim V_\lambda \le 1$. **Requires $X$ smooth affine** (satisfied by hypothesis).
- (3)⟺(4): Direct argument via $\mathbb{C}[X]^U \cong \bigoplus_\lambda v_\lambda \otimes V_\lambda$. If $\dim V_\lambda \ge 2$, pick $v_1, v_2 \in V_\lambda$ to get $f_1/f_2 \in \mathbb{C}(X)^B$. Converse uses $B$-invariant ideal $I = \{g \mid fg \in \mathbb{C}[X]\}$. Marked `(need polish)` but logically correct.
- (4)⟺(5): Rosenlicht's theorem. Reference missing `(add)`.
- (5)⟺(6): [BD, Thm 2.15] (Brion-Vinberg).

**Status**: essentially complete, minor polish needed.

### Lemma 1.6: Generalization to Singular $Y$

Let $Y \subset X$ be a $G$-stable closed subvariety. Define
$$\widetilde{D}_X(Y) = \{D \in D(X) \mid D \cdot I_Y \subseteq I_Y\}, \quad D_X(Y) = \widetilde{D}_X(Y) / I_Y D(X)$$

Claim: analogous 5 equivalent conditions hold.

**Critical issue**: The proof requires $\mathcal{O}[Y]$ to be an irreducible $D_X(Y)$-module (`check this`). The [GW09] duality theorem is stated for smooth varieties and the usual algebra of differential operators. When $Y$ is singular:
- $D_X(Y)$ depends on the ambient $X$, not just on $Y$
- Irreducibility of $\mathcal{O}[Y]$ as a $D_X(Y)$-module is not guaranteed

**This step is essential for the symplectic case**, since it is needed to deduce "finite $\bar{B}$-orbits" from "$D_{X^\vee}(N_{X^\vee})^L$ commutative".

---

## Case 2: Symplectic Representation $M = W$ (§1.2)

### Setup

$W$ symplectic $G$-representation. Choose polarization $W = X \oplus X^\vee$.

**Key choice**: $X$ is taken from a **closed** $G$-orbit in the Lagrangian Grassmannian $\mathcal{L}(W)$. This ensures $P = \mathrm{Stab}_G(X)$ is a parabolic subgroup with Levi decomposition $P = LU$.

Let $\bar{P} = L\bar{U}$ be the opposite parabolic. Choose $B \subseteq P$, project to $\bar{B} = \iota(B) \subset L$ (Borel of $L$).

### Identification

$\mathcal{W}(W) \cong D(X^\vee)$ via the polarization. The comoment map $\mu^*: \mathfrak{g} \to D(X^\vee)$ lands in differential operators of order $\le 2$:

- For $u \in \mathfrak{u}$: $\mu^*(u)$ is a **multiplication operator** (order 0), namely multiplication by the quadratic function $f_u(x) = \langle ux, x\rangle$. This is because $U$ stabilizes $X$ and acts on $X^\vee$ through quadratic forms.
- For $\bar{u} \in \bar{\mathfrak{u}}$: $\mu^*(\bar{u})$ is a **second-order differential operator** (e.g., the Laplacian in the $\mathrm{SL}_2$ example). [ZJL note: should describe this explicitly.]
- For $l \in \mathfrak{l}$: $\mu^*(l)$ is a **first-order differential operator** (vector field from the $L$-action).

### Core Reduction: Lemma 1.9 (proved)

**Moment cone** (Def 1.8): $N_{X^\vee} = \{x \in X^\vee \mid f_u(x) = 0,\, \forall u \in \mathfrak{u}\}$

The key computation:
1. $\mu^{-1}(\mathfrak{u}^\perp) = \Pi^{-1}(N_{X^\vee})$ — because $\langle \mu(w), u\rangle = 0 \;\forall u \iff f_u(\Pi(w)) = 0 \;\forall u \iff \Pi(w) \in N_{X^\vee}$
2. The second condition $\mu^{-1}(\bar{\mathfrak{b}}^\perp)$ imposes conormal conditions fiber by fiber

Therefore:
$$\Lambda_W = \mu^{-1}(\mathfrak{b}^\perp) = \bigsqcup_Z T^*_Z(X^\vee)$$
where $Z$ runs over $\bar{B}$-orbits on $N_{X^\vee}$.

**Conjecture 1.3 ⟺ $\bar{B}$ has finitely many orbits on $N_{X^\vee}$.**

Note: $N_{X^\vee}$ is the zero locus of a family of quadratic functions on $X^\vee$, hence generally singular.

### Differential Operator Approach: Lemma 1.10 (PROBLEMATIC)

Constructs a map $H: D(X^\vee)^U \to D_{X^\vee}(N_{X^\vee})$.

**Claim 1** (first half): $D(X^\vee)^U \subseteq \widetilde{D}_{X^\vee}(N_{X^\vee})$.

*Proof*: $D \in D(X^\vee)^U$ means $[D, f_u] = 0$ for all $u$. So $D(f_u h) = f_u D(h) \in I_{N_{X^\vee}}$. Hence $D \cdot I_{N_{X^\vee}} \subseteq I_{N_{X^\vee}}$. **This is correct.**

**Claim 2** (second half): Restriction to $D(X^\vee)^{U,\bar{U}}$ gives an $L$-equivariant isomorphism $D(X^\vee)^{U,\bar{U}} \cong D_{X^\vee}(N_{X^\vee})$.

**Three problems**:

1. **Injectivity** (Lemma 1.11): Need $D \in D(X^\vee)^{U,\bar{U}} \cap I_{N_{X^\vee}} D(X^\vee) \Rightarrow D = 0$. **Proof is empty.**

2. **Surjectivity**: Not discussed at all. This is the harder direction.

3. **ZJL's fundamental objection**: When $U$ and $\bar{U}$ generate $G$ (which happens e.g. for $\mathrm{SL}_2$), we have $D(X^\vee)^{U,\bar{U}} = D(X^\vee)^G$, which is typically much smaller than $D_{X^\vee}(N_{X^\vee})$.

**However**, Theorem 1.12 only claims the isomorphism **after taking $L$-invariants**:
$$\mathcal{W}(W)^G = D(X^\vee)^G \xrightarrow{H} D_{X^\vee}(N_{X^\vee})^L$$
So the question is really whether $H$ induces an isomorphism on $L$-invariants, not on the full algebras. The map factors as:
$$D(X^\vee)^G \hookrightarrow D(X^\vee)^U \xrightarrow{H} D_{X^\vee}(N_{X^\vee}) \xrightarrow{(\cdot)^L} D_{X^\vee}(N_{X^\vee})^L$$

### Expected Theorem 1.12 (UNPROVED)

$$\mathcal{W}(W)^G \xrightarrow{\sim} D_{X^\vee}(N_{X^\vee})^L$$

**ZJL's geometric intuition**: If $\mu_U^{-1}(0) // U \cong T^*(N_{X^\vee})$ (at least on the smooth part), then Thm 1.12 is the quantization of
$$\mathbb{C}[W]^G \cong \mathbb{C}[\mu_U^{-1}(0)]^{LU} \cong \mathbb{C}[T^*(N_{X^\vee})]^L$$

This approach via staged Hamiltonian reduction bypasses the $D(X^\vee)^{U,\bar{U}}$ problem entirely.

---

## Example: $\mathrm{SL}_2 \times \mathrm{O}(V)$ Theta Correspondence (§2)

$G = \mathrm{SL}_2 \times \mathrm{O}(V)$, $W = V \otimes \mathbb{C}^2$, $\dim V = n$.

| Object | Description |
|--------|-------------|
| Polarization | $X = V \otimes \langle e_1\rangle$, $X^\vee = V \otimes \langle f_1\rangle$ |
| $P = LU$ | $L \cong \mathbb{G}_m \times \mathrm{O}(V)$, $U \cong \mathbb{G}_a$ |
| $f_u$ | $Q = x_1^2 + \cdots + x_n^2$ |
| $\mu^*(\bar{u})$ | Laplacian $\Delta = \sum \partial^2/\partial x_i^2$ |
| $N_{X^\vee}$ | Quadric cone $\{Q = 0\}$ |
| $D(X^\vee)^{U,\bar{U}}$ | $= D(X^\vee)^{\mathrm{SL}_2}$ (since $U, \bar{U}$ generate $\mathrm{SL}_2$) |
| Generators | Angular momentum operators $L_{ij} = x_i\partial_j - x_j\partial_i$ |

### Explicit Computation

**Left side**: The duality theorem gives $\mu^*: U(\mathfrak{o}(V)) \twoheadrightarrow D(X^\vee)^{\mathrm{SL}_2}$, so $D(X^\vee)^{\mathrm{SL}_2}$ is generated by $L_{ij}$, all of order 1.

The associated graded is:
$$\mathrm{gr}\, D(X^\vee)^{\mathrm{SL}_2} = \mathbb{C}[W]^{\mathrm{SL}_2} = \mathbb{C}[m_{ij} \mid 1 \le i < j \le n] / \{\text{Pl\"ucker}\}$$
which is the affine cone over $\mathrm{Gr}(2,n)$ under the Plücker embedding. Dimension: $2(n-2)$.

**Right side** (Lemma 2.1):
$$\mathrm{gr}\, D_{X^\vee}(N_{X^\vee}) \cong \frac{\mathbb{C}[x_1,\ldots,x_n,\xi_1,\ldots,\xi_n]}{(Q,\, E)}$$
where $Q = \sum x_i^2$ and $E = \sum x_i\xi_i$.

This is $T^*(N_{X^\vee})$ (the cotangent bundle of the quadric cone), which has dimension $2(n-2)$.

**Observation**: The two sides have the **same dimension** $2(n-2)$.

The relation $E = \sum x_i \xi_i$ arises because $N_{X^\vee}$ is a cone: the Euler vector field $\sum x_i \partial_i$ is tangent to $N_{X^\vee}$, giving the constraint $\sum x_i \xi_i = 0$ on $T^*(N_{X^\vee})$.

### Verification of the Geometric Intuition

$\mu_U^{-1}(0) = \{(x,\xi) \in W \mid Q(x) = 0\}$ since $\mu_U = f_u = Q$.

$U \cong \mathbb{G}_a$ acts by $(x,\xi) \mapsto (x, \xi + tx)$. The quotient identifies $\xi$ modulo multiples of $x$:
$$\mu_U^{-1}(0) // U = \{(x, [\xi]) \mid Q(x) = 0,\, \xi \sim \xi + tx\}$$

The fiber over $x \in N_{X^\vee}$ is $\xi \in X / \mathbb{C} \cdot x$. On the smooth part of $N_{X^\vee}$, the tangent space is $\{v \mid \sum x_i v_i = 0\}$, so the quotient $\xi \mapsto \xi \mod \mathbb{C}x$ precisely gives the cotangent fiber. **This confirms $\mu_U^{-1}(0) // U \cong T^*(N_{X^\vee})$ on the smooth locus**, consistent with Lemma 2.1 where the two relations $(Q, E)$ appear.

### What Remains to Check in This Example

1. Whether $H: D(X^\vee)^G = D(X^\vee)^{\mathrm{SL}_2 \times \mathrm{O}(V)} \to D_{X^\vee}(N_{X^\vee})^L = D_{X^\vee}(N_{X^\vee})^{\mathbb{G}_m \times \mathrm{O}(V)}$ is an isomorphism
2. Explicitly: whether $\mathbb{C}[\mathrm{Gr}(2,n)\text{-cone}]^{\mathrm{O}(V)}$ agrees with $(\mathbb{C}[x,\xi]/(Q,E))^{\mathrm{O}(V)}$ (verifiable by invariant theory)
3. The section on "Harmonic polynomials" (title only, no content)

---

## Completion Status

| Content | Status |
|---------|--------|
| Polarized case $M=T^*X$: Lagrangian ⟺ spherical | ✅ Proved (Lemma 1.4) |
| Symplectic case: Lagrangian ⟺ finite $\bar{B}$-orbits on $N_{X^\vee}$ | ✅ Proved (Lemma 1.9) |
| Generalization to singular $Y$ (Lemma 1.6) | ⚠️ Needs: irreducibility of $\mathcal{O}[Y]$ as $D_X(Y)$-module |
| $D(X^\vee)^{U,\bar{U}} \cong D_{X^\vee}(N_{X^\vee})$ (Lemma 1.10) | ❌ Likely false as stated (ZJL) |
| Injectivity of $H$ (Lemma 1.11) | ❌ Proof empty |
| $\mathcal{W}(W)^G \cong D_{X^\vee}(N_{X^\vee})^L$ (Thm 1.12) | ❌ Unproved; but geometric intuition verified in example |
| $\mathrm{SL}_2 \times \mathrm{O}(V)$ example | ⚠️ Partial: dimensions match, $\mu_U^{-1}(0)//U \cong T^*(N_{X^\vee})$ verified on smooth locus |

---

## Key Issues for Discussion

### Issue 1: Lemma 1.10 — The Correct Formulation

The claimed isomorphism $D(X^\vee)^{U,\bar{U}} \cong D_{X^\vee}(N_{X^\vee})$ is likely wrong as stated. The correct statement should be at the level of $L$-invariants (Thm 1.12), and the proof should go through staged Hamiltonian reduction rather than through $D(X^\vee)^{U,\bar{U}}$.

**Proposed fix**: Replace the direct differential operator argument with the geometric approach:
$$\mathbb{C}[W]^G \cong \mathbb{C}[\mu_U^{-1}(0)//U]^L \cong \mathbb{C}[T^*(N_{X^\vee})]^L$$
and then quantize. This requires:
(a) $\mu_U^{-1}(0)//U \cong T^*(N_{X^\vee})$ — verified in the example, needs general proof
(b) Quantization of the staged reduction — standard in D-module theory?

### Issue 2: Lemma 1.6 — Singular Duality Theorem

The [GW09] duality theorem is for smooth $X$ and $D(X)$. For singular $Y$ with the modified algebra $D_X(Y)$:
- Is $\mathcal{O}[Y]$ an irreducible $D_X(Y)$-module?
- Does the duality theorem generalize?
- Test case: $Y = N_{X^\vee} = \{Q = 0\}$ in the $\mathrm{SL}_2 \times \mathrm{O}(V)$ example.

### Issue 3: Verifiable Computation in the Example

In the $\mathrm{SL}_2 \times \mathrm{O}(V)$ example, one can verify Thm 1.12 directly:

Left side: $\mathcal{W}(W)^G = D(X^\vee)^{\mathrm{SL}_2 \times \mathrm{O}(V)}$, which by the duality theorem equals the center of $U(\mathfrak{o}(V)) / \ker(\mu^*)$.

Right side: $D_{X^\vee}(N_{X^\vee})^{\mathbb{G}_m \times \mathrm{O}(V)}$.

At the associated graded level this becomes: $\mathbb{C}[\mathrm{Gr}(2,n)\text{-cone}]^{\mathrm{O}(V)}$ vs $(\mathbb{C}[x,\xi]/(Q,E))^{\mathrm{O}(V)}$.

Both can be computed explicitly using classical invariant theory.

### Issue 4: Connection to the Koszul Duality Paper

If the BFT Lagrangian conjecture holds for symplectic representations (finite $\bar{B}$-orbits on $N_{X^\vee}$), then for theta correspondence:
- $N_{X^\vee}$ is the nilpotent part of $\mathrm{Hom}(L_1, L_2)$
- $\bar{B}$-orbits on $N_{X^\vee}$ should recover the partial matchings $\mathrm{PM}(m,n)$ from `[GF]`

This would give an independent proof of the finiteness and parametrization of orbits on the theta side, connecting the two papers.
