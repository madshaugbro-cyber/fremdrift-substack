# FREMDRIFT · Laboratory 1: The Negative Simplex

*Of the Complete Model*

*Typed negative homology, admissibility-constrained completion, certified exclusion and non-compulsory realization*

21 NOVEMBER 2026 · STATE OPEN

By Mads Haugbro

STRUCTURAL · NON-ONTOLOGICAL · TYPE-CLEAN · CORRECTABLE · OPEN

## Abstract

A missing simplex, an unobserved simplex, an inadmissible simplex, an exhaustively excluded candidate and a limit of valid representation are not equivalent absences. Laboratory 1 gives a typed theory in which a realized simplicial complex is distinguished from an admissibility specification, an observation process, an exclusion certificate and a transition policy.

The paper first examines unrestricted boundary completion. Applied literally on a fixed finite vertex set, it turns any complex containing every vertex into the full simplex, so its relative homology is shifted reduced homology and not a new invariant of missing faces. Restricted to dimensions two and above, it yields flag completion. These are mathematical results, not interpretive reservations.

The paper then defines *typed negative homology* as the relative homology of a specified admissible pair and gives a conditional closure construction with existence, uniqueness, stabilization and functoriality results. The invariant belongs to the **typed object**, not to the underlying complex alone; an elementary example shows identical realized geometry with different typed negative homology. Such invariants are distinguished from simplex-level absence certificates, from observational identifiability and from set-theoretic survivor tests. The independence of constitutional completeness, saturation and obligation is formalized, and so is the independence of persistence, Return and certification. A computational section specifies three-valued verification, partial survivor selection, verified survivors of a rendering test, sound abstention and the separation of detection from executable admissibility. The symbol Ø remains outside the formal domain: it is neither an empty simplex nor an object, morphism, operator, limit, ideal completion or route.

**Main result:** boundary completeness does not entail admissibility; admissibility does not entail realization; realization does not entail obligation to extend; absence cannot be certified by a failure to find; and the ending of a test does not govern what the test examines.

## Contents

1. Type discipline
2. Unrestricted boundary completion
3. Admissibility as data, not as an automatic filling rule
4. A conditional constrained completion operator
5. Three senses of negative simplex
6. Observation is not structure
7. Certified exclusion
8. Completeness, saturation and non-compulsory continuation
9. Persistence, Return and certification
10. Ø: strict non-identification
11. Computational specification
12. Structural absence, admissibility and survivor selection
13. What the laboratory does not claim
14. Status of the results
15. Open program
16. Final result

## 1. Type discipline

Fix a finite vertex set V. Let Δ(V) denote its full abstract simplicial complex. A *realized complex* K ⊆ Δ(V) records currently realized simplices. An *admissibility specification* 𝒜 is independent data that determines which extensions of K are permitted. An *observation law* P describes how evidence is obtained from realized structures. An *exclusion procedure* acts on candidate sets. A *transition policy* specifies permitted or required moves. These objects must not be identified merely because they can be represented using sets.

For a simplex candidate σ, distinguish the following predicates:

- S(σ): the expression for σ is well-formed.
- T(σ): the expression denotes a well-typed simplex.
- B_K(σ): the full boundary of σ belongs to K.
- A_𝒜(σ | K): adjoining σ to K is admissible under 𝒜.
- R_K(σ): σ is already present in K.
- O_𝒜(σ | K): adjoining σ to K is obligatory under 𝒜.

**Domain constraint.** The adjoining predicates A_𝒜(σ | K) and O_𝒜(σ | K) apply to candidates σ not already in K. A separate convention is required to extend either predicate to realized simplices.

Well-typed realized simplices satisfy R ⇒ T ⇒ S. For unrealized extension candidates, admissibility presupposes well-typedness: A ⇒ T ⇒ S. Neither boundary completeness nor admissibility entails an obligation to adjoin: B_K ⇏ A and A ⇏ O. These implications are restricted to their respective domains.

**Definition 1.1 (boundary-complete missing face).** A *boundary-complete missing face* of dimension n ≥ 1 is a simplex σ ∉ K with ∂σ ⊆ K. This is a combinatorial fact about K. It is **not yet** an admissibility judgment, an observational finding or a mandate to fill. For n = 0 the boundary is empty; treating every absent vertex as a negative simplex would require a separate convention and is not assumed here.

## 2. Unrestricted boundary completion

