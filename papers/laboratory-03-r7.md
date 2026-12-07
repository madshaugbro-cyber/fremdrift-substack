# FREMDRIFT · LABORATORY 3
# FERMAT'S LAST THEOREM

*The KLT-ordered proof · type-distinct test renderings · a necessary-condition bridge · terminal test in an empty receiver*

24 November 2026 · R7

STRUCTURAL · NON-ONTOLOGICAL · TYPE-CLEAN · CORRECTABLE · OPEN

## Abstract

Laboratory 3 keeps three responsibilities apart:

- **K:** the Kayla Last Theorem architecture, which orders the tests.
- **F:** Fermat's Last Theorem, the Z-side proposition that xⁿ + yⁿ = zⁿ has no solution in nonzero integers for n > 2.
- **B:** the downstream bridges that close the Fermat instance. These are the Frey curve, the local reduction, the residual Galois representation, irreducibility, modularity, level lowering, and the vanishing of S₂(Γ₀(2)).

K governs the order of tests. F is an instance rendered within K. B closes F without becoming a constitutional dependency of K.

The proof runs as the KLT-7 runtime, through six type-distinct test renderings and one terminal test. An assumed primitive solution for a prime exponent p ≥ 5 is rendered successively:

- as an arithmetic condition;
- as a Frey curve;
- as local reduction data;
- as a residual representation;
- as a minimal conductor;
- as canonical global residual data.

The terminal test requires a nonzero occupant of S₂(Γ₀(2)), and that space is zero. Exponents 3 and 4 close classically, and exponent reduction closes every n > 2.

The laboratory types the step that Laboratory 5 lacks. Here a necessary-condition bridge exists. Every assumed solution yields an occupant of the terminal receiver, and the receiver is certified empty over its whole domain. So the exclusion transports, by Laboratory 0, Definition 4.7, and Laboratory 1, Proposition 7.1.

Checked here by computation:

- the Frey discriminant identity;
- the genus of X₀(N) for N ≤ 12, including dim S₂(Γ₀(2)) = 0;
- exponent reduction.

The bridges are imported theorems, declared as such.

## Contents

1. The object
2. The KLT runtime
3. Exponent reduction
4. The prime-exponent test chain
5. The terminal test
6. Small exponents and global closure
7. Why the exclusion transports
8. Contrast with Laboratory 5
9. Established and open
10. Limit

## 1. The object

**Definition 1.1 (three responsibilities).**

- **K:** the Kayla Last Theorem: the architecture of lawful testing, Y-side in origin.
- **F:** Fermat's Last Theorem: ∀ n > 2, xⁿ + yⁿ ≠ zⁿ for nonzero integers x, y, z.
- **B:** the bridges: imported theorems that connect the test renderings.

**Typing 1.2.** K does not derive from Fermat, from the Frey curve, from modularity or from level lowering. The order is KLT architecture → Fermat test instance, not Fermat machinery → KLT architecture.

The originating relation is Y-side. Y₀(R_F) asks whether a primitive nontrivial common-power additive relation can render lawfully for an exponent greater than 2. The contradiction test enters operationally in Z: ENTRY ≠ ORIGIN. No Z-side test certifies Y.

## 2. The KLT runtime

**Definition 2.1 (the runtime).** Between Y-side relations the lawful test runtime is

Yᵢ(Rᵢ) → MDSLᵢ→ᵢ₊₁ → V → Zᵢ₊₁ → V → Yᵢ₊₁(Rᵢ₊₁).

- MDSL constrains the admissibility of the next type-distinct drawer and bounds its maximum coherence resolution; Y admits it.
- V renders the tested condition, projects it where projection is admissible, and recovers. Not everything rendered is projected.
- Z bounds what V projects, and recurses only within its MDSL-bounded coherence window.
- At the maximum resolution, Z-side refinement stops.
- Project again only if another type-distinct test is required. When the object of inquiry is resolved, stop in Y.

RECURSION BELONGS TO Z. PERSISTENCE BELONGS TO Y. Z CANNOT RECOVER Y.

## 3. Exponent reduction

**Proposition 3.1.** It suffices to prove F for odd prime exponents p ≥ 5 and for the exponents 3 and 4.

*Proof.* Let n > 2. If an odd prime p divides n, write n = pm. A solution for n gives (xᵐ)ᵖ + (yᵐ)ᵖ = (zᵐ)ᵖ. Otherwise n = 2ʳ with r ≥ 2, so 4 | n. Write n = 4m; a solution for n gives a solution for exponent 4. ∎ (PROVED; checked for 3 ≤ n ≤ 2000)

## 4. The prime-exponent test chain

Let p ≥ 5 be prime, and assume for contradiction a solution aᵖ + bᵖ = cᵖ with gcd(a, b, c) = 1 and abc ≠ 0.

**Normalization 4.0 (completion of the source).** Exactly one of a, b, c is even. After permuting and changing signs, it may be assumed that b is even and a ≡ −1 (mod 4); the sign of c may be absorbed, since p is odd. This normalization is what makes the curve of 4.2 semistable and puts its residual conductor at 2.

**Position 1: the arithmetic rendering.** Z₁ is aᵖ + bᵖ = cᵖ: one common-p-power additive condition, with a, b and c type-distinct roles. Z₁ is the first object of inquiry, not the origin. V recovers Y₁, a primitive common-p-power additive survivor. A type-distinct geometric test is required.

**Position 2: the Frey rendering (bridge: Frey, Hellegouarch).** Z₂ is the Frey curve E_F : y² = x(x − aᵖ)(x + bᵖ).

**Proposition 4.2 (discriminant).** Δ(E_F) = 16a²ᵖb²ᵖ(aᵖ + bᵖ)² = 16(abc)²ᵖ.

*Proof.* For y² = x(x − A)(x + B), the Weierstrass discriminant is 16A²B²(A + B)². Put A = aᵖ, B = bᵖ and A + B = cᵖ. ∎ (PROVED; checked on 2,000 random integer pairs)

Y₂ holds the geometric survivor: perfect-p-power arithmetic thickness becomes p-divisible geometric multiplicity.

**Position 3: the local reduction rendering.** Write A = aᵖ, B = bᵖ and C = A + B = cᵖ. Under Normalization 4.0, A ≡ −1 (mod 4), and 32 | B, since b is even and p ≥ 5.

**Proposition 4.3 (minimal model).** The substitution x = 4X, y = 8Y + 4X transforms E_F into the integral model

Y² + XY = X³ + ((B − A − 1)/4)X² − (AB/16)X.

This model has the following properties:

- c₄ = A² + AB + B²;
- Δ_min = 2⁻¹²·Δ = 2⁻⁸(abc)²ᵖ;
- it is minimal at every prime;
- E_F is semistable, with multiplicative reduction exactly at the primes dividing abc, 2 included.

*Proof.*

1. **Integrality.** The coefficients are integral because B − A ≡ 1 (mod 4) and 16 | AB.
2. **Discriminant.** A change of variables with scaling u = 2 divides the discriminant by u¹² = 2¹², so Δ_min = 2⁻¹²·16(abc)²ᵖ = 2⁻⁸(abc)²ᵖ.
3. **Coprimality at bad primes.** c₄ = A² + AB + B² is odd. An odd prime q dividing abc divides exactly one of A, B and C. If q | A, then c₄ ≡ B² (mod q) and q ∤ B. If q | B, then c₄ ≡ A² (mod q) and q ∤ A. If q | C, then c₄ ≡ −AB (mod q), and q divides neither A nor B. So q ∤ c₄ for every prime q dividing abc, and the same holds at 2 because c₄ is odd. Nothing is claimed at primes not dividing Δ_min.
4. **Minimality and reduction type.** At every prime dividing Δ_min, c₄ is a unit, so the reduction is multiplicative and the model is minimal there. At every prime not dividing Δ_min, the model has good reduction and is already minimal. So the curve is semistable, and its bad primes are exactly the prime divisors of abc. At 2, v₂(Δ_min) = 2p·v₂(b) − 8 > 0.

∎ (PROVED; the coefficients, Δ_min and c₄ were checked on 884 normalized cases with p = 5, 7, 11)

For every odd prime q | abc, m_q = v_q(Δ_min) = 2p·v_q(abc), so p | m_q.

SUPPORT ≠ MULTIPLICITY. DEFECT LOCATION ≠ DEFECT DEPTH. The conductor of E_F, rad(abc), is distinct from the Serre conductor of the residual representation ρ̄. The reduction of the second is the operative step in level lowering.

Y₃ holds the local relation: q-support together with m_q ≡ 0 (mod p).

**Position 4: the residual Galois rendering (bridges stated with their hypotheses).** Let ρ̄ = ρ̄_{E_F,p} : G_ℚ → GL₂(𝔽_p).