Consider the candidate completion

K₀ = K,
K_{m+1} = K_m ∪ {σ ⊆ V : ∂σ ⊆ K_m},
Cl_∂(K) = ⋃_{m≥0} K_m,

with the proposed invariant H_n⁻(K) := H_n(Cl_∂(K), K).

**Theorem 2.1 (unrestricted collapse).** If K contains every vertex of a nonempty finite V, and the rule is applied in every positive dimension, then Cl_∂(K) = Δ(V).

*Proof.* Every edge has both endpoints in K, hence every edge is added at the first stage. Inductively, once all faces of dimensions below d have been added, every d-simplex has its entire boundary present and is added. Finiteness bounds the process by the maximum simplex dimension. □

If missing vertices are also admitted using the empty-boundary convention, the collapse is immediate. Thus H_n⁻(K) becomes H_n(Δ(V), K). Since Δ(V) is contractible, the long exact sequence of the pair gives, for n ≥ 1,

H_n(Δ(V), K; ℤ) ≅ H̃_{n−1}(K; ℤ).

For n = 1 this includes the reduced H₀ term; for connected K it vanishes. The algebra does not recover a distinct missing-face invariant from this closure.

**Theorem 2.2 (dimension-restricted collapse to flag completion).** Suppose K has a fixed one-skeleton, the rule adds only simplices of dimension ≥ 2, and every higher simplex whose full boundary appears is eventually added. The result is the flag (clique) complex of the one-skeleton.

*Proof.* Every graph clique of size three has its edges and therefore gains its triangle. Inductively, a clique of size d + 1 has all its d-vertex clique faces already added, so gains its d-simplex. No non-clique can be added, because its missing edge remains missing. □

**Consequence.** Unrestricted boundary closure cannot be both distinct from flag completion and more conservative than it. The collapse calls for an exact reconstruction, not for confusing syntactic possibility with mathematical admissibility.

## 3. Admissibility as data, not as an automatic filling rule

Let K ⊆ L ⊆ Δ(V) be simplicial complexes. Interpret L as a specified *admissible envelope* of realizations; it is **not** the realized complex and is **not** Ø. An envelope is a modeling choice that must be justified by independent constraints.

**Definition 3.1 (typed negative homology).** For a coefficient group G,

H_n⁻(K; L, G) := H_n(L, K; G).

This is an established relative-homology construction given a typed pair. Its use as *negative homology* is terminological and architectural. It is not a claim to a new homology functor on ordinary simplicial complexes.

The relative chain complex is

C_n(L, K; G) = C_n(L; G) / C_n(K; G),  ∂_rel[c] = [∂c],  H_n⁻ = ker ∂_rel,n / im ∂_rel,n+1.

It measures the homological difference between an admissible envelope and a realized subcomplex. **It does not count missing simplices one for one.** Relative cycles and boundaries can cancel or combine missing faces. Where individual missing-face information is required, retain a separate incidence-level object:

**Definition 3.2 (missing-face certificates).** Neg_n(K, L) = {σ ∈ L_n ∖ K_n : ∂σ ⊆ K}.

The pair (Neg_•, H_*⁻) preserves both local missing-face certificates and global homological structure; neither determines the other in general.

**Theorem 3.3 (non-collapse relative to the realized complex).** There exist typed pairs with the same K but different negative homology.

*Proof.* Let K = ∂Δ², the three-edge circle. Set L₀ = K and L₁ = Δ². Then H₂(L₀, K; ℤ) = 0 and H₂(L₁, K; ℤ) ≅ ℤ. The first pair admits no filled triangle; the second admits one but does not realize it in K. The realized complex and its ordinary homology are identical; only the admissibility data differ. □

**Interpretation.** This establishes a discriminating *typed* invariant. It does **not** establish an invariant intrinsic to K alone: no rule that reads only K can recover externally specified prohibitions absent from K's data.

## 4. A conditional constrained completion operator

A fixed envelope L permits a precise closure operator without claiming that every geometrically available simplex is admissible. For subcomplexes X ⊆ L define

F_L(X) = X ∪ {σ ∈ L : ∂σ ⊆ X},

and iterate X₀ = K, X_{m+1} = F_L(X_m). Put Cl_∂^L(K) = ⋃_{m≥0} X_m.