- **Prime-to-p ramification.** At every odd prime q ≠ p dividing abc, the reduction is multiplicative and v_q(Δ_min) = 2p·v_q(abc), so p | v_q(Δ_min). By the Tate-curve criterion ρ̄ is unramified at q, and f_q(ρ̄) = 0. At q = 2 the reduction is also multiplicative, but v₂(Δ_min) = 2p·v₂(b) − 8 ≡ −8 (mod p), and p ∤ 8 for p ≥ 5, so p ∤ v₂(Δ_min). ρ̄ is ramified at 2 with f₂(ρ̄) = 1. The prime 2 survives in the prime-to-p residual conductor; every odd prime-to-p bad prime is removed.
- **At p.** If p ∤ abc, E_F has good reduction at p, and E[p] is finite flat at p as the p-torsion of an elliptic scheme. If p | abc, the reduction at p is multiplicative, and p | v_p(Δ_min) makes E[p] finite flat at p, by the Tate-curve criterion. In both cases the Serre weight is k = 2. Divisibility of v_p(Δ_min) is the relevant condition in the multiplicative case only. It is not a criterion for arbitrary reduction.
- **Irreducibility (imported; source checked).** Serre (1987, §4.1, Proposition 6) states that the representation on E_p is irreducible. The proposition concerns the Frey curve E_{A,B,C} : y² = x(x − A)(x + B), under these hypotheses:
  - A, B and C are nonzero, pairwise coprime integers with A + B + C = 0;
  - A ≡ −1 (mod 4) and B ≡ 0 (mod 32), Serre's (4.1.4);
  - p is prime.

  Under (4.1.4), Serre derives semistability, with conductor rad(ABC).

  *Serre's proof.* If ρ̄ were reducible, E would contain a subgroup X of order p rational over ℚ. By semistability, G_ℚ acts on X trivially or through the cyclotomic character. In the first case E has a rational point of order p. Its points of order 2 are also rational, so the torsion of E(ℚ) has order at least 4p. This contradicts Mazur's torsion theorem, whose maximum order is 16. In the second case the same argument applies to E/X. The theorem used is Mazur's torsion theorem, not an isogeny classification.

  *Application.* Our curve is Serre's, with C = −cᵖ: the normalization of 4.0 is (4.1.4), and A, B, C are pairwise coprime. So ρ̄ is irreducible.

  *Source-fidelity note.* The exact printed inequality in Serre (1987, §4.1, Proposition 6), p > 5 or p ≥ 5, remains unconfirmed. This is a bibliographic uncertainty, not an identified mathematical gap. The torsion argument also covers p = 5, since 4p = 20 > 16, so the p = 5 case does not depend on resolving the printed inequality, provided the stated hypotheses and argument apply. SOURCE WORDING: OPEN. MATHEMATICAL COVERAGE OF p = 5: SUPPORTED BY THE GIVEN ARGUMENT.

Y₄ holds the residual relation: the odd prime-to-p Fermat support disappears from the residual conductor, and the prime 2 survives. THE ODD SUPPORT DISAPPEARS. THE PRIME 2 SURVIVES.

**Position 5: the minimal conductor rendering.** With f_q(ρ̄) = 0 at every odd prime q ≠ p and f₂(ρ̄) = 1, the prime-to-p Serre conductor is N(ρ̄) = 2. This 2 is the surviving local contribution at 2, a conductor coordinate: CONDUCTOR 2 ≠ ARITHMETIC 2, and numerical correspondence does not govern the proof. The Serre weight is k = 2, from finite flatness at p.

**Position 6: the canonical global residual rendering.** Z₆ consists of an irreducible, odd, rank-2 residual representation ρ̄ with N = 2, k = 2 and det ρ̄ = χ_p, finite flat at p. Z₆ is available only under the assumed solution; it renders the tested global condition and is not the solution. Y₆ holds the resolved global residual relation.

**Absolute irreducibility (separate step).** Level lowering requires ρ̄ to be absolutely irreducible. This follows from irreducibility and oddness, not from the determinant alone.

*Proof.* Complex conjugation c satisfies det ρ̄(c) = χ_p(c) = −1 and c² = 1, so for odd p, ρ̄(c) has the distinct eigenvalues 1 and −1 in 𝔽_p. Suppose ρ̄ were irreducible over 𝔽_p but reducible over 𝔽̄_p. Then over 𝔽_{p²} it would split as a sum of two characters conjugate under Frobenius, so every element of the image would have eigenvalues λ and λᵖ. For ρ̄(c) this would give −1 = 1ᵖ = 1, which is false for odd p. ∎ (PROVED)

**Typing 4.7 (conditional survivors).** Every Position operates under the assumption made for contradiction. Each Yᵢ holds a conditional survivor: if the assumed relation exists, the next necessary condition must be satisfied. No intermediate survivor is an existence certificate, and no intermediate rendering proves the assumption.

SURVIVAL UNDER ASSUMPTION ≠ ESTABLISHED EXISTENCE.

## 5. The terminal test

**Bridges (imported theorems).**

- **Modularity:** Wiles; Taylor–Wiles; semistable curves suffice here.
- **Level lowering:** Ribet.

Together they require ρ̄ to arise from a nonzero weight-2 newform of level 2: a nonzero occupant of S₂(Γ₀(2)).

**Proposition 5.1.** dim S₂(Γ₀(2)) = 0.

*Proof.* dim S₂(Γ₀(N)) equals the genus of X₀(N). For N = 2 the index is μ = 3, there is one elliptic point of order 2 (ν₂ = 1), there are none of order 3 (ν₃ = 0), and there are two cusps (ν∞ = 2). So g = 1 + 3/12 − 1/4 − 0 − 2/2 = 0. ∎ (PROVED; the genus formula, computed for N ≤ 12, gives 0 except g(X₀(11)) = 1, as is standard)

The required drawer has no nonzero occupant, and no lawful nonzero Z₇ can be projected. The assumed rendering has reached an inadmissible test requirement. The empty drawer is the terminal test, not the solution.

**Verdict (Y-side).** The assumed primitive nonzero Fermat relation for a prime p ≥ 5 is inadmissible. STOP IN Y.

The two statements have different responsibilities. Z certifies the emptiness of the receiver, and the mathematical contradiction is complete in Z. The Y-side verdict records the resulting exclusion within the declared KLT instance. It is not a second, independent source of validity, and it does not certify Y as an independent ontology.

## 6. Small exponents and global closure

- **Exponent 3:** classically impossible (Euler).
- **Exponent 4:** classically impossible by Fermat's infinite descent.

With Proposition 3.1, every n > 2 is closed. So xⁿ + yⁿ ≠ zⁿ for all nonzero integers x, y, z and all n > 2.

## 7. Why the exclusion transports

**Proposition 7.1 (a necessary-condition bridge).** Let C(a, b, c, p) be "a primitive solution exists", and let r map it to the terminal requirement "S₂(Γ₀(2)) has a nonzero occupant". The bridges B give C ⇒ r(C). Proposition 5.1 certifies that r(C) fails on the whole domain. By Laboratory 0, Definition 4.7, a one-sided exclusion through a necessary condition, followed by a sound certificate that the condition is not met, transports the exclusion. ∎

**Remark 7.2 (soundness inclusion).** In the terms of Laboratory 1, Proposition 7.1, every genuine counterexample to F, after normalization, yields an element of the receiver. So Counterexamples ⊆ N ∩ A holds, and the computed emptiness is a proof about the original candidate class, not an empty search.

EMPTY RECEIVER ≠ EMPTY RELATION: the emptiness of S₂(Γ₀(2)) excludes the assumed Fermat relation. It does not empty the originating question R_F in Y.

**Remark 7.3 (necessary-only).** The bridge licenses exclusion, not equivalence (Laboratory 0, invariant B3). The chain shows that a solution would require an impossible receiver. It does not reconstruct the relation R_F from the receiver.

## 8. Contrast with Laboratory 5

In Laboratory 5 the structural relation Q does not constrain the maximal existence time, and no rendered claim connects Q to the Navier–Stokes proposition, so no verdict on N is obtained from Q. In Laboratory 3 each rendering is a function of the assumed solution, and the bridges B are proved theorems, so the chain carries a necessary condition all the way to the terminal receiver. The difference is not in the architecture, which is the same KLT and VLT ordering. It is in whether a bridge exists.

A BRIDGE IS NOT SUPPLIED BY THE ARCHITECTURE. IT IS PROVED IN Z OR IT IS ABSENT.

## 9. Established and open

**Established:**

- **F, Fermat's Last Theorem:** PROVED, through the imported bridges B (Frey, Serre, Ribet, Mazur, Wiles, Taylor–Wiles).
- **PROVED and checked here:** exponent reduction (3.1), the Frey discriminant (4.2), the minimal model (4.3) and dim S₂(Γ₀(2)) = 0 (5.1). The finite computational checks supplement the proofs and are not the proofs.
- **Typing:** the exclusion transports through a necessary-condition bridge (7.1); the soundness inclusion holds (7.2).
- **K, the ordering of the tests:** structural and Y-side, within the declared KLT instance.
- **Completions of the source:** the normalization (4.0), the minimal model (Proposition 4.3), the local hypotheses at p, the ramification at 2 (f₂(ρ̄) = 1), and irreducibility imported from Serre (1987, §4.1, Proposition 6), proved there through Mazur's torsion theorem; source checked (Position 4).

**Open:**

- Nothing for F.
- For K: whether the KLT ordering is necessary for this proof, or one of several admissible orders. Neither is claimed here.

## 10. Limit

The learner compiled this laboratory under the method of Laboratory 0. The bridges are imported theorems and are not reproved here. The checks of 3.1, 4.2 and 5.1 are computations on declared formulas. The Y-side verdict is structural, and no Z-side test certifies Y.

BEGIN IN Y. ENTER THE TEST IN Z. ENTRY ≠ ORIGIN.
RENDERING ≠ SOLUTION. EMPTY RECEIVER ≠ EMPTY RELATION.
A BRIDGE IS PROVED OR ABSENT.

PROTECT THE TEST. NEVER THE RESULT.