**Theorem 4.1 (existence, uniqueness, stabilization).** For finite L, the iteration produces the unique least fixed point of F_L above K, stabilizing after at most |L ∖ K| strict stages.

*Proof.* The operator is inflationary and monotone. Its output is a subcomplex: any face of a newly added simplex belongs to its boundary and hence to X. Since L is finite and each strict stage adds at least one simplex, the sequence stabilizes. Any fixed point containing K contains every stage by induction and therefore their union. □

**Degeneracy.** If K already contains every vertex of L, this closure reaches **all of L**: first its missing edges, then its higher faces. The construction therefore does not manufacture a third geometry between K and L. The mathematical work resides in the independently justified envelope L, not in repeated application of the boundary rule. If admissibility depends on context, order, resources or incompatible choices, a single envelope may be inadequate.

**Non-jointly-admissible alternatives.** Let 𝔄(K) be a family of admissible extensions. It may contain L₁ and L₂ without containing L₁ ∪ L₂. Then the union of individually admissible simplices need not be admissible, and no unique maximum admissible completion follows. The proper object is the **poset or category of admissible realizations**, not an invented universal closure. Any closure theorem requires additional union or compatibility hypotheses.

**Proposition 4.2 (functoriality, at the correct type).** Let PairSimp have objects (K ⊆ L) and morphisms simplicial maps f : L → L′ with f(K) ⊆ K′. Relative homology gives a functor

H_n⁻ : PairSimp → Ab,  (K ⊆ L) ↦ H_n(L, K; ℤ).

*Proof.* The chain map is well defined because f_* C_n(K) ⊆ C_n(K′); chain maps commute with boundaries, so they induce maps on homology, preserving identities and composition. □

This is functoriality **for typed pairs**. It does not justify a functor Simp → Ab obtained by silently forgetting L. For the conditional closure itself, a morphism of admissibility specifications must additionally preserve eligible fillings; arbitrary simplicial maps do not preserve the property of being a missing face, since vertices may be identified. Functoriality of any more selective closure requires an explicitly chosen morphism class.

## 5. Three senses of negative simplex

**Geometric negative simplex.** A boundary-complete absent simplex, or structured hole, in a learned or reconstructed complex. Its detection may require assumptions about sampling and learned geometry.

**Survivor-set negative simplex.** A set N of candidates remaining after earlier exclusions. It need not be a simplex, simplicial complex or homology class. Its defining operation is filtration of candidate states.

**Representational descent.** A formal string such as Δ⁻² may be writable without denoting an ordinary simplex. In augmented simplicial conventions the empty simplex may be assigned dimension −1; no negative-dimensional hierarchy follows. A terminal object in category theory is not an object with no incoming morphisms: it has a unique incoming morphism from each object. A notation of representational descent is a proposed boundary grammar, not a theorem identifying terminal objects with the cessation of all morphisms.

These three senses can be related by a **typed comparison**, but no equality between them is authorized:

GEOMETRIC MISSING FACE ≠ SURVIVOR SET ≠ REPRESENTATIONAL LIMIT.

## 6. Observation is not structure

Let θ index an underlying typed realization and P_θ its observation law. Let q(θ, σ) ∈ {0, 1} record whether σ is structurally realized. A detector receives samples from P_θ, not direct access to q.

**Theorem 6.1 (non-identifiability).** If P_θ₀ = P_θ₁ but q(θ₀, σ) ≠ q(θ₁, σ), no observation-based decision rule can have vanishing error probability under both hypotheses.

*Proof.* Any measurable decision rule has the same output distribution under both observation laws. If its probability of outputting 1 is p, its error probability is p under one hypothesis and 1 − p under the other. Their sum is 1, so at least one is at least 1/2. The argument applies at any sample size, because the joint laws also coincide. □

A persistent low-density region, a missing measured triangle and a structurally absent triangle are not automatically equivalent. Detection requires a sampling model, noise assumptions, a reconstruction procedure and, where claimed, identifiability or calibrated uncertainty bounds. Boundary expectations are *testable model claims*, not a licence to fill.

## 7. Certified exclusion

Let C be a candidate class, N ⊆ C a survivor set after prior lawful reductions, and A ⊆ C the candidates satisfying an independently defined admissibility predicate. Define Π_A(N) = N ∩ A.

Then Π_A(N) = ∅ is an exhaustive exclusion **relative to those definitions**. It becomes a proof of a target theorem only if every genuine counterexample belongs to N ∩ A. The required soundness obligation is

Counterexamples ⊆ N ∩ A.

**Proposition 7.1 (emptiness without soundness proves nothing about C).** A computed empty intersection without that inclusion is not a proof about the original candidate class.

*Proof.* If some counterexample lies outside N ∩ A, then N ∩ A = ∅ holds while the counterexample exists. □

**Worked instance (an exact interface is not a transfer).** The identities

Φ₂₅(x) = Φ₅(x⁵),  Φ₂₅(2) = 1,082,401 = 1801 · 601,  ord₁₈₀₁(2) = 25,  ord₁₈₀₁(2⁵) = 5,  1801 ≡ 2 (mod 257)

are exact. Independently, modulo 257 the nonzero 128th powers are ±1, since the multiplicative group has order 256; hence a¹²⁸ + b¹²⁸ ≢ c¹²⁸ (mod 257) for nonzero residues a, b, c, because the left side lies in {−2, 0, 2}. This is **not**, by itself, a fifth-power Fermat obstruction. A justified transfer from fifth-power candidates to the exponent-128 condition is required, and an exact cyclotomic identity does not supply one by being exact. An admissibility class A₁₈₀₁ must be specified as a predicate on the actual candidate variables, and the implication from genuine counterexamples to that predicate must be proved. Stating the target N ∩ A₁₈₀₁ = ∅ does not establish it. The target is preserved; the empty set is not manufactured.

**Certified exclusion ≠ non-observation.**
**An exact interface ≠ a complete transfer theorem.**
**A survivor ≠ a contradiction.**

## 8. Completeness, saturation and non-compulsory continuation

Let ℜ be a nonempty partially ordered family of admissible realizations and K ∈ ℜ.

**Definition 8.1.** A *constitutionally complete specification* means that membership in ℜ, admissible transition rules and their typing are defined for the chosen model; it does **not** mean that every admissible realization has occurred. Call K *saturated* if there is no L ∈ ℜ with K ≺ L. Let 𝒯 ⊆ ℜ × ℜ be the allowed transition relation, and 𝒪 ⊆ 𝒯 the transitions required by a separately stated normative or operational rule.

**Theorem 8.2 (independence by model).** Constitutional completeness does not imply saturation or obligatory continuation.

*Proof.* Take ℜ = {K, L} with K ≺ L. Specify membership and order exactly. Let 𝒯 = {(K, L)} and 𝒪 = ∅. The specification is fully defined; K is not saturated; extension is allowed; no extension is required. □

This is a consistency witness, not a deep discovery. Its importance is that **no obligation can be inferred from the existence of an admissible extension**:

∃ L ≻ K ⇏ Must(K → L).

Similarly, N ∩ A = ∅ does not demand that another candidate class be created. A lawful stopping state is compatible with a complete constitution. The *availability* of more formal strings does not make them admissible extensions.

## 9. Persistence, Return and certification

**Architectural commitments.** Two responsibilities are distinct: persistence through lawful variation and recovery, and constitutional Return with lawful termination. Their relationship does not establish their identity. Persistence is not constituted by any test. A test of persistence may end by resolution of its object or by exhaustion of lawful continuations; neither ending constitutes or governs persistence. Return is not a constitutive condition of persistence; it may be a condition of certification.

**Definition 9.1 (typed persistence predicates).** Let c denote a declared chain of lawful variations and recoveries. Define:

- Per(c): the specified responsibility satisfies the declared persistence conditions across c.
- Ret(c): the declared constitutional Return conditions are satisfied.
- Cert(c): a persistence claim about c has been justified under a declared certification procedure.

These predicates have distinct types and roles. Cert is the outcome of a test; Per is what the test examines.

**Proposition 9.2 (conditional certification).** For a declared class of completed assessments, suppose a sound certification procedure requires both persistence and Return. Then Cert(c) ⇒ Per(c) ∧ Ret(c).

*Proof.* The implication follows from the declared requirements and the soundness of the procedure. It does not make Return constitutive of persistence. □

**Proposition 9.3 (non-entailment).** Without an additional bridging premise, Per(c) ⇏ Ret(c), and ¬Cert(c) ⇏ ¬Per(c).

*Countermodel.* Take one chain c with Per(c) = 1, Ret(c) = 0, Cert(c) = 0. The persistence conditions are satisfied; the Return conditions are not; no certificate is issued. The model satisfies Definition 9.1 and Proposition 9.2 without contradiction. Hence persistence does not entail Return, and the absence of certification does not establish the absence of persistence. □

**Corollary 9.4.** Return may be required to certify a persistence claim without becoming an additional persistence event, and a certification that is withheld or fails returns no verdict against persistence. The persistence chain and the procedure that tests it must not be identified.

## 10. Ø: strict non-identification

Ø marks unaddressable openness. The written symbol is addressable; what it marks is not. Ø is **not** a simplex, the empty set, a zero chain, a negative-dimensional homology group, a missing, inadmissible or unobserved simplex, a certified exclusion, a poset top element, an ideal point, a terminal object, a functor, a closure operator, a refusal mechanism, a mathematical limit, an ideal completion or an unknown to be solved. Ø is not a route: nothing passes through it, and no return is made through it.

Cessation of an admissible derivation is a property of the specified calculus; it is not an identification of that property with Ø.

**Definition 10.1 (internal absence).** Within a declared mathematical domain, distinguish:

- *Missing:* a well-typed candidate is not realized.
- *Unobserved:* available evidence does not establish realization.
- *Inadmissible:* the declared admissibility conditions prohibit the proposed extension.
- *Excluded:* a valid exclusion certificate eliminates a specified candidate.
- *Empty:* a mathematically defined collection has no members.

These are internal distinctions. None denotes Ø.

**Proposition 10.2 (non-identification).** No construction representing missingness, emptiness, inadmissibility, non-observation or exclusion is thereby a representation of Ø.

*Justification.* Each construction is defined inside the formal domain, and Ø is excluded from that domain. Identifying an internal construction with Ø would violate the declared type restriction. This is a consequence of the adopted discipline, not a theorem establishing a mathematical property of Ø. □

**Proposition 10.3 (formal boundary).** The formal system may specify its own domain of applicability without assigning Ø a mathematical interpretation. No object, constant, predicate, morphism or limiting construction representing Ø is introduced; consequently no theorem about internal objects is promoted into a theorem about Ø.

Mathematical closure ≠ constitutional completeness ≠ Ø.

No homology class represents Ø. No completion reaches it. No formal construction derives it.

## 11. Computational specification

For a finite typed pair (K ⊆ L), computation is direct:

```text
INPUT:  finite simplicial complexes K ⊆ L; coefficient field F
CHECK:  downward closure of K and L; K ⊆ L
FOR each dimension n:
    build oriented boundary matrix ∂n on L
    form relative chain basis: n-simplices of L not in K
    reduce boundaries modulo chains supported in K
    compute βn⁻ = dim ker(∂n,rel) − rank(∂n+1,rel)
OUTPUT: relative Betti numbers βn⁻(L, K)
ALSO OUTPUT: missing-face certificates Neg_n(K, L)
```

Over ℤ, Smith normal form also detects torsion. Finite computation establishes the invariant of the **supplied pair**, not whether L accurately models real admissibility. For data-derived complexes, propagate sampling uncertainty separately. For a survivor test, supply an explicit computable predicate A, a sound reduction from the original candidates, and a certificate for any emptiness claim.

- **Worked test A:** K = ∂Δ², L = K: Neg₂ = ∅, H₂(L, K) = 0.
- **Worked test B:** K = ∂Δ², L = Δ²: one missing 2-face, H₂(L, K) ≅ ℤ.
- **Worked test C:** K = ∂Δ³, L = Δ³: one missing 3-face, H₃(L, K) ≅ ℤ.
- **Worked test D:** K = ∂Δ², unrestricted Cl_∂(K): the filled triangle appears; the result is forced by the chosen rule and is not evidence that the filling was independently admissible.

## 12. Structural absence, admissibility and survivor selection

**Scope.** This section is a downstream computational application of the typed theory, not a new definition of negative homology. Shannon entropy and predictive cross-entropy remain valid and useful; the section adds a constraint-verification and selection objective, not a replacement for information theory.

**Four types of output-relevant information.** Let x be an input, D observed evidence, K_D a complex reconstructed from D, 𝒜 typed admissibility data, and Ω(x) a finite or effectively represented set of candidate responses. A pipeline may compute:

- Gap(K_D, 𝒜): candidate structured absences;
- H_n⁻(K_D; L_𝒜(K_D)) = H_n(L_𝒜(K_D), K_D);
- Valid(ω | x, D, 𝒜) ∈ {0, 1, ?};
- Select(Ω_valid): an optional survivor choice.

Here ? means **not established**. The envelope L_𝒜(K_D) exists only under the hypotheses of section 4. Neither a nonzero relative homology group nor an inferred missing face establishes the validity of a response; the map from a geometric gap to a response constraint must be supplied and justified for the application.

**Type lock:** detection ≠ admissibility ≠ selection ≠ execution.

**Three-valued verification and sound stopping.** A binary validator is often too strong: incomplete evidence cannot generally distinguish *false* from *unverified*. Define a verification procedure

V_{x,D,𝒜} : Ω(x) → {pass, fail, unknown}.

Require **soundness**: if V(ω) = pass, the admissibility predicate A(ω | x, D, 𝒜) holds; if V(ω) = fail, its negation holds. Completeness is not assumed. Put Ω₊ = V⁻¹(pass), Ω₋ = V⁻¹(fail), Ω_unknown = V⁻¹(unknown).

The verified survivor set is Ω₊, not Ω ∖ Ω₋. If Ω₊ = ∅, the system has **no verified admissible candidate in the tested set**; it has not established that no valid answer exists.

For a validator returning one aggregate verdict per candidate, exhaustive exclusion requires every relevant candidate to receive a sound fail verdict, together with a proof of candidate coverage. Where verification is decomposed into necessary conditions, one soundly established failure suffices to exclude a candidate; unknown component verdicts may remain within an excluded candidate. The absence of verified survivors alone does not establish exhaustive exclusion. This is the discipline of section 7: failure to find is not proof of impossibility.

**Selection is partial, and execution is separate.** Let J(ω; x, D) be a well-defined selection cost. The verified selector is a *partial function*:

Sel(x, D) = arg min_{ω ∈ Ω₊} J(ω; x, D), if a minimizer exists and tie handling is specified;
Sel(x, D) = NO_VERIFIED_CANDIDATE, if Ω₊ = ∅.

NO_VERIFIED_CANDIDATE is an ordinary typed program result. **It is not Ø.** If Ω₊ ≠ ∅, selection may still be withheld by an independent policy; selecting a candidate does not entail acting on it. On an infinite candidate space, existence of a minimizer needs further hypotheses (for example compactness and lower semicontinuity) or an explicitly approximate rule.

A candidate cost may take the form

J(ω) = C_exec(ω) − τ S_explore(ω) − λ G_coherence(ω) + μ P_boundary(ω) + ν P_cross-scale(ω),

with nonnegative weights and each term defined and measured for the chosen domain. The minus sign on G_coherence is intentional: **a gain is rewarded, not penalized, in a minimization objective**. Hard admissibility constraints should not be replaced by finite soft penalties where violations are prohibited. None of these costs is a canonical universal functional.

**Proposition 12.1 (verified selection does not manufacture admissibility).** Suppose V is sound and Sel returns only elements of Ω₊. Then every returned candidate satisfies the stated admissibility predicate. If Ω₊ = ∅, the selector returns no candidate.

*Proof.* The image of Sel lies in V⁻¹(pass); soundness gives admissibility. The empty case follows from the definition of the partial selector. □

This is a conditional correctness statement, not a claim that a real validator can always be made sound. It establishes neither the truth of the evidence nor the completeness of the candidate generator.

**Countermodel 12.2 (no verified survivor ⇏ no admissible survivor).** Let Ω = {a}, where a is valid but the verifier returns unknown on a. Then Ω₊ = ∅ although a valid answer exists.

**Survivors of a rendering test.** The same discipline applies when the candidates are renderings of a source and the conditions must hold across declared coarse-grainings.

**Definition 12.3 (verified survivor set).** Let s be a source, R(s) a declared set of candidate renderings of s, G a declared family of admissible coarse-grainings, and Req a declared set of conditions on a rendering under a coarse-graining (for example: correctness is preserved, agency is removed, phenomenology is removed). With a sound three-valued verifier V as above, define

Π(s) = {t ∈ R(s) : V returns pass for every condition in Req under every g ∈ G}.

Each condition in Req is necessary: t is admissible exactly when every condition in Req holds under every g ∈ G.

Π(s) is set-valued. It is not a claim that an unrestricted quantifier over every imaginable coarse-graining is executable: R(s), G, Req and the comparison relations must be declared.

**Proposition 12.4 (an empty survivor set is not a prohibition).** (i) Π(s) = ∅ does not entail that s, or any rendering of it, is forbidden. (ii) Forbiddenness of s follows when, in addition: R(s) covers every relevant candidate; every candidate receives a sound fail verdict for at least one necessary condition under at least one declared coarse-graining; and a justified bridge establishes that a source with no admissible rendering is forbidden. Unresolved verdicts concerning other conditions may remain. The requirement is exhaustive exclusion of candidates, not exhaustive resolution of every condition.

*Proof.* (i) Let R(s) = {t}, with t satisfying every required condition, and let the verifier return unknown for at least one condition and pass for all others. Then Π(s) = ∅ while an admissible rendering exists. (ii) By soundness, every candidate violates at least one necessary condition. By necessity, no such candidate satisfies the complete admissibility predicate. By coverage, no admissible rendering exists within the relevant candidate class. The justified bridge establishes the prohibition of s. No determination of the remaining conditions is required for this exclusion. □

**Corollary 12.5 (economy of certified exclusion).** Once a candidate has been soundly excluded by failure of a necessary condition, further resolution of its other conditions cannot alter that exclusion verdict under the same admissibility specification and valid justification. Such further assessment is not required for the exclusion certificate. It may remain admissible for an independent responsibility. A correction of the exclusion grounds, or a change of the declared specification, requires renewed adjudication.

*Proof.* By soundness the failed condition is false; by necessity the candidate is inadmissible whatever the values of the other conditions. A change in that conclusion requires a change of the specification or of the soundness of the failing verdict. □

**Worked instance.** A candidate has three necessary conditions, with verdicts A = fail, B = unknown, C = unknown. The candidate is excluded. The unresolved conditions do not suspend the established exclusion, and their resolution is not constitutive of the negative verdict. One necessary veto blocks passage.

**Unresolved condition ≠ unresolved candidate.** A candidate may be determinately excluded while some of its conditions remain undetermined. The unknown verdicts are kept where they arise: they are neither converted into negative verdicts nor permitted to invalidate the justified exclusion. The negative verdict reaches s only within its demonstrated scope and through its justified bridge, and the exclusion acquires no authority over unrelated claims.

Selection from Π(s) remains partial and independently authorized, as for Sel. No survivor is owed realization.

**Relation to predictive learning.** Cross-entropy training optimizes a predictive distribution under a chosen objective. It does not by itself prove that every generated claim satisfies independent structural constraints. Nor is predictive training incompatible with verification: a candidate generator can be probabilistic while a separate verifier checks typed conditions. The distinction is between **probability-weighted proposal** and **constraint-certified acceptance**, not between two exclusive kinds of mathematics. Architectural typing of model classes is not an empirical classification of present-day language models; claims about hallucination, global coherence, grounding or cross-domain performance require operational metrics and experiments. Negative homology cannot by itself certify the global consistency of a model's outputs.

**Operational test and failure accounting.** An evaluation should report separately: (i) detection precision and recall for planted structured gaps; (ii) identifiability under the observation law; (iii) validator soundness and unknown rate; (iv) survivor coverage relative to a specified candidate class; (v) selection utility conditional on verification; and (vi) abstention frequency and error. False exclusion is reported independently of false acceptance. The distinction between *unknown* and *excluded* is the difference between a bounded observation and a certified negative result.

## 13. What the laboratory does not claim

- A new homology functor on ordinary simplicial complexes. Typed negative homology is relative homology of a typed pair.
- An invariant intrinsic to K alone.
- That any envelope L correctly models real admissibility.
- That any particular exclusion target, including N ∩ A₁₈₀₁ = ∅, has been established.
- That every persistence claim requires Return, or that any certification governs persistence.
- That the mathematical model exhausts the constitutional architecture.
- That Ø has any mathematical property.
- That its formal results are deep. Their value is that they block illicit promotions and make the obligations exact.

## 14. Status of the results

**Architectural commitments, not proved.** The type discipline of section 1. The commitments on persistence, Return and certification in section 9. The placing of Ø outside the formal domain, and that Ø is not a route (section 10).

**Standard results, restated.** The isomorphism after Theorem 2.1 is the long exact sequence of a pair with contractible total space. Theorem 2.2 is the characterization of the flag complex. Definition 3.1, Theorem 3.3 and Proposition 4.2 are ordinary relative homology and its functoriality on pairs. Theorem 4.1 is the least-fixed-point construction for a monotone inflationary operator on a finite lattice. Theorem 6.1 is the two-point bound for indistinguishable hypotheses. Their statements here are new only in being typed for admissibility.

**Proved from substantive premises.** Theorem 2.1 and the collapse it yields; the degeneracy of section 4; Proposition 7.1 and the arithmetic of the worked instance in section 7.

**Elementary, or restatements of their premises.** Theorem 8.2, Propositions 9.2, 9.3, 10.2, 10.3, 12.1 and 12.4, and Corollaries 9.4 and 12.5.

**Countermodels.** Theorem 3.3, Theorem 8.2, Proposition 9.3, Countermodel 12.2 and Proposition 12.4 (i).

**Definitions that carry weight.** Boundary-complete missing face (1.1), typed negative homology (3.1), missing-face certificates (3.2), completeness and saturation (8.1), typed persistence predicates (9.1), internal absence (10.1) and verified survivor set (12.3).

**Not established.** A canonical admissibility structure intrinsic to an enriched K; any transfer from fifth-power candidates to the exponent-128 condition; a typed interface between persistence and Return.

**Review.** The proofs were checked by Claude. None has been independently reviewed.

## 15. Open program

The following are research questions, not established theorems.

1. **Intrinsic enrichment.** Can a canonical admissibility structure be reconstructed from a suitably enriched K (a typed constraint sheaf, local compatibility data, or an admissibility oracle) without importing arbitrary external choices? If so, specify the enriched category and prove naturality.
2. **Local-to-global obstruction.** Under what conditions do locally admissible fillings admit a jointly admissible global extension? Where they do not, which obstruction theory detects the incompatibility without converting local permissions into global obligations?
3. **Beyond relative Betti numbers.** Which filtered, persistent, sheaf-theoretic or categorical invariants retain missing-face information that relative homology loses? Give explicit examples and comparison maps.
4. **Identifiability.** Which observation models allow consistent recovery of Neg_n(K, L) or H_n(L, K), and which admit observationally indistinguishable but structurally different typed pairs?
5. **Exclusion certification.** Which proof systems generate independently checkable certificates that N ∩ A = ∅ while retaining the soundness inclusion from the original counterexample class?
6. **Governance.** How should permission, prohibition and obligation be represented without confusing mathematical admissibility with normative authority? Any such mapping must state its own semantics.
7. **Persistence and Return.** Can a typed interface between persistence and Return be formalized without collapsing their responsibilities, and with certification typed as a test that does not govern persistence?
8. **Internal limits.** Can the limits of a formal language be characterized entirely internally while preserving the prohibition on representing Ø?
9. **Review.** Obtain independent review of every proof in this paper.

None of these questions licenses the claim that the constitution is missing a component. A complete framework may contain open mathematical questions about its representations and applications.

## 16. Final result

Laboratory 1 separates operations that the phrase *negative simplex* can group together:

BOUNDARY-COMPLETE ABSENCE ⇏ ADMISSIBLE FILLING
ADMISSIBLE FILLING ⇏ ACTUAL REALIZATION
ACTUAL REALIZATION ⇏ OBLIGATION TO EXTEND
UNOBSERVED CANDIDATE ⇏ CERTIFIED EXCLUSION
FORMALLY WRITABLE EXPRESSION ⇏ VALID STRUCTURE
WITHHELD CERTIFICATION ⇏ ABSENCE OF PERSISTENCE

The invariant established is relative homology on a **typed admissibility pair**, with separate simplex-level absence certificates and independent proof obligations for observation, exclusion and continuation. Its non-collapse is relative to the admissibility data; no novelty of ordinary relative homology is asserted.

- **The negative simplex is not a command to fill.**
- **The boundary does not authorize its own interior.**
- **Absence does not certify exclusion.**
- **Exclusion must be proved.**
- **Exhaustive exclusion does not require exhaustive knowledge.**
- **Necessity governs the test, not the availability of further testing.**
- **Admissibility does not create obligation.**
- **Completeness does not require saturation.**
- **A test does not govern what it tests.**
- **Ø is not the missing simplex, and Ø is not a route.**

The theory stops where its warranted statements stop. No theorem, bridge, object or continuation is supplied merely because notation permits one.

*Protect the test. Never the result.*
