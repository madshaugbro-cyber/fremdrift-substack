# FREMDRIFT — Laboratory 9

## The Universal Architecture of Exclusion

Universal properties · Functorial transport · Local-to-global certification · Obstruction theory

Research proposal · R21 · 24 November 2026

Structural · non-ontological · type-clean · correctable · open

## Claim types

As in Laboratories 0 to 8: architectural commitment, definition, assumption, proposition (proved in full), countermodel, open problem, research obligation. A research obligation is a construction still required; it is not an assertion that the construction exists.

## 0. Governing question

The laboratory has two parts under one responsibility.

Part I (§§2 to 23). Which known mathematical renderings carry FREMDRIFT's certified exclusion, and under which exact conditions does a rendering carry each part of it?

Part II (§§24 to 143). Which responsibility distinctions are lost when proof structures are compressed into obstruction verdicts, and what is the least representation that keeps the distinctions lawful correction requires (G0′, Laboratory 0 §12)?

Place among the laboratories. Laboratories 1 × 4 × 7 (Laboratory 0) specify how mathematical conclusions acquire, retain, lose and recover authority. Laboratory 9 determines which responsibility distinctions are lost when proof structures are compressed into obstruction verdicts. Laboratory 10 determines what relational information is necessary to reconstruct objects and transformations.

Dependency. The exclusion responsibility belongs to the framework (Laboratory 1, certified in Laboratory 0). Known mathematics renders it and does not originate it. A rendering that fails to carry a part of the responsibility is a lossy rendering of exclusion, not a failure of exclusion (Laboratory 7, Theorem 5.7).

The purpose of Laboratory 9 is not to introduce another method of excluding candidates. In Part I it is to determine which renderings carry exclusion, what each loses, and whether any rendering returns to the source something the source did not already state. In Part II it is to determine, in declared finite models, exactly what verdicts, survival profiles and certificate states retain of the responsibility that produced them, and what they lose.

Part I investigates four relationships:

1. Universal characterization of necessary-condition regions.
2. Transport of exclusion through lawful morphisms.
3. Assembly of compatible local certificates into global certificates.
4. Generation of impossibility certificates through structural obstructions.

The governing distinction is: generalization ≠ new mathematical content. A universal formulation becomes mathematically productive only when it yields results, invariants, constructions or proof methods not already available from its individual instances.

## 1. Relation to the existing laboratories

Laboratory 0 — the engine (Laboratories 1 × 4 × 7). Already proves, at set level: sound exclusion under coverage (Proposition 5.1), the factorization criterion (5.2), sound one-sided exclusion through a rendering (5.3), the bound on lossy renderings (5.4), and certification by composite coverage under compatible assumptions (5.5). It also carries certificate covers, scoped certificates, decertification without refutation and the two-phase correction transaction (5.6 to 5.10), and G0.

Laboratory 1 — Negative Simplex. Provides certified exclusion through necessary conditions and admissibility coverage, typed negative homology H_n⁻(K; L) = H_n(L, K), and lists local-to-global obstruction as open (Laboratory 1 §15, item 2).

Laboratory 2 — The Diamond. Part VII proves, in the finite reconstruction-monotone domain, a lattice-theoretic structure of necessity: the release complex, minimal destructive releases as negative simplices, sufficient families as transversals, exclusive witnesses, and blocker and Alexander duality. Its Part II result "exclusion needs one sound failed necessary condition per candidate, with coverage" is the candidate-wise form of Proposition 9.1.

Laboratory 4 — Architecture of Rose. Separates recovery, release, passage, necessity, persistence and return.

Laboratory 7 — Relational Adjudication. Governs the transport of conclusions between representations and source objects. Its fibre verdict (Theorem 5.7) bounds what any rendering can decide, and conditional verdicts compose only under jointly consistent assumptions (Proposition 5.15 (iii)).

Laboratory 10 — The Mathematics of Relation Without Primitive Identity. A sibling laboratory determining what relational information is necessary to reconstruct objects and transformations, within Z-side rendering. Three known renderings tested here are also treated there (Heyting subobject lattices of a topos, restricted Yoneda, uniqueness of universal objects); Part I cites them as known renderings and does not depend on Laboratory 10; Part II uses Laboratory 10, Theorem 10.35 and Proposition 10.40.

Laboratories 0 and 1 are the source of the exclusion responsibility; Laboratories 2, 4 and 7 type its necessity, release and transport. Laboratory 9 tests known mathematical renderings against that source. It does not supersede Laboratories 0, 1, 2, 4 or 7. No conclusion from Laboratory 9 receives source-level authority without the corresponding bridges and certificates.

Baseline. Because Propositions 9.1 to 9.3 are already established in Laboratory 0, they are level G1 relative to the programme. The generativity test of §8 is measured against Laboratory 0 §5 and Laboratory 2 Part VII, not against the bare rule of §2.

## 2. The basic exclusion object

In the Set rendering, let a problem be represented by P = (X, A, C, 𝒩), where X is an ambient set, A ⊆ X the admissible domain, C ⊆ X the candidate class, and 𝒩 a specified family of certified necessary-condition regions. Every N ∈ 𝒩 satisfies C ⊆ N.

The elementary exclusion rule is

C ⊆ N and N ∩ A = ∅ imply C ∩ A = ∅.

This rule is the initial object of investigation, not a newly claimed theorem (Laboratory 0, Proposition 5.1).

## 2a. One rule, three readings

The three set-level propositions of §§3 to 5 are each the elementary rule applied to a particular region. The reductions are stated here so that no later construction is credited for content the rule already carries.

**Proposition 9.1a (pullback is envelope).** Let f : X → Y, N_Y ⊆ Y, C_X ⊆ f⁻¹(N_Y) and f(A_X) ∩ N_Y = ∅. Put N = f⁻¹(N_Y). Then C_X ⊆ N and N ∩ A_X = ∅, so Proposition 9.2 is the elementary rule for N.

*Proof.* C_X ⊆ N is the bridge. If x ∈ N ∩ A_X, then f(x) ∈ N_Y ∩ f(A_X) = ∅, a contradiction. ∎

**Proposition 9.1b (coverage is envelope).** Let A = ⋃_{i∈I} U_i and C ∩ U_i = ∅ for every i. Put N_i = X ∖ U_i. Then C ⊆ N_i for every i, N_* = ⋂ N_i = X ∖ A, and N_* ∩ A = ∅, so Proposition 9.3 is Proposition 9.1 for the family {N_i}.

*Proof.* C ∩ U_i = ∅ is C ⊆ X ∖ U_i. By De Morgan, ⋂ (X ∖ U_i) = X ∖ ⋃ U_i = X ∖ A, which is disjoint from A. ∎

**Proposition 9.1c (the envelope is a closure).** For a family 𝒩 of subsets of X, define cl_𝒩(S) = ⋂ {N ∈ 𝒩 : S ⊆ N}, with cl_𝒩(S) = X when no N contains S. Then cl_𝒩 is extensive, monotone and idempotent, and N_* = cl_𝒩(C) when every member of 𝒩 contains C. The exclusion verdict of Proposition 9.1 is cl_𝒩(C) ∩ A = ∅.

*Proof.* Extensive: every N in the intersection contains S. Monotone: if S ⊆ S′, every N containing S′ contains S, so the intersection for S is over a larger family and is smaller. Idempotent: every N containing S contains cl_𝒩(S), since cl_𝒩(S) ⊆ N; so the two families coincide. The last clause is the definition of N_*. ∎

Consequence. In Set, pullback, coverage and envelope are one rule (9.1b as written uses complements; Proposition 15.8 gives the same reduction in any topos, and §15 shows where it fails), and the closure cl_𝒩 is the standard Moore closure of the family. Any G2 to G4 result must therefore come from structure the sets do not carry: certificate data (§10), computability (§3, qualification), scope and assumption typing (Countermodel D), or obstruction values whose necessary-condition implication is proved independently of the answer (§6). This is invariant L9.7 located precisely.

## 3. Universal necessary-condition envelope

Assume 𝒩 ≠ ∅ and define N_* = ⋂_{N∈𝒩} N. Then C ⊆ N_*, and N_* ⊆ N for every N ∈ 𝒩. Thus N_* is the greatest lower bound of the certified necessary-condition regions in the powerset lattice of X.

**Proposition 9.1 (envelope exclusion).** If N_* ∩ A = ∅, then C ∩ A = ∅.

*Proof.* Since C ⊆ N_*, C ∩ A ⊆ N_* ∩ A = ∅. ∎

Critical qualification. The mathematical intersection is not automatically an executable certificate. If 𝒩 is infinite, establishing that its intersection avoids A may require additional mathematical arguments. The family must also consist of genuinely certified necessary conditions, not merely proposed ones. The laboratory therefore distinguishes the semantic envelope N_*, a finite or otherwise admissible certificate for the required exclusion, and the computational procedure, if any, that discovers such a certificate.

Semantic intersection ≠ computable exclusion certificate.

## 4. Functorial transport

Let f : X → Y be a function between problem domains. Suppose C_X, A_X ⊆ X and N_Y ⊆ Y. Assume C_X ⊆ f⁻¹(N_Y). This is the necessary-condition bridge. Suppose additionally f(A_X) ∩ N_Y = ∅.

**Proposition 9.2 (pullback exclusion).** Under these assumptions, C_X ∩ A_X = ∅.

*Proof.* Suppose x ∈ C_X ∩ A_X. Because x ∈ C_X, f(x) ∈ N_Y. Because x ∈ A_X, f(x) ∈ f(A_X). This contradicts f(A_X) ∩ N_Y = ∅. ∎

The proposition needs no injectivity of f (see Countermodel B).

Composition. For X →f Y →g Z,

(g ∘ f)⁻¹(N_Z) = f⁻¹(g⁻¹(N_Z)).

Consequently, certified necessary-condition transport may compose, provided the required bridges and scopes are preserved.

Research obligation 9.A. Define a category of exclusion problems whose morphisms carry the precise data required for lawful transport. Establish identity morphisms, closure under composition, preservation of admissibility conditions, certificate transport rules, scope restrictions, and conditions under which transport fails. Do not infer functoriality from the existence of arbitrary transformations.

## 5. Local-to-global exclusion

Let the admissible domain possess a cover A = ⋃_{i∈I} U_i, and suppose C ∩ U_i = ∅ for every i ∈ I.

**Proposition 9.3 (coverage exclusion).** Then C ∩ A = ∅.

*Proof.* By distributivity,

C ∩ A = C ∩ ⋃_{i∈I} U_i = ⋃_{i∈I} (C ∩ U_i) = ∅. ∎

This is elementary set theory. The deeper research question concerns certificates rather than empty intersections.

Research obligation 9.B. Define a presheaf-like assignment of exclusion-certificate data to regions of an admissibility space. Investigate whether restriction maps exist and satisfy the required identities. Then distinguish: (1) local certificates that merely cover the domain; (2) local certificates whose assumptions are compatible; (3) local certificates whose evidence can be glued; (4) global certificates requiring additional information not visible locally. The existence of a cover does not automatically establish a sheaf structure on certificates. Any gluing theorem must state its compatibility, existence and uniqueness conditions.

Local validity + coverage ≠ automatic certificate gluing.

## 6. Obstruction theory

Let P be a problem with candidate class C and admissible domain A. Suppose a mathematical construction assigns an obstruction value 𝒪(P) in a specified pointed set, group or other mathematical object with distinguished zero element. Assume the existence of an admissible candidate implies

C ∩ A ≠ ∅ ⇒ 𝒪(P) = 0.

**Proposition 9.4 (obstruction exclusion).** If 𝒪(P) ≠ 0, then C ∩ A = ∅.

*Proof.* Contraposition of the certified necessary condition. ∎

Essential distinction. The implication above must itself be established. An arbitrarily assigned nonzero quantity does not become an obstruction merely by being named one.

Research obligation 9.C. Construct nontrivial obstruction assignments and determine their mathematical domains, invariance properties, behaviour under morphisms, sensitivity to admissibility restrictions, whether they detect exclusions unavailable to simpler tests, and whether independent obstructions can be composed. The target is not to redescribe an existing contradiction. It is to discover structural invariants capable of generating new exclusion certificates. This obligation coincides with Laboratory 1 §15, item 2, which remains its owner; Laboratory 9 records it without taking it over.

## 7. Universality and representability

A universal property characterizes a mathematical object through relationships rather than a particular presentation. Laboratory 9 therefore asks whether certified exclusion admits a representable or otherwise universal formulation. Possible approaches include ordered families of necessary conditions, closure operators on candidate domains, Galois connections between candidate classes and certified constraints, functors assigning admissible exclusion data to problems, and universal objects representing classes of compatible exclusion tests.

Research obligation 9.D. For any proposed universal construction, establish: (1) the category or ordered structure in which it lives; (2) the precise universal property; (3) existence under stated assumptions; (4) uniqueness up to the appropriate isomorphism, proved for the property in question and not assumed; (5) its relationship to the Negative Simplex; (6) a nontrivial mathematical consequence.

Merely renaming the intersection N_* a universal object is insufficient; Proposition 9.1c shows that the closure-operator approach, at set level, is the standard Moore closure and is G1. The universal property must perform mathematical work.

## 8. The generativity test

The central experimental question is whether generalization creates mathematical leverage. Four levels:

G1 — Reformulation. An existing exclusion proof is expressed in a common language.

G2 — Compression. Several distinct exclusion arguments are derived from one general result.

G3 — Transfer. An exclusion certificate developed for one problem family yields a justified result in another.

G4 — Discovery. The universal structure produces a new obstruction, theorem or exclusion method not previously available in the individual formulations.

Generativity is measured as what a rendering returns to the source responsibility: G4 is a rendering that supplies the framework an obstruction or exclusion it did not already state. These levels are research classifications, not assertions of achieved results. A successful Laboratory 9 should aim beyond G1; the strongest target is G4.

Current position. Propositions 9.1 to 9.4 and 9.1a to 9.1c are G1 relative to Laboratory 0 §5. Proposition 9.1a and 9.1b compress Propositions 9.2 and 9.3 into 9.1, but the arguments compressed are themselves set-level restatements, so this is not credited as G2.

## 9. Countermodels and failure conditions

Countermodel A — False necessary condition. A proposed region N does not contain all candidates. Exclusion based on N ∩ A = ∅ is unauthorized.

Countermodel B — Lossy transport. Exclusion pulls back through any map that carries the bridge (Proposition 9.2), whether or not the map is injective. What a lossy map blocks is the converse: non-exclusion on the target does not transport to the source. Let X = {x, x′}, Y = {y}, f constant, C_X = {x}, A_X = {x′}. Then f(C_X) ∩ f(A_X) = {y} ≠ ∅, while C_X ∩ A_X = ∅. A target verdict that some image candidate is admissible does not determine that any source candidate is admissible. This is Laboratory 0 Proposition 5.4 and Laboratory 7 Theorem 5.7: the fibre {x, x′} is mixed for the source claim. Transport of exclusion is one-sided (Laboratory 0 Proposition 5.3).

Countermodel C — Incomplete cover. Local exclusion holds on every tested region, but their union is a proper subset of A. Global exclusion does not follow.

Countermodel D — Incompatible certificates. For unconditional local certificates, Proposition 9.3 glues without any compatibility condition: if C ∩ U_i = ∅ is established for every i, then C ∩ A = ∅. Incompatibility matters when each local certificate is conditional, establishing H_i ⇒ C ∩ U_i = ∅ for an assumption H_i. The cover then gives (H_1 ∧ … ∧ H_n) ⇒ C ∩ A = ∅. Let X = A = U_1 ∪ U_2 with U_1 = {a}, U_2 = {b}, C = {a}, H_1 false and H_2 true, with H_1 ∧ H_2 inconsistent with the record. Each conditional certificate is valid (the first vacuously), the combined conditional is vacuous, and C ∩ A = {a} ≠ ∅. Conditional certificates compose only under jointly consistent assumptions (Laboratory 7 Proposition 5.15 (iii); Laboratory 0 Proposition 5.5, "compatible assumptions").

Countermodel E — Vacuous obstruction. An obstruction assignment merely encodes the desired conclusion or depends on knowing the answer in advance. It provides no independent discovery mechanism.

Countermodel F — Formal generality without leverage. A universal construction exists but yields no useful theorem, transfer or computational advantage. The architecture may be correct without being generative. Proposition 9.1c is an instance.

## 10. Connection to correction and adjudication

Every result in Laboratory 9 remains subject to the existing proof-responsibility discipline (Laboratory 0). A transported certificate must retain its exact proposition, its applicable scope, its assumptions, its complete necessary dependencies, its checker evidence, and its validation and adjudication states.

If a bridge fails, dependent transported verdicts lose the authority supplied by that bridge. Independent proofs survive. If local certificate compatibility fails, the global conclusion is withheld unless another admissible cover exists. If an obstruction theorem is refuted, conclusions depending necessarily on it must be reconsidered. No universal construction receives immunity from correction. Exclusion does not select: reducing a continuation field to its admissible part determines neither whether passage occurs nor, where several continuations survive, which one (The Will of the Future, mathematical investigation, Proposition 10.1).

## 11. Research programme

Investigation I — The exclusion lattice. Construct the order-theoretic structure of certified necessary conditions. Study intersections, closure operations, finite witnesses and computability. Begin from Laboratory 2 Part VII (release complex, transversals, blocker and Alexander duality), which already proves such a structure in the finite reconstruction-monotone domain; state what Investigation I adds to it.

Investigation II — The exclusion category. Define morphisms that preserve the required exclusion bridges. Prove identity and composition laws. Identify useful functorial invariants.

Investigation III — Local certificates and gluing. Define restriction and compatibility operations on scoped certificates. Determine when local evidence supports a global certificate. Distinguish elementary coverage from genuine sheaf-theoretic structure. Begin from Laboratory 0 Proposition 5.5 and certificate covers.

Investigation IV — Generated obstructions. Seek nontrivial invariants whose nonvanishing excludes admissible candidates. Investigate their behaviour under transformations and composition. Evaluate whether the resulting machinery produces new mathematical consequences. Shared with Laboratory 1 §15, item 2.

## 12. Validation protocol

Suspended (owner ruling: abstract direction; application not important): admissible, not pursued, not owed.

Select problem families with known mathematical answers and independently verifiable exclusion arguments. Compare direct candidate analysis, necessary-condition exclusion, universal-envelope reasoning, functorial transport, local-to-global certification, and obstruction-based exclusion. Measure correctness of exclusions, completeness of dependency records, number of independently reusable certificates, transfer across problem families, computational and proof complexity, novel mathematical consequences, and correction behaviour after injected assumption failures.

The laboratory does not claim that these tests have been implemented or performed.

## 13. Governing invariants

L9.1 Generality does not imply correctness.

L9.2 Semantic necessity does not imply computable certification.

L9.3 Transformation does not imply lawful transport.

L9.4 Local exclusion does not imply global exclusion without coverage.

L9.5 Local certificate compatibility does not follow from local validity.

L9.6 A named obstruction is not a certified obstruction.

L9.7 Universal formulation does not imply new mathematical content.

L9.8 A failed bridge invalidates only the conclusions necessarily depending upon it.

L9.9 Independent evidence survives unrelated failures.

L9.10 No framework receives authority from its own coherence. (This is G0, Laboratory 0 §12.)

L9.11 Preserve exactly the distinctions required for lawful correction and reconstruction. (This is G0′, Laboratory 0 §12; instances here: Theorems 96.1 and 140.1, Proposition 104.3.)

## 14. Status of the results

Restatements of Laboratory 0 (elementary, proved): Propositions 9.1, 9.2, 9.3.

Elementary, proved here: Propositions 9.1a, 9.1b, 9.1c (9.1c is the standard Moore closure), 9.4.

Countermodels: A, B, C, D (with explicit models for B and D), E and F (schematic).

Research obligations, not results: 9.A to 9.D; Investigations I to IV; §12 (suspended).

Proved here (§15, elementary; the category-theoretic facts used are standard): Propositions 15.3 to 15.6, 15.8 and 15.9, Corollary 15.11; Countermodels 15.4, 15.7 and 15.10. Known renderings, cited (properties of the renderings, not premises of the source): subobject lattices of a topos are Heyting algebras; the initial object of a topos is strict; the Yoneda lemma; M₃ is not distributive.

Investigation V (§§16 to 23), elementary categorical deductions: Theorem 18.1, Corollary 19.1, Proposition 20.2, Proposition 23.1, Corollary 23.2. Examples: sets, presheaves, abelian groups, poset categories. Countermodel §22: strictness does not guarantee set-sized detection. Known renderings cited: Yoneda; local presentability gives a strong generating set. Mathematical correctness does not establish historical novelty.

Investigation III (§§24 to 33): Proposition 26.2 (countermodel), Theorem 27.1 and Corollary 27.2 (sheaf condition, standard), Proposition 28.1 (standard), Theorem 29.1 (torsor descent, standard), Proposition 30.1 (conditional; an instance of Proposition 9.4). Not constructed: a FREMDRIFT certificate system with torsor structure. Open: III.A to III.D; III.E closed for the double covering (§§35 to 39).

Correction-sensitive descent (§§55 to 66): research direction §§55 to 65; minimal model §66, Propositions 66.2 to 66.5, elementary, in the declared model.

Correction-sensitive certificate reconstruction (§§129 to 143): Theorems 134.1, 136.1, 140.1, Corollary 135.1, Propositions 137.2, 137.3, Countermodel 137.1; elementary or standard (closure systems, Horn implications, join-density in finite lattices).

Functorial information loss (§§117 to 128): Theorems 119.1, 120.2, 121.1, 122.1, 124.1, 124.2, Propositions 121.2, 125.1, Corollary 125.2, Countermodel 123.1; elementary, in the finite model.

Responsibility–obstruction reconstruction (§§105 to 116): Theorems 109.1, 111.2, Propositions 110.1, 111.3, Corollary 111.4, Countermodel 112.1; elementary, in the finite monotone model.

Minimal correction-complete information (§§92 to 104): Proposition 94.2, Theorems 95.1, 96.1, 98.2, 101.2, Corollaries 97.1, 98.3, Propositions 98.4, 99.2, 100.1, 104.2, 104.3, 104.4, Countermodel 99.1; standard (graph cohomology, factorization, ATMS labels, blocker duality), proved here in the declared models.

First internal global-certification obstruction (§§68 to 81): Propositions 70.2, 73.3, 75.1, 77.2, 78.1, Theorems 71.1, 74.2, 76.2 (an instance of Theorem 50.1), Corollaries 71.2, 74.3, 74.4, 77.3, Countermodel 72.1; standard graph cohomology, complete for the finite model; no transfer to an independent source problem. Literal Outcome C (§82): Propositions 82.2 and 82.3, elementary; witnessed abstractly by Proposition 26.2 and from route data by single-route admission; open for the framework's full certificate records.

Certificate transformations and the torsor boundary (§§40 to 53): Propositions 41.3, 42.2, 45.1, 46.1, 47.1, Theorem 44.1, Proposition 44.2, Theorem 50.1 (an instance of Proposition 30.1), proved; T1 to T5 conditional; stack descent and a torsor from the framework's own certificate system not established. Standard category theory throughout.

First complete obstruction certificate (§§35 to 39b): Proposition 37.2 (necessity bridge), Propositions 38.1 and 38.3 (nonvanishing; 38.3 by direct Čech computation, independent of π₁), Theorem 38.2 (exclusion), Theorem 39.1 and Corollary 39.2 (exact criterion, standard), Proposition 39.3. Elementary or standard; no historical novelty claimed.

Achieved generativity level: G1. Nothing at G2, G3 or G4 is claimed.

Numbering. Sections 54 and 83 to 91 are not used; no text is missing, and the later sections keep their numbers so that cross-references remain valid.

Review. The proofs were checked by Claude. None has been independently reviewed.

## 15. Investigation II, first results: exclusion as disjointness

Rendering. A category 𝒞 with an initial object and pullbacks is a candidate rendering of the exclusion responsibility: the candidate class and the admissible domain render as subobjects, and exclusion renders as an initial meet. The results below say exactly when such a rendering carries each part of the responsibility.

Setting. Let 𝒞 be a category with an initial object 0 and pullbacks. For an object X, Sub(X) is its poset of subobjects; the meet C ∧ A of two subobjects is their pullback, and the bottom of Sub(X), where it exists, is the image of 0 → X when that map is monic.

*Definition 15.1 (exclusion problem).* An exclusion problem in 𝒞 is a triple (X, C, A) with C and A subobjects of X. It is **excluded** when the pullback C ×_X A is initial.

In Set this is C ∩ A = ∅, the elementary rule's conclusion.

*Definition 15.2 (morphism of problems).* A morphism f : (X, C, A) → (Y, C′, A′) is a map f : X → Y such that the restriction of f to C factors through C′ and the restriction to A factors through A′. Identities and composites of such maps are again morphisms, so exclusion problems in 𝒞 form a category Excl(𝒞).

This is the bridge of Proposition 9.2 (C ⊆ f⁻¹(C′)) together with preservation of admissibility (f(A) ⊆ A′), which research obligation 9.A asked for.

**Proposition 15.3 (transport of exclusion ⇔ strict initial object).** The following are equivalent: (i) for every morphism f : (X, C, A) → (Y, C′, A′) in Excl(𝒞), if the target is excluded, so is the source; (ii) 0 is strict initial: every map W → 0 is an isomorphism.

*Proof.* (ii ⇒ i) The two factorizations give a map C ×_X A → C′ ×_Y A′ by the universal property of the pullback. If the target pullback is initial, this is a map into 0, so by strictness C ×_X A ≅ 0. (i ⇒ ii) Let u : W → 0. Take the source (W, W, W), whose pullback is W, and the target (0, 0, 0), which is excluded. Then u is a morphism of problems, since the restrictions of u to W factor through 0 by u itself. By (i), W is initial, so u is a map between initial objects and hence an isomorphism. ∎

**Countermodel 15.4 (no strict initial object).** In abelian groups the initial object 0 is not strict. Let X = ℤ with C = A = ℤ, let Y = ℤ² with C′ = ℤ × 0 and A′ = 0 × ℤ, and let f = 0. Then f is a morphism of problems, the target is excluded (C′ ∩ A′ = 0), and the source is not (C ∩ A = ℤ). Exclusion does not pull back. The zero subobject is shared by every pair of subobjects, so "meet is bottom" is not exclusion in the sense of Set.

**Proposition 15.5 (envelope exclusion needs only meets).** Let 𝒩 ⊆ Sub(X) be a family with C ≤ N for every N ∈ 𝒩, and suppose its meet N_* exists in Sub(X). If N_* ∧ A is initial and 0 is strict, then C ∧ A is initial.

*Proof.* C ≤ N_* gives C ∧ A ≤ N_* ∧ A, a map into an initial object; strictness makes C ∧ A initial. ∎

Without strictness the conclusion holds in the weaker lattice sense "C ∧ A is the bottom of Sub(X)" by monotonicity alone. Envelope exclusion therefore needs no distributivity.

**Proposition 15.6 (coverage exclusion ⇔ 0-distributivity).** Call a lattice L with bottom ⊥ **0-distributive** when c ∧ a = ⊥ and c ∧ b = ⊥ imply c ∧ (a ∨ b) = ⊥. Then finite coverage exclusion, "C ∧ U_i = ⊥ for i = 1, …, n implies C ∧ (U_1 ∨ … ∨ U_n) = ⊥", holds for all C and U_i in Sub(X) exactly when Sub(X) is 0-distributive. Every distributive lattice is 0-distributive, so it holds in any topos and any coherent category, where Sub(X) is distributive.

*Proof.* The case n = 2 is the definition, and induction on n gives the rest, since U_1 ∨ … ∨ U_n = (U_1 ∨ … ∨ U_{n−1}) ∨ U_n. Distributivity gives c ∧ (a ∨ b) = (c ∧ a) ∨ (c ∧ b) = ⊥ ∨ ⊥ = ⊥. ∎

**Countermodel 15.7 (coverage fails without 0-distributivity).** In vector spaces over a field k, let X = k², U_1 = span(e₁), U_2 = span(e₂) and C = span(e₁ + e₂). Then C ∧ U_1 = C ∧ U_2 = 0, while U_1 ∨ U_2 = k² and C ∧ k² = C ≠ 0. Local exclusion on every member of a cover does not give global exclusion. Sub(k²) contains the non-distributive diamond M₃.

**Proposition 15.8 (the reduction in a Heyting lattice).** Let Sub(X) be a Heyting algebra with bottom ⊥, and ¬U = (U ⇒ ⊥). (i) C ∧ U = ⊥ if and only if C ≤ ¬U. (ii) For finitely many U_i, ⋀ ¬U_i = ¬(⋁ U_i); if Sub(X) is complete, this holds for arbitrary families. (iii) Hence, if A = ⋁ U_i and C ∧ U_i = ⊥ for every i, the family N_i = ¬U_i consists of necessary-condition regions for C, its meet is ¬A, and ¬A ∧ A = ⊥: coverage exclusion is envelope exclusion. In a topos every Sub(X) is a Heyting algebra and its bottom is the strict initial object, so the reduction holds in every topos for finite covers, and in a Grothendieck topos, where Sub(X) is complete, for arbitrary covers.

*Proof.* (i) is the defining property of the Heyting implication with b = ⊥. (ii) For any x, x ≤ ¬(⋁ U_i) iff x ∧ ⋁ U_i = ⊥ by (i), iff ⋁ (x ∧ U_i) = ⊥ by distributivity (finite joins in any Heyting algebra; arbitrary joins in a complete one, since x ∧ − is a left adjoint), iff x ∧ U_i = ⊥ for every i, iff x ≤ ¬U_i for every i by (i), iff x ≤ ⋀ ¬U_i. (iii) C ≤ ¬U_i by (i); the meet is ¬A by (ii); and ¬A ∧ A = ⊥ by (i) with C = ¬A. ∎

No excluded middle is used: the De Morgan law in (ii) is the intuitionistically valid one.

**Proposition 15.9 (exclusion by test objects).** Let 𝒞 have pullbacks and an initial object, and let D be a class of objects that detects initiality: W is initial if and only if Hom(T, W) = ∅ for every T ∈ D. Then (X, C, A), with monos m_C : C → X and m_A : A → X, is excluded if and only if no T ∈ D has maps c : T → C and a : T → A with m_C ∘ c = m_A ∘ a.

*Proof.* By the universal property of the pullback, Hom(T, C ×_X A) is in bijection with the pairs (c, a) satisfying m_C ∘ c = m_A ∘ a. The pullback is initial if and only if these sets are empty for every T ∈ D. ∎

Examples. In Set, D = {1} detects initiality: C and A are excluded exactly when no point lies in both. In a presheaf category [𝒜^op, Set], the representables detect initiality, since Hom(y(a), W) ≅ W(a) by Yoneda and W is initial exactly when every W(a) is empty: exclusion is the absence of a common generalized element at every stage a.

**Countermodel 15.10 (no detecting class).** In abelian groups every Hom(T, W) contains the zero map, so no class D detects initiality except vacuously, and exclusion cannot be read from test objects. This is Countermodel 15.4 seen through tests.

**Corollary 15.11 (detection forces strictness).** If some class D detects initiality, the initial object is strict, so transport of exclusion holds (Proposition 15.3).

*Proof.* Let u : W → 0. Since 0 is initial, Hom(T, 0) = ∅ for every T ∈ D by detection. A map T → W would give T → W → 0, so Hom(T, W) = ∅ for every T ∈ D, and W is initial by detection. Then u is a map between initial objects, hence an isomorphism. ∎

Which D suffice, and how small D can be, is research obligation 9.A of Laboratory 10 (dense subcategories, generating families) asked for exclusion; it is listed as open item 5 below.

Consequence. The exclusion responsibility of Laboratory 1 has three parts here: envelope, transport and coverage. A rendering carries envelope whenever the meets exist (15.5). It carries transport exactly when its initial object is strict (15.3). It carries coverage exactly when its subobjects are 0-distributive (15.6). It lets exclusion be read from test objects only if a detecting class exists, and that forces strictness (15.9, 15.11). Set and every topos carry all three parts, and in them the three reduce to one (§2a, 15.8). Abelian groups lose transport and test detection (15.4, 15.10). Vector spaces lose coverage (15.7). These are lossy renderings of exclusion, not counterexamples to it. Credited at G1 to G2 at most: what is used about the renderings (strict initial objects, Heyting subobject lattices, M₃) is known.

Open, in the abstract direction:

1. Infinite covers: the condition for arbitrary joins (infinite 0-distributivity, or a frame of subobjects) and where it fails.
2. Certificate data (9.B) as a presheaf, and a cohomological obstruction as a candidate for 9.C. Taken up in Investigation III (§§24 to 33); open there as III.A to III.E.
3. A Galois connection between subobjects of candidates and families of necessary conditions, with exclusion as a fixed-point condition (9.D).
4. Whether Excl(𝒞) carries a universal property, for example as a comma or fibred category over 𝒞, that does work beyond Proposition 15.3.
5. Minimal detecting classes D (Proposition 15.9). Existence is settled by Theorem 18.1; sufficiency of a strong generating set by Proposition 23.1; necessary conditions for small detection and the minimal cardinality remain open (§23).

## 16. Investigation V: relational detection of exclusion

Strict initial objects · hom-set detection · minimal test families.

Rendering. In a category rendering of the exclusion responsibility, detection is the relational form of the exclusion test: exclusion is read from which test objects reach an object, with no access to its elements (Proposition 15.9). This investigation decides when that form exists and how large it must be.

## 17. The detection problem

Let 𝒞 be a locally small category with an initial object 0. A class D of objects detects initiality by empty hom-sets if, for every object W,

W ≅ 0 ⇔ Hom_𝒞(T, W) = ∅ for every T ∈ D.

The question is under which categorical conditions such a class exists. This is the existence component of open item 5 of §15.

*Definition 17.1 (canonical test class).* D₀ = {T ∈ Ob(𝒞) : Hom_𝒞(T, 0) = ∅}, the objects with no morphism into the initial object. It is defined without reference to any particular exclusion problem.

## 18. The detection theorem

**Theorem 18.1 (strictness–detection equivalence).** Let 𝒞 be a locally small category with initial object 0. The following are equivalent: (i) 0 is strict; (ii) some class D detects initiality by empty hom-sets; (iii) the canonical class D₀ detects initiality by empty hom-sets; (iv) every noninitial object W has no morphism W → 0.

*Proof.* (i) ⇒ (iv). Every morphism into 0 is an isomorphism, so a morphism f : W → 0 would give W ≅ 0, contradicting noninitiality.

(iv) ⇒ (iii). Let W be noninitial. Then Hom(W, 0) = ∅, so W ∈ D₀, and id_W ∈ Hom(W, W), so the emptiness condition fails for W. Now let W ≅ 0. For every T ∈ D₀, composition with the isomorphism gives Hom(T, W) ≅ Hom(T, 0) = ∅. Therefore D₀ detects initiality.

(iii) ⇒ (ii). Take D = D₀.

(ii) ⇒ (i). Let f : W → 0. Since 0 is initial, detection gives Hom(T, 0) = ∅ for every T ∈ D. A morphism g : T → W would give f ∘ g : T → 0, a contradiction, so Hom(T, W) = ∅ for every T ∈ D, and detection gives W ≅ 0. Every morphism between initial objects is an isomorphism, so f is an isomorphism, and 0 is strict. ∎

Under (i), D₀ is exactly the class of noninitial objects. The implication (ii) ⇒ (i) is Corollary 15.11.

## 19. Consequence for exclusion

**Corollary 19.1 (transport–detection equivalence).** For a locally small category with pullbacks and an initial object, the following are equivalent: (1) exclusion transports along every morphism of exclusion problems; (2) the initial object is strict; (3) some class of test objects detects initiality; (4) the canonical class D₀ detects initiality.

*Proof.* (1) ⇔ (2) is Proposition 15.3; (2) ⇔ (3) ⇔ (4) is Theorem 18.1. ∎

Transport and relational detection share exactly the same existence condition. This does not imply that a small detecting family exists.

## 20. The size problem

The canonical class D₀ may be a proper class. Theorem 18.1 settles existence of a detecting class, not of a detecting set.

*Definition 20.1 (small detection).* 𝒞 admits small initiality detection if some set D of objects satisfies W ≅ 0 ⇔ Hom(T, W) = ∅ for every T ∈ D.

**Proposition 20.2 (small detection criterion).** A small detecting family exists if and only if there is a set D ⊆ D₀ such that every noninitial object receives a morphism from at least one member of D.

*Proof.* If D detects initiality, every T ∈ D satisfies Hom(T, 0) = ∅ because 0 is initial, so D ⊆ D₀; and every noninitial W must receive a morphism from some T ∈ D. Conversely, let D ⊆ D₀ have the property. No T ∈ D maps into an initial object, since every initial object is isomorphic to 0, and every noninitial object receives a morphism from some member of D. So D detects initiality. ∎

## 21. Examples

Example A (sets). In Set the singleton 1 detects initiality: W = ∅ ⇔ Hom(1, W) = ∅. One test object suffices.

Example B (presheaves). In [𝒜^op, Set] for a small category 𝒜, the representables y(a) form a set of test objects. By Yoneda, Hom(y(a), W) ≅ W(a), and a presheaf is initial exactly when all its component sets are empty, so the representables detect initiality.

Example C (abelian groups). In Ab the zero object is not strict, and every hom-set contains a zero morphism, so no class of objects detects initiality by empty hom-sets, in agreement with Theorem 18.1.

Example D (posets). Let P be a poset with least element 0, regarded as a category. Then 0 is strict, since a morphism w → 0 requires w = 0. A detecting family is a subset D ⊆ P ∖ {0} such that every w ≠ 0 has some d ∈ D with d ≤ w. Small detection becomes an order-theoretic question: a set of nonzero elements lying below every nonzero element.

## 22. Countermodel: strictness without small detection

Let κ be a regular uncountable cardinal, and let P consist of a new least element 0 together with all ordinals α < κ ordered by the reverse of the ordinal order: for nonzero elements, α ≤_P β ⇔ α ≥ β as ordinals. The initial object 0 is strict.

Let D be a set of nonzero objects with |D| < cf(κ). Then δ = sup D < κ. For w > δ, no d ∈ D satisfies d ≤_P w, since that would require d ≥ w. So D fails to detect w. The full set of nonzero ordinals below κ does detect initiality. This gives a lower bound, not failure of small detection: any detecting family must be cofinal in κ, so its cardinality is at least cf(κ), and minimal detecting cardinalities can be made arbitrarily large.

To obtain strictness without any set-sized detecting family, take the corresponding proper-class construction, with nonzero objects indexed by all ordinals in reverse order, in a foundational setting permitting locally small large categories. Every set of ordinals is bounded above by an ordinal, so no set of nonzero test objects detects all noninitial objects, while the initial object remains strict. Strictness alone does not guarantee small detection.

## 23. Sufficient structure for small detection

The existence question is resolved; the remaining question is which additional structures guarantee a small detecting family, and its minimum cardinality. Candidate hypotheses include local presentability, a small strong generating family, accessibility, density of a small subcategory, and structural conditions on subobject lattices. These are research directions, not asserted equivalences.

A generating family need not be a detecting family. In a poset category every parallel pair of morphisms is equal, so the empty family is generating; it detects nothing unless the poset is {0}.

A strong generating family is a set 𝒢 of objects such that a monomorphism m : A ↣ B through which every morphism G → B with G ∈ 𝒢 factors is an isomorphism.

**Proposition 23.1 (strict initial object and strong generator).** Let 𝒞 have a strict initial object 0 and a strong generating set 𝒢. Then the noninitial members of 𝒢 form a small detecting family.

*Proof.* First, 0 → W is a monomorphism for every W: if x, y : V → 0, then V receives a map into 0, so V ≅ 0 by strictness, and x = y because V is initial. Let W be noninitial, and suppose no noninitial G ∈ 𝒢 has a morphism to W. Every morphism G → W then has G initial, and factors as G → 0 → W. So every morphism from a member of 𝒢 into W factors through the monomorphism 0 ↣ W, which is therefore an isomorphism, and W ≅ 0, a contradiction. Hence every noninitial W receives a morphism from a noninitial member of 𝒢. Noninitial members lie in D₀ by Theorem 18.1 (iv). By Proposition 20.2 they detect initiality. ∎

**Corollary 23.2 (locally presentable case).** A locally presentable category whose initial object is strict admits small initiality detection.

*Proof.* A locally presentable category has a strong generating set (a set of representatives of the λ-presentable objects, for a suitable regular cardinal λ). Apply Proposition 23.1. ∎

Strictness is not implied by local presentability: Ab is locally presentable and Example C shows its zero object is not strict. Local presentability with strictness is sufficient; whether it is necessary, and how the minimal detecting cardinality relates to the rank of presentability, are open.

Summary of the investigation. Relational detection of exclusion is possible exactly when the initial object is strict. Small relational detection requires additional structure; a strong generating set is enough. The existence question is closed. The minimality question remains open.

## 24. Investigation III: local certificates and gluing

Certificate presheaves · descent · local-to-global obstruction · Čech cohomology · global impossibility.

Rendering. Sheaf theory, descent and Čech cohomology are known renderings of the framework's local-to-global responsibility (Laboratory 0, Proposition 5.5; Laboratory 1 §15, item 2). This investigation tests what they carry and states the bridges a certificate system would need before an obstruction from them could certify exclusion.

## 25. Certificate data over admissible regions

Governing question. When do locally valid exclusion certificates assemble into a global certificate, and when can the failure of assembly be detected by a structural obstruction?

Three responsibilities are kept apart. Local truth: exclusion holds on each region. Local evidence: each region carries evidence certifying that exclusion. Global evidence: local certificates assemble into a global certificate without losing assumptions, dependencies or validity. Proposition 9.3 already gives local-to-global exclusion under coverage; this investigation concerns the further structure needed for local evidence to become global evidence.

*Definition 25.1 (certificate presheaf).* Let A be a topological space and O(A) its poset of open subsets. Fix a candidate class C, and let the exclusion proposition on U ⊆ A be E(U): C ∩ U = ∅. A certificate presheaf is a contravariant functor P : O(A)^op → Set whose elements are evidence objects intended to certify E(U). For every inclusion V ⊆ U there is a restriction map ρ^U_V : P(U) → P(V), with ρ^U_U = id and, for W ⊆ V ⊆ U,

ρ^V_W ∘ ρ^U_V = ρ^U_W.

These are presheaf identities. They do not establish certificate soundness.

Soundness obligation. A separate interpretation must establish that every admitted certificate p ∈ P(U) proves E(U) under its recorded assumptions. Presheaf structure ≠ certified exclusion.

## 26. The gluing problem

Let A = ⋃_i U_i be an open cover, and suppose local certificates p_i ∈ P(U_i) exist.

*Definition 26.1 (compatibility).* The family (p_i) is compatible when p_i|_{U_i ∩ U_j} = p_j|_{U_i ∩ U_j} for every i, j. A global certificate is an element p ∈ P(A) whose restriction to each U_i equals p_i.

**Proposition 26.2 (presheaf structure does not guarantee gluing).** There are certificate presheaves with compatible local certificates that admit no global certificate.

*Proof.* Let A = U ⊔ V with U and V nonempty, disjoint and open, and set C = ∅, so exclusion holds everywhere. Put P(W) = {0, 1} for W ≠ ∅ and P(∅) = {∗}; restrictions between nonempty opens are identities, and restrictions to ∅ are unique. Choose p_U = 0 and p_V = 1. Since U ∩ V = ∅, their restrictions to the overlap agree. A global certificate is 0 or 1, and its restrictions to both nonempty regions have that same value, so it cannot restrict to 0 on U and 1 on V. ∎

Local truth, local certification and certificate gluing are distinct. The countermodel is the standard failure of gluing for a constant presheaf on a disconnected space.

## 27. The exact gluing condition

For a cover 𝒰 = {U_i}, the matching-family set is

M(𝒰, P) = {(p_i) : p_i|_{U_i ∩ U_j} = p_j|_{U_i ∩ U_j} for all i, j},

with the canonical restriction map r : P(A) → M(𝒰, P).

**Theorem 27.1 (certificate descent criterion).** For the specified cover: (i) every compatible family has a global certificate if and only if r is surjective; (ii) every compatible family has at most one global certificate if and only if r is injective; (iii) every compatible family has exactly one global certificate if and only if r is bijective.

*Proof.* Each assertion is the definition of surjectivity, injectivity or bijectivity applied to r. ∎

**Corollary 27.2.** A certificate presheaf is a sheaf exactly when the restriction map is bijective for every open set and every open cover of that set.

This is the ordinary sheaf condition read as a certificate-gluing responsibility. It identifies the missing bridge: local compatibility alone does not supply surjectivity.

## 28. A global obstruction: local square roots

Let A = S¹ = {z ∈ ℂ : |z| = 1} and q : S¹ → S¹, q(w) = w². Over every proper open arc U ⊆ S¹ a continuous local square root s_U : U → S¹ with s_U(z)² = z exists.

**Proposition 28.1 (global obstruction).** There is no continuous s : S¹ → S¹ with s(z)² = z for every z ∈ S¹.

*Proof.* Such an s would satisfy q ∘ s = id_{S¹}, so q_* ∘ s_* = id on π₁(S¹) ≅ ℤ. But q_* is multiplication by 2, so n = s_*(1) would satisfy 2n = 1, which has no integer solution. ∎

Cohomological rendering. Choose a cover by arcs with connected nonempty pairwise overlaps and no triple intersections, and a continuous square root s_i on each arc. On overlaps s_i = ε_ij s_j with ε_ij ∈ {+1, −1}. The transition signs form a Čech 1-cocycle with coefficients in ℤ/2ℤ, and its class is nonzero: [ε] ≠ 0 in Ȟ¹(S¹; ℤ/2ℤ) ≅ ℤ/2ℤ. Changing the local square roots changes the cocycle by a coboundary, not its class, so the obstruction is independent of the local choices.

The local square roots are not a compatible family; their transition mismatches define the obstruction to making them compatible. The sheaf of local sections itself satisfies gluing. It has no global section. Local existence everywhere ≠ compatible local sections ≠ global existence.

## 29. Obstruction to global certificate existence

**Theorem 29.1 (cohomological gluing obstruction).** Suppose a certificate construction is locally modelled by sections of a torsor under a sheaf of abelian groups G, and that local sections on an open cover determine a class ω ∈ Ȟ¹(A, G). If ω ≠ 0, no global certificate section exists. Conversely, under the stated torsor and descent hypotheses, ω = 0 if and only if a global section exists.

*Proof.* A global section s trivializes the torsor: taking the local sections s|_{U_i} gives the identity transition functions, which represent the zero class. Changing local sections changes the cocycle by a coboundary, so the class computed from any choice of local sections is zero; hence ω ≠ 0 precludes a global section. Conversely, if ω = 0, the transition cocycle is a coboundary; adjusting the local sections by the corresponding local group elements makes them agree on overlaps, and the sheaf gluing property produces a global section. ∎

Status. Standard torsor-descent mathematics. Its role here is a proposed rendering of certificate-gluing failure. It does not establish that FREMDRIFT certificates carry a torsor structure; that remains a research obligation (III.D).

## 30. The bridge to the Negative Simplex

The obstruction concerns global certificate existence, which is a different proposition from candidate exclusion. A further bridge is required. Let P be an exclusion problem and T(P) an associated certificate or solution torsor, and assume a certified theorem establishes

C(P) ∩ A(P) ≠ ∅ ⇒ T(P) admits a global section.

Let ω(P) ∈ Ȟ¹(A, G) be the obstruction class of T(P).

**Proposition 30.1 (obstruction-induced exclusion).** Under the stated bridge, ω(P) ≠ 0 ⇒ C(P) ∩ A(P) = ∅.

*Proof.* If C(P) ∩ A(P) ≠ ∅, the bridge gives a global section of T(P), and Theorem 29.1 gives ω(P) = 0. ∎

Proposition 30.1 is Proposition 9.4 with the obstruction value 𝒪(P) = ω(P). It is conditional: its content depends on constructing a nontrivial torsor T(P) and proving the bridge independently of the desired exclusion verdict. An arbitrary torsor with nonzero obstruction does not certify exclusion; the obstruction must be necessary for the existence of an admissible candidate. This is research obligation 9.C, owned by Laboratory 1.

## 31. Generativity assessment

Compatible local certificates need not glue: proved. Exact existence and uniqueness criterion for gluing: proved. Nonzero cohomological obstruction to a global torsor section: proved (standard). Conditional conversion of a torsor obstruction into exclusion: proved. A FREMDRIFT certificate system with the required torsor structure: not constructed. A new exclusion generated by such a system: open.

G1 is achieved relative to established sheaf theory, descent and cohomology. G2 is not established relative to the existing laboratory results. G3 requires a certified bridge transporting a nontrivial obstruction into a new problem family. G4 requires an exclusion or obstruction not already available from the source formulation. No G2 to G4 achievement is claimed.

## 32. Research obligations

III.A (certificate presheaf). Construct a concrete presheaf of FREMDRIFT certificates whose elements retain the exact certified proposition, applicable region and scope, assumptions, complete necessary dependencies, checker evidence, and validation and adjudication states. Prove that restriction preserves these data and satisfies the presheaf identities.

III.B (compatibility). Define compatibility of local certificates without identifying agreement of conclusions with agreement of evidence. Determine when different proofs of the same exclusion are compatible. Preserve independent certificates when another certificate fails. Assumption compatibility is the case of Countermodel D: conditional certificates compose only under jointly consistent assumptions (Laboratory 7, Proposition 5.15 (iii); Laboratory 0, Proposition 5.5).

III.C (descent). Determine whether the certificate presheaf satisfies the sheaf condition. If not, identify whether the failure concerns existence of a global certificate, its uniqueness, assumption compatibility, dependency coherence, scope preservation or adjudication status.

III.D (obstruction construction). Construct a nontrivial obstruction class measuring failure of global certificate existence. Do not assume that every gluing failure is cohomological. Establish the required algebraic or torsor structure before invoking cohomology.

III.E (exclusion bridge). Prove independently that existence of an admissible candidate implies vanishing of the proposed obstruction. Only then may nonvanishing certify exclusion.

## 33. Governing distinctions of Investigation III

L9.III.1 Local truth is not local evidence.

L9.III.2 Local evidence is not global evidence.

L9.III.3 Compatibility is not automatic gluing.

L9.III.4 A presheaf is not automatically a sheaf.

L9.III.5 Failure of global evidence is not automatically failure of an admissible candidate.

L9.III.6 A nonzero obstruction is meaningful only relative to a proved necessity bridge.

L9.III.7 An obstruction to gluing is not automatically an obstruction to existence.

L9.III.8 Independent certificates survive unrelated dependency failures.

L9.III.9 A standard mathematical rendering does not acquire source authority by being general.

L9.III.10 A construction becomes generative only when it returns mathematically new consequences beyond its existing source-level responsibilities.

Summary of the investigation. Local existence does not guarantee global existence. Local evidence does not guarantee global certification. Compatibility requires structure. Obstruction requires a certified bridge. A nonzero global obstruction can exclude what no individual local test excludes, but only when the obstruction's necessity has been proved.

## 34. Investigation III continued: the first complete obstruction certificate

Double coverings · Čech cohomology · exact obstruction · certified exclusion · local existence without global existence.

## 35. The first constructed exclusion bridge

Governing question. Can a nonzero global obstruction certify the exclusion of an admissible candidate even when the corresponding local existence conditions hold everywhere?

Sections 28 to 30 give the general structure and leave the construction of a concrete exclusion bridge as research obligation III.E. This section constructs one, using the double covering q : S¹ → S¹, q(w) = w², whose local sections exist on proper open arcs and whose global section does not. The aim is to state this failure as a Negative Simplex exclusion, with the necessary-condition bridge established independently of the desired conclusion.

## 36. The exclusion problem

*Definition 36.1 (candidate and admissible domains).* Let X = C(S¹, S¹), the continuous maps from S¹ to S¹, let the candidate class be C = X, and let the admissible domain be

A = {s ∈ X : q ∘ s = id_{S¹}},

the continuous global sections of q. The exclusion problem is P_q = (X, A, C), and the verdict sought is C ∩ A = ∅, which, since C = X, is A = ∅. No exclusion is assumed in the definition; the existence of admissible candidates is the question to be decided.

## 37. The cohomological necessity bridge

The double covering q is a principal ℤ/2ℤ-bundle over S¹. Let ω(q) ∈ Ȟ¹(S¹; ℤ/2ℤ) be its Čech obstruction class, obtained from the transition functions of local sections.

*Definition 37.1 (obstruction assignment).* 𝒪(P_q) = ω(q). This is an invariant of the covering, defined without reference to whether A is empty.

**Proposition 37.2 (necessity bridge).** If an admissible candidate exists, then 𝒪(P_q) = 0; that is, C ∩ A ≠ ∅ ⇒ ω(q) = 0.

*Proof.* Let s ∈ C ∩ A. Then q ∘ s = id_{S¹}, so s is a global section of q. Restricted to an open cover {U_i}, the local sections s_i = s|_{U_i} agree on every overlap, so their transition functions are the identity of ℤ/2ℤ and define the zero cocycle. Changing local trivializations changes the cocycle only by a coboundary, so ω(q) = 0. ∎

The bridge is proved without first establishing A = ∅.

## 38. Nonvanishing and certified exclusion

**Proposition 38.1 (nonzero obstruction).** For q(w) = w², ω(q) ≠ 0 in Ȟ¹(S¹; ℤ/2ℤ) ≅ ℤ/2ℤ.

*Proof.* If ω(q) = 0, the torsor-descent theorem (§29) gives a global section s of the principal ℤ/2ℤ-bundle, so q ∘ s = id_{S¹} and q_* ∘ s_* = id on π₁(S¹) ≅ ℤ. Since q_* is multiplication by 2, this requires 2 s_*(1) = 1, impossible in ℤ. ∎

This proof routes nonvanishing through the nonexistence of a global section (Proposition 28.1). Used alone, it would make the obstruction path depend on the very fact the obstruction is meant to certify (Countermodel E). Proposition 38.3 supplies nonvanishing by a direct Čech computation that does not use the fundamental group.

**Proposition 38.3 (direct Čech nonvanishing).** Fix δ with 0 < δ < π/6 and cover S¹ by the three connected arcs

U₁ = {e^{iθ} : −π/3 − δ < θ < π/3 + δ}, U₂ = {e^{iθ} : π/3 − δ < θ < π + δ}, U₃ = {e^{iθ} : π − δ < θ < 5π/3 + δ}.

Each pairwise intersection is a nonempty connected arc and U₁ ∩ U₂ ∩ U₃ = ∅. On U_k let s_k(e^{iθ}) = e^{iθ/2}, with θ taken in the interval that defines U_k; s_k is continuous and s_k(z)² = z. The transition signs, defined by s_i = ε_ij s_j on U_i ∩ U_j, are ε₁₂ = ε₂₃ = +1 and ε₃₁ = −1. Hence: (i) the cocycle (ε_ij) is not a coboundary on this cover; (ii) q has no global section.

*Proof.* On U₁ ∩ U₂ (θ near π/3) and on U₂ ∩ U₃ (θ near π) the two arcs use the same θ, so the roots agree and ε₁₂ = ε₂₃ = +1. On U₃ ∩ U₁ a point has angle θ near 5π/3 in U₃ and θ − 2π near −π/3 in U₁, so s₁ = e^{i(θ − 2π)/2} = −e^{iθ/2} = −s₃, and ε₃₁ = −1. (i) A coboundary has the form ε_ij = δ_i δ_j with δ_i ∈ {±1}, and then ε₁₂ ε₂₃ ε₃₁ = δ₁²δ₂²δ₃² = +1; here the product is −1. (ii) Let s be a global section. On each U_k the function s / s_k is continuous and squares to z / z = 1, so it takes values in {±1}; since U_k is connected it is a constant δ_k. Then on U_i ∩ U_j, s_i = (δ_i δ_j) s_j, so ε_ij = δ_i δ_j and the cocycle is a coboundary, contradicting (i). ∎

Part (ii) works entirely on the fixed cover, so it needs neither refinement nor the comparison Ȟ¹(𝒰; ℤ/2ℤ) → Ȟ¹(S¹; ℤ/2ℤ); since the arcs and their intersections are contractible, that comparison is an isomorphism (Leray) and (i) also gives ω(q) ≠ 0.

**Theorem 38.2 (certified exclusion).** For P_q as in §36, C ∩ A = ∅.

*Proof.* Proposition 37.2 gives C ∩ A ≠ ∅ ⇒ ω(q) = 0, and Proposition 38.3 gives ω(q) ≠ 0 (and, directly, that no section exists). By contraposition, C ∩ A = ∅. ∎

This is Proposition 9.4 with an explicit nonzero obstruction and an independently proved necessary-condition bridge.

## 39. Exactness, locality and generativity

**Theorem 39.1 (exact section criterion).** Let B be a paracompact Hausdorff space, p : E → B a principal ℤ/2ℤ-bundle, and ω(p) ∈ Ȟ¹(B; ℤ/2ℤ) its classifying class. The following are equivalent: (i) p admits a continuous global section; (ii) p is trivial as a principal ℤ/2ℤ-bundle; (iii) ω(p) = 0.

*Proof.* (i) ⇒ (ii). For a global section s, Φ : B × ℤ/2ℤ → E, Φ(b, g) = s(b) · g, is an equivariant bundle isomorphism by the principal-bundle axioms. (ii) ⇒ (iii). A trivial principal bundle has identity transition functions, so its class is zero. (iii) ⇒ (i). If ω(p) = 0, the transition cocycle is a coboundary; adjusting the local trivializations by the corresponding local group elements makes the local sections agree on overlaps, and the sheaf gluing property for continuous sections assembles them into a global section. ∎

**Corollary 39.2 (exact exclusion criterion).** Let X_p = C(B, E), A_p = {s ∈ X_p : p ∘ s = id_B} and C_p = X_p. Then C_p ∩ A_p = ∅ ⇔ ω(p) ≠ 0.

*Proof.* C_p ∩ A_p ≠ ∅ exactly when p has a global section, which by Theorem 39.1 holds exactly when ω(p) = 0. Negate both sides. ∎

For this class of problems the obstruction is not only necessary: it is an exact existence criterion.

**Proposition 39.3 (local existence with global exclusion).** For q(w) = w²: (i) every point of S¹ has an open neighbourhood admitting a continuous local section; (ii) every such local restriction has vanishing obstruction class; (iii) the global obstruction class is nonzero; (iv) no global section exists.

*Proof.* (i) q is a covering map, so proper open arcs are evenly covered and admit continuous local sections. (ii) A bundle admitting a section is trivial over its domain, so its class there vanishes. (iii) Proposition 38.3. (iv) Theorem 38.2. ∎

The obstruction is locally invisible in the precise sense that its restrictions to trivializing neighbourhoods vanish, and it is globally nonzero. This does not make all local data indistinguishable: the transition functions on overlaps retain the information that reconstructs the global class, as the computation in Proposition 38.3 shows. Local triviality does not erase global obstruction.

## 39a. Generativity and ownership

Now constructed: an explicit candidate domain; an explicit admissibility condition; an independently defined obstruction invariant; a proved necessity bridge; a proved nonzero obstruction, by a computation independent of the fundamental group; an exclusion verdict; an exact existence criterion for principal ℤ/2ℤ-bundles; local existence with global impossibility.

Research obligation III.E is closed for the exhibited double-covering problem, not universally. Under III.D a concrete cohomological obstruction is exhibited; a general FREMDRIFT certificate presheaf or torsor remains open. III.A to III.C remain open for the framework's own certificate data: the sheaf of local sections used here is a standard rendering, not the certificate system III.A requires.

Generativity. The result supplies an explicit instance of obstruction-induced exclusion. It establishes no historically new theorem and no exclusion method beyond known topology. Relative to the existing laboratories it demonstrates a concrete bridge; no G3 or G4 claim is made. Achieved classification remains G1.

## 39b. Correction and dependency record

Certificate target: C ∩ A = ∅.

Necessary dependencies. D1: q(w) = w² defines a principal ℤ/2ℤ-bundle. D2: its transition data define ω(q). D3: a global section implies ω(q) = 0 (Proposition 37.2). D4: the induced map q_* on π₁(S¹) is multiplication by 2. D5: no integer n satisfies 2n = 1. D6: the torsor classification and descent hypotheses apply. D7: the explicit branches and transition signs of Proposition 38.3, with connectedness of the arcs.

Proof paths. Path A (Proposition 38.1 with Theorem 38.2): D1 to D6; its nonvanishing step uses D4 and D5, so it shares its decisive dependency with Path B. Path B (Proposition 28.1): D4 and D5 directly establish that no global section exists. Path C (Proposition 38.3 (ii)): D7 alone, independent of D4, D5 and D6. Paths B and C are independent in their necessary dependencies; the obstruction-based certificate rests on Path C together with D1 to D3.

Correction rule. If a dependency fails, only verdicts necessarily depending on it lose the authority it supplied. Independent proofs survive. No certificate is protected by its conclusion.

Summary of the addition. Every local region may admit a solution, and the global structure may still exclude one. A nonzero obstruction can certify that exclusion. The necessity bridge must be proved, the invariant must be constructed, and the conclusion must follow without being built into the definition. Local existence is not global existence, and global exclusion need not appear in any individual local test.

## 40. Certificate transformations and the torsor boundary

Correction categories · reversible evidence · groupoids · responsibility-preserving quotients · stack descent · torsorial realizations.

Governing question. Can the actual structure of certified proof transformations support a torsor without erasing assumptions, dependencies, checker evidence or correction responsibility?

Five layers are kept apart: (1) the full category of authorized certificate transformations; (2) its reversible core; (3) reversible transformations preserving responsibility; (4) restricted torsorial realizations; (5) the independently certified bridge from admissible candidates to global realizations. A torsor is not assumed to exist. The task is to establish where torsoriality is possible, where it fails, and which structures preserve the responsibilities a torsor cannot carry: not to impose a group action on proof data, but to determine whether the existing proof responsibility admits a faithful torsorial rendering.

## 41. The certificate object

*Definition 41.1 (certificate record).* Let B be a topological space. For each open U ⊆ B, a certificate record is c = (φ, U, H, D, e, v, j): φ the exact certified proposition, U the applicable region and scope, H the assumption record, D the complete necessary-dependency record, e the checker evidence, v the validation state, j the adjudication state. C(U) is the collection of admitted certificate records over U. Admission requires the relevant checker and proof responsibilities to be satisfied; the record alone does not establish the soundness of its contents.

*Definition 41.2 (certified restriction).* For V ⊆ U, suppose a specified restriction operation ρ^U_V : C(U) → C(V) exists and preserves all fields according to explicit scope and dependency rules, with ρ^U_U = id and ρ^V_W ∘ ρ^U_V = ρ^U_W for W ⊆ V ⊆ U.

**Proposition 41.3 (presheaf condition).** Under Definition 41.2, C : O(B)^op → Set is a presheaf.

*Proof.* The restriction maps satisfy the identity and composition axioms of a contravariant functor. ∎

This is a formal certificate language. It does not establish that every existing FREMDRIFT certificate admits restriction, nor that all fields can be restricted without changing their meaning. A restriction-stable certificate language and its checker remain construction obligations.

## 42. The correction category

*Definition 42.1 (certificate correction category).* For an open region U, Cert(U) has as objects the admitted certificate records over U. A morphism c → c′ is an authorized certificate transformation that preserves the exact proposition and scope and records any permitted changes to assumptions, dependencies, evidence, validation or adjudication. Identity transformations are authorized; composites of authorized transformations are authorized; composition is associative. These conditions make Cert(U) a category.

Correction transformations need not be reversible. Potentially noninvertible operations include replacement of a failed dependency, withdrawal of certification, revision of checker evidence, change of adjudication state, and removal of authority from a dependent verdict. Decertification does not imply refutation, and independent evidence survives unrelated failures (Laboratory 0, Propositions 5.6 to 5.10).

**Proposition 42.2 (noninvertible correction obstruction).** If Cert(U) contains an authorized morphism with no inverse in Cert(U), then Cert(U) is not a groupoid.

*Proof.* Every morphism in a groupoid is invertible. ∎

The full correction category therefore cannot be identified with a torsor action groupoid when it contains noninvertible corrections. This does not prohibit a torsorial substructure.

## 43. The responsibility-preserving core

Every category has a maximal subgroupoid with all its objects and only its invertible morphisms.

*Definition 43.1 (reversible core).* Cert(U)^≃ is the maximal subgroupoid of Cert(U): its objects are the admitted certificates and its arrows the invertible authorized transformations.

*Definition 43.2 (responsibility signature).* R(c) = (φ, U, H, D, v, j): proposition, scope, assumptions, necessary dependencies, validation and adjudication states. Checker evidence e remains part of the full record. For a fixed signature r, Cert_r(U)^≃ is the subgroupoid of certificates with signature r and invertible authorized transformations preserving it.

Full correction category → reversible core → responsibility-preserving reversible core. The arrows denote restriction of structure, not automatically defined functors between independently constructed systems. Only the last layer is a candidate for a torsorial interpretation that preserves fixed proof responsibility.

## 44. The unique-transport criterion

A torsor under a group G is a nonempty set S with a free and transitive G-action. Its action groupoid has the elements of S as objects and, as arrows s → t, the group elements g with g · s = t. Because the action is free and transitive, there is exactly one arrow between any ordered pair of objects.

**Theorem 44.1 (unique-transport criterion).** Let K be a nonempty groupoid. If K is equivalent to the action groupoid of a torsor, then (i) every two objects of K are isomorphic, and (ii) every object of K has only its identity automorphism. Conversely, if (i) and (ii) hold, then K is equivalent to the terminal groupoid, and hence to the action groupoid of a torsor.

*Proof.* In the action groupoid of a torsor there is exactly one arrow between any two objects, so it is connected with trivial automorphism groups; equivalence of groupoids preserves connectedness and automorphism groups up to isomorphism, so (i) and (ii) hold. Conversely, let K be connected with trivial automorphism groups. For objects x and y, connectedness gives an isomorphism f : x → y; if g : x → y is another, then g⁻¹ ∘ f is an automorphism of x, so g⁻¹ ∘ f = id_x and f = g. Thus there is exactly one arrow between every ordered pair of objects, and K is equivalent to the terminal groupoid, which is the action groupoid of a torsor under the trivial group. ∎

The theorem characterizes groupoid equivalence. It does not construct a nontrivial group G or a coherent G-action on certificate objects; a genuine G-torsor requires that additional structure to be defined and proved. The next proposition shows that this is not a gap in the argument but a property of groupoids.

**Proposition 44.2 (the groupoid does not determine the group).** (i) A nonempty groupoid satisfies (i) and (ii) of Theorem 44.1 if and only if it has exactly one arrow between each ordered pair of objects. (ii) The action groupoids of two simply transitive actions on sets of the same cardinality are isomorphic, whatever the groups. In particular ℤ/4ℤ and ℤ/2ℤ × ℤ/2ℤ, each acting on itself by translation, have isomorphic action groupoids, although the groups are not isomorphic.

*Proof.* (i) The forward direction is the argument of Theorem 44.1; conversely, exactly one arrow per ordered pair gives connectedness and trivial automorphism groups. (ii) Each action groupoid has exactly one arrow between each ordered pair of objects, by free transitivity; any bijection of object sets therefore extends uniquely to an isomorphism of groupoids. For the example, both groups have four elements, and ℤ/4ℤ has an element of order 4 while ℤ/2ℤ × ℤ/2ℤ does not. ∎

So torsoriality read off the transformation groupoid alone is contractibility: it is the same condition for every group. The group G of §49 must be supplied as additional data (T3) and cannot be recovered from Cert_r(U)^≃.

## 45. Independent evidence and transitivity

Let certificates c₁ and c₂ establish the same proposition under the same responsibility signature with different checker evidence. Case A (reversible evidence equivalence): an authorized invertible transformation c₁ ↔ c₂ preserving the signature exists, and they lie in one connected component of Cert_r(U)^≃. Case B (independent evidence): both are valid but no such transformation connects them, and they lie in different components.

**Proposition 45.1 (disconnected evidence obstruction).** If Cert_r(U)^≃ contains two nonisomorphic objects, it is not equivalent to the action groupoid of a torsor.

*Proof.* A torsor action groupoid is connected, a groupoid with two nonisomorphic objects is not, and connectedness is preserved by equivalence. ∎

Agreement of conclusions does not imply interchangeability of evidence. Independent proof paths are not identified merely because they establish the same proposition. The obstruction is failure of transitivity.

## 46. Proof automorphisms and freeness

Suppose a certificate c admits a nonidentity invertible transformation α : c → c preserving its complete responsibility signature, so Aut(c) ≠ {id_c}.

**Proposition 46.1 (automorphism obstruction).** If Cert_r(U)^≃ contains an object with a nontrivial automorphism group, it is not equivalent to the action groupoid of a torsor.

*Proof.* The action of a group on a torsor is free, so every stabilizer, and hence every automorphism group of its action groupoid, is trivial; equivalence preserves automorphism groups up to isomorphism. ∎

Disconnected certificate objects give failure of transitivity; nontrivial certificate automorphisms give failure of freeness. These are separate structural failures, and neither is repaired by declaring a group action.

## 47. The responsibility-sensitive quotient

One response to disconnected evidence or nontrivial automorphisms is to quotient the certificate system, but a quotient q : C(U) → Q(U) introduces a new responsibility. It must preserve enough to determine the exact certified proposition, active assumptions, necessary dependencies, valid checker evidence, validation and adjudication states, the consequences of correction, which dependent verdicts lose authority, and which independent proofs survive.

**Proposition 47.1 (quotient information loss).** If certificate records c and c′ have different required correction consequences but q(c) = q(c′), no correction procedure operating solely on Q(U) reproduces both consequences without additional information.

*Proof.* The quotient supplies the same input for c and c′, so any deterministic procedure whose input is only that value returns the same result in both cases, while the required consequences differ. ∎

This is the factorization criterion applied to correction (Laboratory 0, Propositions 5.2 and 5.4; Laboratory 4, Theorem 4.2; Laboratory 7, Theorem 5.7): correction consequences factor through q exactly when they are constant on its fibres. A quotient that identifies correction-distinct certificates is insufficient as a complete correction record; it may serve as a partial invariant if the missing responsibility information is retained elsewhere. Quotienting does not eliminate responsibility. It relocates it.

## 48. The groupoid and stack alternative

Rather than requiring every certificate to form a torsor, consider U ↦ Cert(U)^≃. If restriction functors are defined coherently, this is a presheaf of groupoids or, more generally, a pseudofunctor O(B)^op → Gpd.

*Definition 48.1 (groupoid descent data).* For an open cover U = ⋃_i U_i, descent data consist of local certificate objects c_i ∈ Cert(U_i)^≃, reversible comparison morphisms θ_ij : c_j|_{U_i ∩ U_j} → c_i|_{U_i ∩ U_j}, and the cocycle condition θ_ij ∘ θ_jk = θ_ik on triple overlaps, with all maps restricted to the common overlap.

*Definition 48.2 (effective descent).* Descent is effective when compatible local objects and comparison morphisms arise from a global object, up to the appropriate isomorphism. A stack additionally requires the corresponding descent condition for morphisms.

Research obligation. Construct the restriction pseudofunctor for an actual certificate language; prove or refute effective descent; identify failures caused by incompatible assumptions, missing dependencies, evidence that does not restrict, noninvertible correction histories, adjudication conflicts, failure of global certificate existence, or failure of uniqueness up to isomorphism. A presheaf of groupoids is not automatically a stack; stack descent must be established independently.

## 49. The restricted torsorial layer

A genuine torsor may still exist within the responsibility-preserving structure. Fix a certificate specification K and let T_K(U) be a set of certified local realizations satisfying K over U. Suppose:

T1. Local realizations exist on an open cover.

T2. The realization assignment satisfies the sheaf condition.

T3. A specified sheaf of groups G acts compatibly with restrictions.

T4. On every U with T_K(U) nonempty, the action of G(U) is free and transitive.

T5. Every group action preserves the certified obligations contained in K.

Then T_K is a G-torsor. The torsorial action describes reversible changes of certified realizations; the full correction category remains responsible for noninvertible transformations.

Proposed two-layer architecture: certificate correction category → (reversible restriction) → responsibility-preserving groupoid → (certified realization structure) → restricted torsorial layer. These relations are construction obligations, not automatically existing functors. No torsor is inferred from the presence of a reversible core (Proposition 44.2).

## 50. The independent exclusion bridge

Let P be an exclusion problem with candidate class C(P) and admissible domain A(P). Suppose a certified realization torsor T_P over B has been constructed, and an independently verified map β_P : C(P) ∩ A(P) → T_P(B) exists, defined from an admissible candidate without assuming the desired exclusion verdict. Let ω(P) ∈ H¹(B, G) be the torsor obstruction class in an appropriate cohomology theory.

**Theorem 50.1 (torsorial exclusion).** Under these assumptions, ω(P) ≠ 0 ⇒ C(P) ∩ A(P) = ∅.

*Proof.* If x ∈ C(P) ∩ A(P), then β_P(x) ∈ T_P(B) is a global certified realization; a torsor with a global section is trivial, so ω(P) = 0, contradicting ω(P) ≠ 0. ∎

Theorem 50.1 is Proposition 30.1 with the bridge supplied as a map β_P. The certificate of §§35 to 38 is an instance: T_P is the sheaf of local sections of q, G = ℤ/2ℤ, and β_P is the identity on global sections. That instance lives in a standard rendering, not in the framework's own certificate data.

Bridge responsibility. β_P must be defined from the admissible candidate, preserve the relevant certificate specification, be independently checked, retain necessary dependencies, respect scope and assumptions, and avoid using the desired exclusion as a premise. A torsor unrelated to candidate existence cannot certify exclusion.

## 51. Result ledger

51.1 Noninvertible correction transformations prevent the full correction category from being a groupoid: proved, conditional on their existence.

51.2 Disconnected independent certificates prevent their reversible groupoid from being equivalent to a torsor action groupoid: proved.

51.3 Nontrivial proof automorphisms prevent that equivalence: proved.

51.4 Quotients identifying correction-distinct certificates cannot preserve all correction consequences without additional information: proved.

51.5 A presheaf of certificate groupoids is a candidate for stack descent: formal construction target; stack descent not proved.

51.6 A restricted realization system satisfying T1 to T5 is a torsor: conditional, by definition and standard torsor theory.

51.7 A nonzero torsor obstruction excludes admissible candidates when the independently verified bridge β_P exists: proved under stated assumptions.

51.8 The groupoid of certificate transformations determines torsoriality only up to contractibility and never determines the group: proved (Proposition 44.2).

51.9 A torsor derived from the full FREMDRIFT certificate and correction system: not established.

51.10 A new exclusion bridge generated from that full system: not established.

## 52. Remaining construction obligations

These refine §32 and §39a.

III.A. Construct an actual restriction-stable certificate language with a sound checker and complete responsibility records.

III.B. Construct reversible comparison morphisms without identifying independent evidence merely because its conclusions agree.

III.C. Prove or refute stack descent for the resulting certificate groupoids. Descent extension: use a presheaf or indexed category of certificates in which rendering, correction and restriction are compatible, and establish effective descent separately; rendering commuting with correction and correction commuting with restriction do not imply that compatible local data admit a global realization (Laboratory 10, §§55 to 57).

III.D. Identify a naturally occurring group action on a restricted certificate realization system, with the group given as data (Proposition 44.2); prove freeness, transitivity, locality and preservation of proof responsibility. If these fail, retain the groupoid or stack structure instead.

III.E. Construct an independently certified map from admissible candidates to global certified realizations, and prove that a nonzero obstruction excludes admissible candidates. Do not manufacture the obstruction from the desired verdict. Closed for the double covering (§§35 to 39); open for the framework's own certificate data.

## 53. Generativity assessment

The investigation identifies two structural obstructions to a naive torsor interpretation, failure of transitivity through disconnected independent evidence and failure of freeness through nontrivial proof automorphisms, and the information-loss condition for responsibility-sensitive quotients. These follow from standard category theory. They establish no historically new theorem and do not show that the full certificate system admits a torsorial structure. G1 achieved; G2, G3 and G4 not established.

The positive construction target is now constrained: a torsor is admissible only where reversible certificate transformations are demonstrably free and transitive, under a group supplied as data, and preserve the necessary proof responsibility. Otherwise the richer groupoid structure remains intact.

Summary of the investigation. A proof is not interchangeable with every other proof of the same conclusion. Correction is not necessarily reversible. Reversibility does not imply torsoriality. A quotient must not erase correction responsibility. A groupoid may preserve what a torsor cannot. A global obstruction excludes only when the necessity bridge is independently proved. Construct the structure, prove the bridge, preserve independent evidence.

## 55. Correction-sensitive descent: the structural shift

Dependency contexts · independent evidence · local restriction · correction commutation · global certification · structural obstruction. Research direction.

The question is no longer only whether certificates can form a torsor, but whether evidence can be transformed, localized and recombined without losing the authority of its necessary dependencies. The full certificate system may contain noninvertible corrections, independent proof paths, disconnected reversible components, nontrivial proof automorphisms, dependency-sensitive adjudication, and local certificates that do not glue globally. These are structural features a faithful certificate system may need to preserve, not defects to remove by definition. A torsor requires a free and transitive action, and certificate responsibility satisfies neither automatically. Faithful descent is therefore the governing target, and torsoriality a possible special case. The richer structure is preserved unless a reduction is independently justified.

## 56. Dependency-indexed certificates

Let B be a space of local scopes and D a dependency context, holding the assumptions and evidence dependencies under which a certificate is admitted. C(U, D) is the collection of certificates valid over U under D. There are two directions. Spatial restriction: for V ⊆ U, ρ^U_V : C(U, D) → C(V, D), where the certificate language supports restriction to V. Dependency correction: for an authorized context change κ : D → D′, a correction may transform, retain, suspend or invalidate certificates. In general correction is not a total map C(U, D) → C(U, D′), because some certificates lose authority. A faithful model uses partial transformations, explicit status objects, or another structure that represents invalidated certificates, and does not silently discard failed certificates while claiming to preserve correction history.

## 57. The commutation question

For c over U under D, V ⊆ U and an authorized correction κ : D → D′, there are two paths: correct then restrict, ρ^U_V(κ_U(c)); and restrict then correct, κ_V(ρ^U_V(c)). The comparison is ρ^U_V ∘ κ_U ?= κ_V ∘ ρ^U_V, possibly up to natural isomorphism when transformations are categorical. Neither equality nor isomorphism is assumed.

Research question III.F. Under which exact conditions does correction commute with spatial restriction? When does commutation fail? Can failure be detected by a computable invariant?

## 58. Correction and global descent

Let U = ⋃_i U_i be an open cover, and let local certificates c_i ∈ C(U_i, D) satisfy the required compatibility and glue to c ∈ C(U, D). Apply κ : D → D′. Global-first: glue, then correct the global certificate. Local-first: correct each local certificate, test compatibility again, and attempt to glue. The question is whether Correct(Glue({c_i})) ≅ Glue({Correct(c_i)}). The expression is meaningful only where the operations exist; an undefined, suspended or invalid side keeps that status, and a failure of existence is not a failure of equality.

## 59. The potential obstruction

The strongest candidate phenomenon: every local certificate survives correction and remains individually valid, yet no globally admissible certificate exists. This would separate local certificate survival from global certificate recoverability, with an obstruction arising from the dependency and correction structure itself rather than imported from a covering space. Local validity alone is insufficient; compatibility on overlaps must also be tested. Three outcomes are distinguished.

Outcome A (local invalidation): at least one corrected local certificate loses authority. This is not a locally invisible obstruction.

Outcome B (compatibility failure): every local certificate remains valid, but the corrected certificates disagree on overlaps. The failure is visible in the overlap data.

Outcome C (descent failure): every local certificate remains valid and the compatibility conditions hold, yet the compatible local data admit no global certified realization. This is the strongest target and needs a certificate system in which descent can genuinely fail. If the certificate structure is already a sheaf or a stack with effective descent, Outcome C is excluded for valid descent data; a counterexample must identify which descent axiom fails, not contradict one already imposed.

## 60. The minimal construction

Construct the smallest explicit model containing: two overlapping regions U₁ and U₂; at least two independent proof paths for a specified proposition; explicit assumption and dependency records; a checker with defined admission conditions; a dependency d whose authority can be withdrawn; a correction κ invalidating d; independently defined restriction maps; independently defined compatibility conditions; a global certificate or global-realization rule; and a complete ledger of surviving and invalidated evidence after correction. Calculate both Correct → Restrict → Glue and Restrict → Correct → Glue, and establish whether the results agree, differ or fail to exist. No obstruction may be defined solely by naming the observed failure; the invariant must be constructed from independently specified certificate data. §66 carries out this construction.

## 61. Two theorem targets

Target I (correction–descent commutation). Find sufficient conditions under which Correct(Glue({c_i})) ≅ Glue({Correct(c_i)}). Candidate hypotheses: restriction-stable dependency records; correction compatible with restriction; preservation of overlap comparisons; effective descent before and after correction; coherent treatment of invalidated evidence; preservation of independent proof paths. Their sufficiency is not established in general.

Target II (correction–descent obstruction). Construct a certificate system for which local and global correction fail to commute; identify the minimal failed hypothesis; and determine whether the failure admits an invariant that is independently computable, stable under appropriate equivalences, distinguishes genuine global failure from local invalidation, preserves dependency responsibility, and connects to exclusion through a separately proved necessity bridge.

## 62. The independent exclusion bridge

Let P be an exclusion problem with candidate class C(P) and admissible domain A(P), and suppose the certificate construction yields a global obstruction Ω(P). The research obligation remains C(P) ∩ A(P) ≠ ∅ ⇒ Ω(P) = 0, established from the actual candidate and certificate definitions, not because Ω was defined as an indicator of nonexistence. Only then may one conclude Ω(P) ≠ 0 ⇒ C(P) ∩ A(P) = ∅. The exclusion verdict is downstream of the certificate construction; the construction is not justified by the desired verdict.

## 63. Relation to the torsor problem

The correction-sensitive certificate system is the primary object. Its reversible transformations may form a groupoid; a restricted component may admit a free and transitive group action and form a torsor, and then its obstruction theory becomes available. If no torsor arises, the failure is retained, and a groupoid, stack, indexed category or other descent structure may be the faithful rendering. The construction does not force the result into a preferred category. Torsoriality is proved, not prescribed (Proposition 44.2).

## 64. Generativity and status of the direction

Established: the structural limits on naive torsor models (§§42 to 47). Not yet established in general: a complete dependency-indexed certificate system; a correction–restriction commutation theorem beyond the minimal model of §66; a correction–descent counterexample of Outcome C for the framework's full certificate records (§82 gives one for proposition-level admission); a computable obstruction generated by certificate dependencies themselves; an independently proved exclusion bridge from that obstruction; a new mathematical discovery. G1 retained; G2, G3 and G4 open. No promotion follows from the formulation of a research target.

## 65. Next mathematical test

Construct the minimal dependency-indexed model with two overlapping regions, two independent proof paths, one invalidated dependency, and explicit checker, correction, overlap-compatibility and global-certification rules. Calculate both orders of operation and determine whether correction commutes with descent. If it does, prove sufficient conditions; if not, isolate the minimal obstruction; then test whether that obstruction supports an independently certified exclusion bridge. The result may be positive or negative; neither outcome is privileged.

Summary of the direction. Local validity is not global recoverability. Independent evidence must survive unrelated correction. Correction is not automatically reversible. Restriction and correction need not commute. Compatibility must be tested, descent proved, the obstruction must arise from the structure, and the exclusion bridge must be independent. Do not force a torsor. Do not protect a conclusion.

## 66. The minimal model computed

*Definition 66.1 (minimal model 𝓜).* Let U₁ and U₂ be open with W = U₁ ∩ U₂ ≠ ∅, neither contained in the other, and U = U₁ ∪ U₂; the regions are ∅, W, U₁, U₂, U. A proposition φ (exclusion on each region) has two independent proof routes: π₁, with domain U₁ and dependency record {d₁}, and π₂, with domain U₂ and dependency record {d₂}. The checker admits a route on any open V inside its domain. The correction κ withdraws d₁. Three record conventions are compared.

Convention E (single-route records, compatibility by record equality). A certificate over V is a pair (V, π) with V ⊆ dom(π); restriction is (V, π) ↦ (V′, π); local certificates are compatible when their restrictions to the overlap are equal records.

Convention S (carried status). As in Convention N below, but correction assigns a status to the whole certificate, and restriction carries that status unchanged: ρ(S, s) = (ρS, s).

Convention N (route-set records). A certificate over V is a set S of pairs (V_k, π) with V_k open, V_k ⊆ dom(π) and ⋃ V_k = V. Restriction is ρ^U_V(S) = {(V_k ∩ V, π) : V_k ∩ V ≠ ∅}. Gluing of certificates S_i over a cover is the union ⋃ S_i. Correction removes the pairs whose route depends on the withdrawn dependency: κ(S) = {(V_k, π) ∈ S : d₁ ∉ D(π)}, and κ(S) is valid on V exactly when its regions still cover V. Removed pairs stay in the ledger with status invalidated; nothing is discarded.

**Proposition 66.2 (Convention E: compatibility fails before correction).** Under Convention E, c₁ = (U₁, π₁) and c₂ = (U₂, π₂) are not compatible, so no global certificate exists even before correction: Outcome B.

*Proof.* Their restrictions to W are (W, π₁) and (W, π₂), different records. ∎

This is Proposition 45.1 in the gluing setting: requiring equal evidence on overlaps identifies compatibility with agreement of evidence, and independent proofs never glue (III.B).

**Proposition 66.3 (Convention S: correction and restriction do not commute).** Let S = {(U₁, π₁), (U₂, π₂)} over U. Correct-then-restrict to U₂ gives a certificate carrying status invalid, because κ(S) does not cover U. Restrict-then-correct gives {(U₂, π₂)}, which covers U₂ and is valid. So ρ ∘ κ ≠ κ ∘ ρ, and the carried status invalidates on U₂ evidence that does not depend on d₁.

*Proof.* κ(S) = {(U₂, π₂)}, whose region U₂ ≠ U, so the global status is invalid and is carried to U₂. On the other path, ρ^U_{U₂}(S) = {(U₁ ∩ U₂, π₁), (U₂, π₂)}; correction removes the first pair, and the second covers U₂. ∎

The defect is computable from the records: for a certificate S over U, a region V and a withdrawn dependency d, the paths disagree exactly when κ(ρ^U_V S) covers V and κ(S) does not cover U. Global-first correction with carried status over-invalidates there.

**Proposition 66.4 (Convention N: commutation and survival).** Under Convention N, for every certificate S, every region V and the withdrawal κ: (i) ρ^U_V(κ(S)) = κ(ρ^U_V(S)) as sets, so correction commutes with restriction exactly; (ii) κ(⋃ S_i) = ⋃ κ(S_i), so Correct(Glue({S_i})) = Glue({Correct(S_i)}) exactly; (iii) validity is local: κ(S) is valid on V if and only if it is valid on every member of some open cover of V; (iv) independent evidence survives: after withdrawal of d₁ the certified regions are U₂ and W, and U₁ and U are not certified.

*Proof.* (i) Both sides are {(V_k ∩ V, π) : (V_k, π) ∈ S, V_k ∩ V ≠ ∅, d₁ ∉ D(π)}, since the filter on routes and the intersection with V act on different coordinates. (ii) The filter on routes distributes over union. (iii) A family of open sets covers V exactly when, for each member of a cover of V, its traces cover that member. (iv) For S = {(U₁, π₁), (U₂, π₂)}, κ(S) = {(U₂, π₂)}: it covers U₂ and its trace covers W, while U₁ ∖ U₂ and hence U are not covered. ∎

Reading the result. In 𝓜, correction commutes with both restriction and gluing exactly when the record is a set of routes and validity is recomputed from the surviving evidence on each region (Convention N). Carrying a status computed on a larger region (Convention S) breaks commutation, and requiring equal evidence on overlaps (Convention E) breaks gluing before any correction. Convention N is the justification network of Laboratory 7, Definition 7.5, with routes as alternative justifications: correction is the preservation and invalidation of Laboratory 7, Proposition 7.6, and survival of independent evidence is Laboratory 0, Propositions 5.5 to 5.10.

**Proposition 66.5 (no Outcome C in 𝓜).** Under Convention N, if every corrected local certificate κ(S_i) is valid on U_i, then κ(⋃ S_i) is valid on U. Hence after correction 𝓜 exhibits Outcome A (U₁ loses authority) and never Outcome C.

*Proof.* Each κ(S_i) covers U_i, so ⋃ κ(S_i) covers ⋃ U_i = U, and by Proposition 66.4 (ii) this is κ(⋃ S_i). ∎

Status. Propositions 66.2 to 66.5 are elementary and hold in the declared model. They answer III.F for 𝓜 (commutation holds exactly under Convention N; the defect under Convention S is computable from the records) and realize Target I in 𝓜. They do not produce Outcome C: in a route-set system with union gluing, validity is a covering condition, which is local, so local survival always assembles. Outcome C requires a global-certification rule that is not a covering condition, such as a constraint that relates the routes chosen on different regions; constructing one from independently specified certificate data, without importing it, is the open part of Target II. Section 82 gives one at proposition level: single-route admission.

## 67. Investigation III continued: internal global-certification obstructions

Sections 68 to 81 construct internal global-certification obstructions; §82 completes the literal Outcome C.

## 68. The first internal global-certification obstruction: governing construction

Dependency-indexed certificates · local witnesses · overlap transitions · global coherence · correction · certified exclusion.

Section 66 shows that route-set certificates with union gluing and locally recomputed validity cannot exhibit Outcome C: if every corrected local certificate remains valid, their union remains valid. A global obstruction therefore needs structure not reducible to local route coverage, and this construction introduces one directly into the certificate dependency data. The requirement: local certificates exist, remain valid, and their responsibility records agree on overlaps, yet no globally coherent certificate realization exists. The obstruction is computed from independently defined transition requirements, not defined as an indicator of the desired failure. No torsor is assumed.

## 69. The dependency-gluing model

*Definition 69.1 (certificate regions).* Let B be a topological space with an open cover 𝒰 = {U_i}. For the minimal finite model take three regions U₁, U₂, U₃ with U₁ ∩ U₂, U₂ ∩ U₃ and U₃ ∩ U₁ nonempty and connected, and U₁ ∩ U₂ ∩ U₃ = ∅. The nerve is a triangle without a filled 2-simplex. This combinatorial structure is part of the certificate scope data; no geometric covering map is introduced.

*Definition 69.2 (local certificate states).* Each region U_i carries a certified local witness s_i ∈ {0, 1}. The values are two admissible local representations of the same certified proposition: not truth values, not competing conclusions, but alternative local certificate realizations. Each local witness has an exact proposition φ_i, a scope U_i, a dependency record D_i, checker evidence e_i and a valid adjudication state. The checker verifies local admissibility of both representations, and the distinction between them is retained.

*Definition 69.3 (overlap dependency records).* For each overlap U_i ∩ U_j a certified transition requirement t_ij ∈ ℤ/2ℤ is specified, with t_ji = t_ij, and the transition rule is s_j = s_i + t_ij (mod 2). Each transition is an independently recorded dependency relation between local certificate representations, not defined from the existence or nonexistence of a global certificate.

*Definition 69.4 (global certification).* A global certificate realization is (s₁, s₂, s₃) ∈ (ℤ/2ℤ)³ satisfying s₂ = s₁ + t₁₂, s₃ = s₂ + t₂₃ and s₁ = s₃ + t₃₁. Its existence is the global-certification question. The local checker and the overlap checker are independently specified, and global validity is not defined by a prior exclusion verdict.

## 70. The internal obstruction

*Definition 70.1 (cycle obstruction).* Ω = t₁₂ + t₂₃ + t₃₁ (mod 2). It is computed entirely from the recorded overlap requirements, without searching for a global certificate or knowing whether one exists.

**Proposition 70.2 (gauge invariance).** Relabelling local representations by s_i ↦ s_i + a_i, a_i ∈ ℤ/2ℤ, transforms the overlap records by t_ij ↦ t_ij + a_i + a_j and leaves Ω unchanged.

*Proof.* Ω′ = (t₁₂ + a₁ + a₂) + (t₂₃ + a₂ + a₃) + (t₃₁ + a₃ + a₁); each a_i occurs twice, and twice any element of ℤ/2ℤ is zero. ∎

## 71. Exact global-certification theorem

**Theorem 71.1 (global realization criterion).** The system of §69 admits a global certificate realization if and only if Ω = 0.

*Proof.* Necessity: substituting the three equations gives s₁ = s₁ + t₁₂ + t₂₃ + t₃₁, so Ω = 0. Sufficiency: if Ω = 0, put s₁ = 0, s₂ = t₁₂, s₃ = t₁₂ + t₂₃; the first two equations hold by construction, and s₃ + t₃₁ = Ω = 0 = s₁. ∎

**Corollary 71.2 (certified global failure).** If Ω = 1, no global certificate realization exists. ∎

## 72. The minimal locally satisfiable, globally inconsistent model

**Countermodel 72.1.** Take t₁₂ = 0, t₂₃ = 0, t₃₁ = 1, so Ω = 1. Every region admits both local witness states, and every overlap relation is individually satisfiable: on U₁ ∩ U₂ by s₁ = s₂ = 0, on U₂ ∩ U₃ by s₂ = s₃ = 0, on U₃ ∩ U₁ by s₃ = 0, s₁ = 1. No assignment satisfies all three simultaneously.

*Proof.* The first two equations give s₁ = s₂ = s₃, and the third requires s₁ = s₃ + 1. Equivalently Ω = 1 and Theorem 71.1 applies. ∎

The individually satisfiable overlap tests do not form one compatible family of fixed local witnesses: no simultaneous choice satisfies all three requirements. In the outcome typing of §59, every choice of local witnesses fails at least one overlap check, so Ω = 1 is exactly the statement that Outcome B is unavoidable for this system; it is a failure of global realization from locally satisfiable constraints, not a counterexample to effective descent for an already compatible family, and it leaves the sheaf and stack conditions of §27 and §48 intact. Literal Outcome C is treated in §82.

## 73. Correction-sensitive transitions

Let D = {d₁₂, d₂₃, d₃₁} be three independent overlap dependencies, d_ij carrying t_ij. A correction may withdraw a dependency. Withdrawal does not certify the opposite transition value; it removes the authority of that relation.

*Definition 73.1 (active dependency graph).* Γ_D has vertices {1, 2, 3} and an edge ij exactly when d_ij remains active. The active system requires the transition equation only on active edges.

*Definition 73.2 (corrected obstruction).* For a cycle γ in Γ_D, Ω_γ = Σ_{e∈γ} t_e (mod 2). The corrected obstruction record is the collection of parities of active cycles; it is not a single scalar when the graph has several independent cycles. For the triangle it is Ω when all three edges are active, and empty when one edge is withdrawn.

**Proposition 73.3 (withdrawal and recovery).** In Countermodel 72.1, withdrawing any one of the three overlap dependencies permits a global realization of the remaining active equations.

*Proof.* The active graph becomes a path on three vertices. Choose a state at one endpoint and propagate it along the two active edges by their transition requirements; with no cycle, no consistency condition arises, and all remaining equations hold. ∎

Withdrawal does not refute the original calculation; it changes the active dependency context. The original verdict remains valid under the three-edge context, and under the corrected context a realization becomes possible. Correction changes the authorized problem, not the truth of the old conditional theorem (Proposition 6.14 of Laboratory 7: verdicts are per claim and per version).

## 74. General graph theorem

*Definition 74.1 (graph certificate system).* Let Γ = (V, E) be a finite undirected graph and G an abelian group. Assign t_uv ∈ G to each oriented edge, with t_vu = −t_uv. A global certificate realization is s : V → G with s(v) − s(u) = t_uv for every oriented edge u → v. For a directed traversal of a cycle γ, Ω_γ = Σ_{e∈γ} t_e, with signs given by the traversal.

**Theorem 74.2 (cycle-obstruction criterion).** A global realization exists if and only if Ω_γ = 0 for every cycle γ in Γ.

*Proof.* Necessity: for a cycle v₀ → v₁ → … → v_n = v₀, Σ t_{v_i v_{i+1}} = Σ (s(v_{i+1}) − s(v_i)), which telescopes to zero. Sufficiency: choose a spanning forest, a root in each component with an arbitrary state, and propagate along the unique tree paths, which satisfies every tree edge. An edge outside the forest closes a cycle with tree edges, and the vanishing of that cycle sum shows the propagated states satisfy its equation. ∎

**Corollary 74.3 (forest recovery).** Every graph certificate system whose active dependency graph is a forest admits a global realization. ∎

**Corollary 74.4 (computable obstruction).** For a finite graph, global realizability is decided by choosing a spanning forest, propagating states along tree edges, testing the remaining edges, and recording the nonzero cycle discrepancies, without exhaustive search over assignments. This is standard graph cohomology; no historical novelty is claimed. ∎

## 75. The cohomological form

Let C⁰(Γ; G) = G^V and C¹(Γ; G) = G^E for a fixed orientation, and δ : C⁰ → C¹, (δs)(u → v) = s(v) − s(u). The transition record is a 1-cochain t, and global certification requires δs = t. Since Γ is one-dimensional, every 1-cochain is a cocycle, and the obstruction class is [t] ∈ H¹(Γ; G) = C¹(Γ; G) / im δ.

**Proposition 75.1 (cohomological exactness).** A global certificate realization exists if and only if [t] = 0.

*Proof.* [t] = 0 exactly when t ∈ im δ, that is, when some s satisfies δs = t. ∎

The class is invariant under relabelling t ↦ t + δa, and Theorem 74.2 is its graph-theoretic calculation. This cohomology is generated from the specified dependency graph and its transition equations, not imported from the circle double covering; graph cohomology itself is established mathematics, and the construction is internal to the declared model, not a new cohomology theory.

## 76. The exclusion bridge

The preceding results establish a certificate-realization obstruction, not candidate exclusion; a separate bridge is needed.

*Definition 76.1 (candidate-realization bridge).* For an exclusion problem P with candidate class C(P), admissible domain A(P), and independently specified dependency graph Γ_P with transition cochain t_P, a candidate-realization bridge is a map β_P : C(P) ∩ A(P) → {s ∈ G^V : δs = t_P}, verified without using the desired exclusion verdict.

**Theorem 76.2 (graph-obstruction exclusion).** If such a bridge exists, then [t_P] ≠ 0 ⇒ C(P) ∩ A(P) = ∅.

*Proof.* For x ∈ C(P) ∩ A(P), β_P(x) = s satisfies δs = t_P, so [t_P] = 0. ∎

Theorem 76.2 is Theorem 50.1 (and Propositions 30.1 and 9.4) with the obstruction in graph cohomology. It is conditional, and is not a new instance of III.E until β_P is constructed for an independently specified candidate problem.

## 77. A concrete bridge and its limit

*Definition 77.1 (edge-consistent candidates).* For a finite graph Γ with transition cochain t ∈ C¹(Γ; G), let X = G^V, C = X, and A = {s ∈ X : s(v) − s(u) = t_uv for every edge u → v}. The candidate problem is P_(Γ,t) = (X, A, C), with β(s) = s.

**Proposition 77.2 (independent necessity bridge).** If an admissible candidate exists, then [t] = 0.

*Proof.* Any s ∈ C ∩ A satisfies δs = t. ∎

**Corollary 77.3 (certified exclusion).** If [t] ≠ 0, then C ∩ A = ∅. For the triangle of Countermodel 72.1, [t] ≠ 0, computed as Ω = 1 from the transition data alone, so the candidate problem has no admissible candidate. ∎

Limitation. The candidate domain is the set of global assignments of certificate states, so the construction demonstrates an exact obstruction-to-exclusion mechanism for that problem family; it does not transfer to a distinct source-level problem whose candidates are defined independently of certificate states. The bridge is noncircular, but the problem family is deliberately aligned with the certificate realization system. No G3 or G4 claim follows.

## 78. Correction–descent result

Correction withdraws a dependency and removes its edge equation from the active context; restriction to a subgraph keeps only the vertices and active edges belonging to it. For active edge set E_D let Γ_D = (V, E_D); for a subgraph Λ ⊆ Γ, restriction sends the active system to its induced transition data on Λ.

**Proposition 78.1 (correction–restriction commutation).** For edge-deletion correction and subgraph restriction, Restrict(Correct(Γ, t)) = Correct(Restrict(Γ, t)) as active transition records, where the correction on the restricted graph withdraws the withdrawn edges that lie in the restriction.

*Proof.* Both operations keep exactly the edges that belong to the subgraph and have not been withdrawn, with unchanged transition values. ∎

Qualification. Global realizability is not preserved by arbitrary restriction: a graph with a nonzero cycle obstruction may restrict to a forest with none. That is not a failure of commutation but the difference between restricting the data and restricting a global verdict; the verdict must be recomputed from the restricted active structure. This is the responsibility exposed by Convention S in §66.

## 79. The exact boundary of Outcome C in the transition model

The triangle establishes that local witnesses exist; every individual overlap equation is satisfiable; the complete transition system is inconsistent; the inconsistency is detected by a nonzero, relabelling-invariant cycle obstruction; and removing a cycle dependency restores realizability. It does not establish the literal Outcome C of §59, which requires a fixed compatible family of local certificates that fails to descend. The triangle supplies locally satisfiable constraints with no compatible global choice. A sheaf can have local sections everywhere without a global section, and that is not a failure of the sheaf axiom; likewise a certificate realization system may be locally nonempty with an empty global realization set. This is an existence obstruction, not a descent failure. Literal Outcome C requires an independently defined certificate gluing rule whose failure is not merely the absence of compatible realizations; §82 gives one.

## 80. Generativity and research status of §§68 to 79

Constructed: a finite certificate-state system; independently specified overlap requirements; a gauge-invariant cycle obstruction; an exact global-realization theorem; a minimal locally satisfiable but globally inconsistent example; a correction that withdraws dependencies without reversing them; exact recovery after breaking the obstructed cycle; a general finite-graph criterion; a cohomological classification; a concrete candidate-to-realization bridge for edge-consistent candidates; a correction–restriction commutation theorem for the underlying records.

Not constructed: a complete FREMDRIFT certificate presheaf with all responsibility fields; a sound checker for arbitrary proof and adjudication records; effective stack descent for the certificate groupoids; a naturally derived torsor from the full correction system; a nonzero obstruction generated from actual proof-dependency data rather than an explicitly specified transition model; a transfer theorem to a distinct source-level exclusion problem; a historically new invariant or theorem.

G1 achieved; G2, G3 and G4 not established. The construction is complete for its finite graph model; its methods are standard graph cohomology and constraint consistency; it is an internal worked certificate-obstruction model, not a demonstrated discovery.

## 81. Next research obligation

Replace abstract transition requirements with transformations derived from actual certificate records: define two or more independently checked proof routes; record their necessary dependencies; derive overlap comparisons from certified transformations between those routes; determine whether the comparisons admit a coherent global realization; preserve noninvertible correction and independent proof survival; construct any obstruction from those comparison morphisms; and prove a candidate-to-global-certificate bridge independently. The transition data must be derived from proof responsibility, not chosen to produce nonzero cohomology. If actual certificate transformations cannot produce such an obstruction, that failure is retained; no structure is protected from a negative result.

Summary of §§68 to 81. Local satisfiability is not global consistency. Global consistency can be tested by invariants of local transition data. A correction changes the active dependency context and does not retroactively refute the original conditional result. An obstruction to certificate realization is not automatically an obstruction to admissible candidates; the bridge must be constructed and proved independently. The next target is an obstruction generated by actual certificate responsibility.

## 82. Literal Outcome C from certificate admission

Outcome C, in the literal sense of §59, already has an abstract witness: the constant presheaf of Proposition 26.2, where compatible and individually valid local certificates admit no global certificate because the gluing axiom fails. The following gives one generated from the route data of §66, with a connected nonempty overlap.

*Definition 82.1 (single-route admission).* In the model 𝓜 of Definition 66.1, admit a certificate for φ over an open V exactly when a single active route covers V: F(V) = {∗} if V ⊆ dom(π) for some active route π, and F(V) = ∅ otherwise. Compatibility is agreement of the certified proposition, not of the evidence. F is a subpresheaf of the terminal presheaf: if a route covers V, it covers every V′ ⊆ V.

**Proposition 82.2 (Outcome C under single-route admission).** With both routes active, F(U₁) = F(U₂) = F(W) = {∗}, the local certificates on the cover {U₁, U₂} are valid and compatible, and F(U) = ∅. The failed descent axiom is gluing: the restriction map F(U) → M({U₁, U₂}, F) is not surjective (Theorem 27.1 (i)).

*Proof.* π₁ covers U₁ and W, and π₂ covers U₂. The matching family (∗, ∗) is compatible because F(W) has one element. No single route covers U, since dom(π₁) = U₁ and dom(π₂) = U₂ and neither contains the other. ∎

**Proposition 82.3 (the repair is sheafification).** Let F be any subpresheaf of the terminal presheaf on the opens of B. (i) Outcome C occurs on a cover {V_i} of V exactly when F(V_i) = {∗} for every i and F(V) = ∅. (ii) F is a sheaf if and only if Outcome C occurs on no cover. (iii) The sheafification F⁺ has F⁺(V) = {∗} exactly when V has an open cover by sets in F. (iv) In 𝓜, F⁺ is the certified-region sheaf of Convention N: F⁺(V) = {∗} exactly when the active route domains cover V.

*Proof.* (i) For a subterminal presheaf, local certificates on a cover are automatically compatible, since every F(V_i ∩ V_j) has at most one element; a global certificate exists exactly when F(V) = {∗}. (ii) Separation holds automatically for subterminal presheaves, so the sheaf condition is the gluing condition, which is the absence of Outcome C. (iii) This is the standard description of the sheafification of a subterminal presheaf: the closure of F under covering families. (iv) V has a cover by sets each inside some route domain exactly when the route domains cover V. ∎

Reading. In this model Outcome C is not a failure of the proposition: φ holds on U, and Convention N certifies it there. It is a failure of the admission rule, which refuses a determined verdict because the evidence is not a single route: an under-transport in the sense of Laboratory 7 §2. For proposition-level certificates, Outcome C occurs exactly when admission is not local, and sheafification is the minimal repair. Correction does not remove the phenomenon by itself: withdrawing d₁ changes F(U₁) to ∅ and turns the case into Outcome A. Outcome C for the framework's full certificate records, where certificates carry evidence and compatibility is not automatic, remains open (§81, III.A to III.C).

## 92. Minimal correction-complete information: governing question

Cycle signatures · dependency withdrawal · verdict equivalence · minimal sufficient quotients · proof responsibility · information boundaries.

What is the smallest certificate observation that determines the global certification verdict after every authorized dependency withdrawal? Two versions. Version V (verdict completeness): retain enough to determine whether a global certified realization exists after every authorized correction. Version R (responsibility completeness): additionally retain enough to determine which evidence supports each conclusion, which dependencies were necessary, which proof paths survive correction, which checker evidence remains valid, which adjudication states must change, which conclusions lose authority, and which independent certificates survive. These are different requirements; a representation sufficient for V need not suffice for R. The distinction is demonstrated below, not assumed.

## 93. Finite binary dependency system

*Definition 93.1.* Let Γ = (V, E) be a finite undirected graph with fixed edge identities and orientations, each edge an independently identified certificate-transition dependency, and t ∈ C¹(Γ; F₂). A global realization is s ∈ C⁰(Γ; F₂) with δs = t; R(Γ, t) = 1 if one exists and 0 otherwise. For F ⊆ E, the corrected graph is Γ_F = (V, F) with cochain t|_F; the authorized correction κ_F withdraws every edge outside F. The complete correction-verdict profile is P_t(F) = R(Γ_F, t|_F), a map P_t : 2^E → {0, 1}. It contains the realizability verdict for every edge-withdrawal correction and not the checker evidence or adjudication ledger.

## 94. The cycle signature

Let Z₁(Γ; F₂) be the cycle space. For a cycle z, σ_t(z) = ⟨t, z⟩ ∈ F₂ is the parity of the transition values along z.

*Definition 94.1.* The cycle signature of t is the linear map σ_t : Z₁(Γ; F₂) → F₂. Every coboundary vanishes on cycles, so σ_{t+δa} = σ_t for every relabelling a, and σ_t depends only on [t] ∈ H¹(Γ; F₂). Conversely, over F₂ two cochains with the same signature differ by a coboundary, since H¹(Γ; F₂) ≅ Hom(Z₁(Γ; F₂), F₂) for a graph. Signature and class carry the same information.

**Proposition 94.2 (exact correction criterion).** For every F ⊆ E, P_t(F) = 1 if and only if σ_t(z) = 0 for every cycle z supported in F.

*Proof.* By Theorem 74.2 the restricted system is realizable exactly when every cycle sum in Γ_F vanishes, and these sums are σ_t on cycles supported in F. ∎

## 95. The minimality theorem

**Theorem 95.1 (exact correction-profile equivalence).** For transition cochains t and t′ on the same fixed graph Γ, the following are equivalent: (i) P_t(F) = P_{t′}(F) for every F ⊆ E; (ii) σ_t = σ_{t′}; (iii) [t] = [t′] in H¹(Γ; F₂).

*Proof.* (ii) ⇔ (iii) is §94. (ii) ⇒ (i) by Proposition 94.2. (i) ⇒ (ii): for a simple cycle γ, take F to be its edge set; Γ_F is that cycle with isolated vertices, realizable exactly when σ_t(γ) = 0, so σ_t(γ) = σ_{t′}(γ). Every element of the cycle space is a sum of simple cycles, and the signatures are linear, so σ_t = σ_{t′}. ∎

## 96. The canonical minimal quotient

Define t ∼corr t′ when P_t = P_{t′}: no authorized edge-withdrawal correction distinguishes their global verdicts.

**Theorem 96.1 (minimal verdict-sufficient quotient).** For the finite binary dependency system, C¹(Γ; F₂) / ∼corr ≅ H¹(Γ; F₂).

*Proof.* By Theorem 95.1, t ∼corr t′ exactly when [t] = [t′], so ∼corr is equivalence modulo coboundaries. ∎

The quotient is minimal in the factorization sense: every observation sufficient to determine all correction verdicts distinguishes different ∼corr classes, and the quotient itself determines all correction verdicts. It is the coarsest sufficient rendering of Laboratory 7, Proposition 5.9, for the claim set {P(F) : F ⊆ E}, here computed explicitly. It is not a claim of unique shortest encoding or optimal complexity; those need a separate encoding model.

## 97. Exact information size

Let Γ have n vertices, m edges and c connected components. Its cycle-space dimension is β₁ = m − n + c, and H¹(Γ; F₂) ≅ F₂^{β₁}.

**Corollary 97.1 (information lower bound).** There are exactly 2^{β₁} distinct correction-verdict profiles; any fixed-length binary encoding distinguishing them needs at least β₁ bits, and a cycle-basis signature achieves this.

*Proof.* Theorem 95.1 gives a bijection between profiles and classes, of which there are 2^{β₁}; distinguishing that many values needs β₁ bits. For a basis γ₁, …, γ_{β₁} of the cycle space, (σ_t(γ₁), …, σ_t(γ_{β₁})) has β₁ bits and determines the class. ∎

A triangle needs one bit; a tree needs none, since every transition system on it is realizable; a graph with five independent cycles needs exactly five.

## 98. The correction profile as an antichain

*Definition 98.1.* F ⊆ E is minimally obstructed when P_t(F) = 0 and P_t(F′) = 1 for every proper subset F′ ⊂ F. B(t) is the family of minimally obstructed edge sets.

**Theorem 98.2 (minimal bad cycles).** B(t) consists exactly of the edge sets of simple cycles γ with σ_t(γ) = 1.

*Proof.* If F is minimally obstructed, Γ_F contains a cycle-space element with nonzero sum; decomposing it into simple cycles, one of them, with edge set F_γ ⊆ F, has nonzero sum, so F_γ is obstructed, and minimality gives F = F_γ. Conversely, a simple cycle with nonzero sum is obstructed, and every proper subset of its edges contains no cycle and is realizable. ∎

**Corollary 98.3 (exact verdict recovery).** For any active edge set F, P_t(F) = 0 if and only if B ⊆ F for some B ∈ B(t). ∎

**Proposition 98.4 (the realizable sets form a release complex).** The family Δ_t = {F ⊆ E : P_t(F) = 1} is a simplicial complex on E, and its minimal nonfaces are exactly the members of B(t).

*Proof.* If Γ_F is realizable by s, the same s realizes Γ_{F′} for F′ ⊆ F, so Δ_t is closed under subsets and contains ∅. Its minimal nonfaces are the minimally obstructed sets, which are B(t) by Theorem 98.2. ∎

So the correction profile is exactly the structure of Laboratory 2, Part VII: Δ_t is a release complex whose minimal destructive releases, read in edge terms as minimal obstructed configurations, are the negative simplices (Laboratory 2, Proposition 31.5), and B(t) is an antichain. The connection is exact at this level and is not a new discovery.

## 99. Verdict completeness is not responsibility completeness

The cohomology class determines every edge-deletion realizability verdict, but not the underlying certificate evidence.

**Countermodel 99.1.** Let Γ be one edge 1 — 2, so H¹(Γ; F₂) = 0 and every transition record has the same correction-verdict profile. In Ledger A the edge relation is supported by one independently checked route π₁ with dependency d₁. In Ledger B it is supported by π₁ with d₁ and by π₂ with d₂. Both authorize the same relation, have the same class and the same verdict under every edge deletion. Withdraw d₁: in Ledger A the relation loses all certified support; in Ledger B π₂ remains valid and the relation keeps certified support.

**Proposition 99.2 (cohomology does not determine proof responsibility).** The class [t] does not in general determine the surviving evidence and authority state after proof-dependency correction.

*Proof.* Countermodel 99.1 has identical classes and identical edge-deletion profiles, and different required survival outcomes after withdrawing d₁, so the survival map does not factor through [t]. ∎

This does not contradict Theorem 95.1: that theorem concerns corrections deleting specified edges, while Countermodel 99.1 withdraws proof dependencies supporting an edge, which may or may not remove the edge's authority depending on surviving independent routes. Ledger B is the route-set record of Convention N (§66) and the alternative justifications of Laboratory 7, Definition 7.5.

## 100. Two-layer correction architecture

Layer I (obstruction state): [t] ∈ H¹(Γ; F₂), which determines global realizability under every edge-withdrawal correction, provided Γ and its edge identities are fixed and available. Layer II (responsibility state): a provenance-sensitive ledger of active proof routes, necessary dependencies, independent alternative routes, checker evidence, validation states, adjudication states and authorized correction operations; it determines which transition edges remain certified after a proof-dependency correction, and the obstruction layer then evaluates realizability for the resulting active graph. Operational sequence: proof-dependency correction → recompute certified edge support → determine the active dependency graph → restrict the obstruction class → compute global realizability.

**Proposition 100.1 (compositional sufficiency).** If a responsibility record L determines, for every authorized proof correction κ, the resulting active edge set E_κ, and the fixed graph Γ and class [t] are retained, then (L, [t]) determines the global realizability verdict after every such correction.

*Proof.* Given κ, L determines E_κ; the restriction of [t] to Γ_{E_κ} is well defined, since restriction carries coboundaries to coboundaries; and by Theorem 74.2 the corrected system is realizable exactly when the restricted class vanishes. ∎

This is a sufficiency theorem, not a proof that (L, [t]) is a minimal responsibility-complete record; the minimum depends on the proof language, checker, dependency relations and authorized corrections.

## 101. The general minimality target

Let M be a complete certificate system and K its family of authorized correction histories, which may contain several sequential corrections. Let R_h(M) be the responsibility outcome after h ∈ K, including the required certificate and adjudication consequences, not only a Boolean verdict.

*Definition 101.1 (responsibility equivalence).* M ∼R N when R_h(M) = R_h(N) for every authorized history h.

**Theorem 101.2 (abstract minimal responsibility quotient).** The quotient M / ∼R determines every authorized responsibility outcome, and every observation that determines those outcomes distinguishes different ∼R classes.

*Proof.* Every outcome is constant on each ∼R class and factors through the quotient. If an observation identifies M and N with M ≁R N, some history h gives R_h(M) ≠ R_h(N), and one observed value cannot determine both. ∎

This is the factorization principle (Laboratory 7, Proposition 5.9; Laboratory 2, Theorem 27.1) applied to complete correction histories. Remark: the same holds for the objects of any category 𝒞 of certified structures with outcome maps R_h : Ob(𝒞) → O_h: every R_h factors uniquely through Ob(𝒞)/∼R, and every sufficient observation p factors the quotient map uniquely on its image. The quotient is a set and need not inherit a category structure or reconstruct morphisms (Laboratory 10, Countermodel 10.37). It does not construct the quotient, nor show it finite, computable or smaller than the full record. §104 constructs it for survival outcomes in monotone networks.

## 102. Result ledger of §§92 to 101

Proved: 95.1 (the edge-deletion verdict profile is equivalent to the cohomology class); 96.1 (H¹(Γ; F₂) is the canonical minimal verdict-sufficient quotient); 97.1 (the exact fixed-length information requirement is β₁ bits); 98.2 (minimal obstructed sets are the nonzero simple cycles); 98.3 (the antichain of minimal bad cycles determines every edge-deletion verdict); 98.4 (the realizable sets form a release complex with minimal nonfaces B(t)); 99.2 (the obstruction class does not determine proof-dependency survival or adjudication); 100.1 (a sufficient two-layer architecture); 101.2 (the abstract responsibility quotient is characterized by all authorized correction-history outcomes).

Not proved: a computable minimal responsibility quotient for the full certificate language; a general compression theorem for arbitrary proof-dependency networks; a new obstruction generated by actual certificate comparison morphisms; a transfer theorem beyond the existing laboratories; historical novelty. G1 established; G2, G3 and G4 not established.

## 103. The responsibility compression question

The finite graph problem is closed at the level of correction-verdict information: its minimum is the cohomology class. The stronger problem remains: what is the smallest computable representation of proof responsibility that preserves every authorized correction consequence? The next construction begins with a finite proof-dependency network containing alternative independent justifications and derives (1) the exact survival condition for each certified conclusion; (2) the effect of arbitrary sequences of dependency withdrawal; (3) the minimal representation of all resulting authority states; (4) a constructive algorithm computing it; (5) a proof that no smaller representation preserves the required outcomes under the stated observation model. Only then is the responsibility structure connected to global obstruction theory. The target is an exact compression theorem for correction responsibility.

Summary of §§92 to 103. The information required to decide a verdict is not necessarily the information required to correct it. Global obstruction can be compressed; proof responsibility cannot be erased by that compression. The minimal verdict quotient is known for the finite binary graph model; the minimal responsibility quotient remains to be constructed in general. Do not confuse a sufficient summary with a complete certificate.

## 104. Survival responsibility in monotone networks

This section answers items (1), (2), (3) and (5) of §103, and (4) in part, for the survival component of responsibility in monotone networks. Adjudication states beyond survival are not covered.

*Definition 104.1 (supports).* Let N = (V, B, Jst) be a finite monotone justification network (Laboratory 7, Definition 7.5), whose premises B are the withdrawable dependencies. For S ⊆ B, let E(S) be the certified set of (V, S, Jst). A support of a claim v is a set S ⊆ B with v ∈ E(S); μ(v) is the family of minimal supports. A withdrawal history is a finite sequence W₁, …, W_k of subsets of B, withdrawn in order, with no reinstatement.

**Proposition 104.2 (exact survival condition).** (i) E is monotone: S ⊆ S′ implies E(S) ⊆ E(S′). (ii) After the history W₁, …, W_k, the certified set is E(B ∖ (W₁ ∪ … ∪ W_k)); the order of withdrawals does not matter. (iii) v survives the history if and only if some A ∈ μ(v) is disjoint from W₁ ∪ … ∪ W_k.

*Proof.* (i) E(S′) contains S and is closed under the justifications, so it contains the least such set containing S, which is E(S). (ii) Each withdrawal removes premises and no justification restores them, so the premise set after the history is B minus the union. (iii) v ∈ E(B ∖ W) means B ∖ W is a support of v; since B is finite it contains a minimal support. Conversely, if A ∈ μ(v) and A ∩ W = ∅, then A ⊆ B ∖ W and v ∈ E(A) ⊆ E(B ∖ W) by (i). ∎

**Proposition 104.3 (the minimal survival quotient).** Let N and N′ be networks with the same premises B and the same claims. They give the same survival outcome for every claim after every withdrawal history if and only if μ_N(v) = μ_{N′}(v) for every claim v. Hence the family of antichains (μ(v))_v is the quotient of Theorem 101.2 for survival outcomes.

*Proof.* If the families agree, Proposition 104.2 (iii) gives the same outcomes. Conversely, for a fixed v the map S ↦ [v ∈ E(S)] is a monotone Boolean function on subsets of B whose minimal true sets are μ(v), and a monotone Boolean function determines its family of minimal true sets; every subset S arises as B ∖ W for the one-step history W = B ∖ S. So equal outcomes force μ_N(v) = μ_{N′}(v). ∎

The families μ(v) are the labels of an assumption-based truth-maintenance system (de Kleer, 1986); they are computable by propagating minimal supports through the justifications to a fixed point, which is the constructive algorithm of item (4). By blocker duality (Laboratory 2, Theorem 34.4), the minimal withdrawal sets that remove v form the blocker of μ(v), an equivalent representation.

**Proposition 104.4 (minimal in information, not in size).** (i) There are networks with O(k) claims, premises and justifications in which some |μ(v)| = 2^k. (ii) In the same network the blocker of μ(v) has k members, while in a dual network μ(v) has k members and its blocker has 2^k. Neither representation is uniformly smaller, and both can be exponentially larger than the network.

*Proof.* (i) Let v have the single justification ({a₁, …, a_k}, v), and let each a_i have two justifications, ({p_i}, a_i) and ({q_i}, a_i), with premises p_i and q_i. A set S supports v exactly when it contains p_i or q_i for every i, so μ(v) consists of the 2^k choices of one of p_i, q_i for each i. (ii) The minimal sets meeting every member of μ(v) are the pairs {p_i, q_i}: k members. In the dual network, let v have k justifications ({a_i}, v) and each a_i the single justification ({p_i, q_i}, a_i); then μ(v) = {{p_i, q_i}}, k members, and its blocker consists of the 2^k sets choosing one of p_i, q_i for each i. Each network has 2k premises, k + 1 claims and at most 2k + 1 justifications. ∎

Reading. For survival under withdrawal histories in monotone networks, the minimal responsibility quotient exists, is computable, and is the antichain family μ: this is items (1), (2), (3) and (5) of §103 in that scope. Minimal in the factorization sense does not mean small: as §96 cautioned, size needs an encoding model, and the network itself can be exponentially more compact than either antichain form. Open: adjudication states, reinstatement, non-monotone justifications (Laboratory 7, §11 item 13), and an encoding model in which a minimum-size representation can be stated and proved.

## 105. Responsibility–obstruction reconstruction: the problem

From the owner's Laboratories 9 × 10 research insert (23 November 2026), placed in this laboratory under the split ruling; the categorical form uses Laboratory 10, Theorem 10.35.

Two finite results stand: minimal-support antichains determine survival under every premise-withdrawal history (§104), and a graph cohomology class determines global realizability under every specified edge deletion (§§95 to 98). Survival profiles are unions of representable functors, and outcome reconstruction is weaker than structural reconstruction (Laboratory 10, Theorem 10.35 and §57). The question: can the survival information that determines which edges remain certified be composed with the obstruction information that determines whether those edges admit a global realization? §§106 to 115 answer it for a finite binary transition-constraint model, not for the general certificate language.

## 106. The finite model

*Definition 106.1 (responsibility-decorated graph).* Fix a finite graph Γ = (V, E), a finite set B of withdrawable premises, for each edge e an antichain μ(e) ⊆ 2^B of inclusion-minimal sufficient supports (possibly empty, meaning e cannot be certified from any permitted premise state), and a transition cochain t ∈ C¹(Γ; F₂). For an active premise set S ⊆ B, E(S) = {e ∈ E : some A ∈ μ(e) has A ⊆ S}, and Γ_S is the spanning subgraph with edge set E(S). The global realizability verdict is G(S) = 1 if [t|_{Γ_S}] = 0 in H¹(Γ_S; F₂), and G(S) = 0 otherwise. The class [t] is the obstruction data of §§93 to 98 and the antichains are the survival data of §104; the construction assumes the edge certification rules admit the declared minimal-support representation.

## 107. The correction category

*Definition 107.1 (premise-state category).* K_B is the poset (2^B, ⊆) as a thin category, with an arrow S → S′ exactly when S ⊆ S′. Operational withdrawal runs the other way, from a larger active set to a smaller one, so the category of withdrawal operations is K_B^op. The inclusion category expresses monotone survival functors; its opposite expresses withdrawal histories. No nonidentity withdrawal is invertible.

## 108. The representable support formula

For A ⊆ B, y_A(S) = Hom_{K_B}(A, S), which is {∗} if A ⊆ S and ∅ otherwise. For an edge e, its survival profile χ_e has χ_e(S) = {∗} exactly when e ∈ E(S). Then χ_e = ⋃_{A ∈ μ(e)} y_A, and μ(e) is uniquely determined by χ_e: this is the edge-certification instance of Laboratory 10, Theorem 10.35 (i). The representation determines edge survival under every authorized premise withdrawal; it does not reconstruct the original justification network.

## 109. The composite reconstruction theorem

**Theorem 109.1 (finite responsibility–obstruction reconstruction).** For a responsibility-decorated graph (Γ, B, μ, t), the pair (μ, [t]), with the fixed graph Γ and its edge identities, determines (i) the certified edge set after every premise-withdrawal history; (ii) the restricted obstruction class on every resulting active graph; (iii) the global realizability verdict after every authorized withdrawal; (iv) the exact family of premise states under which global realization remains possible.

*Proof.* For a history W₁, …, W_n the final active set is S = B ∖ (W₁ ∪ … ∪ W_n), and by Proposition 104.2, e ∈ E(S) exactly when some A ∈ μ(e) is disjoint from W₁ ∪ … ∪ W_n; so μ determines E(S), which is (i). The fixed graph and edge identities determine the inclusion Γ_S ↪ Γ, and restriction of cochains induces H¹(Γ; F₂) → H¹(Γ_S; F₂), carrying coboundaries to coboundaries, so [t] determines [t|_{Γ_S}], which is (ii). By Proposition 75.1 the constraints on Γ_S are realizable exactly when [t|_{Γ_S}] = 0, which is (iii). Applying this to every S ⊆ B gives U_G = {S : G(S) = 1}, which is (iv). ∎

This is Proposition 100.1 with the responsibility record L given by the minimal supports μ, made exact for survival.

## 110. Global realizability is downward closed

**Proposition 110.1 (correction monotonicity).** If S′ ⊆ S, then G(S) = 1 implies G(S′) = 1.

*Proof.* E(S′) ⊆ E(S) by monotonicity of minimal-support survival, so Γ_{S′} is a subgraph of Γ_S, and a global realization on Γ_S restricts to one on Γ_{S′}; equivalently, restriction sends the zero class to zero. ∎

Equivalently, G(S) = [E(S) ∈ Δ_t]: G is the composite of the monotone map S ↦ E(S) with the release complex Δ_t of Proposition 98.4, which is closed under subsets. Removing certified constraints cannot destroy realizability of the remaining ones in this model. This does not say that withdrawing evidence preserves certification: certification and realizability are different verdicts, and a withdrawal may remove authority from an edge while making the surviving constraints realizable.

## 111. The minimal obstruction frontier

*Definition 111.1.* O_G = {S ⊆ B : G(S) = 0}. By Proposition 110.1 it is upward closed; since B is finite it has a unique antichain of inclusion-minimal elements, β_G = Min(O_G), and G(S) = 0 exactly when some A ∈ β_G has A ⊆ S.

**Theorem 111.2 (exact global verdict compression).** β_G determines the global realizability verdict after every premise-withdrawal history, and it is the unique irredundant family of principal upward sets whose union is O_G.

*Proof.* Every element of a finite upward-closed subset of 2^B contains a minimal element of it, so O_G = ⋃_{A ∈ β_G} {S : A ⊆ S}. Any family of principal upward sets with union O_G contains, for each A ∈ β_G, a set {S : A′ ⊆ S} with A ∈ it, so A′ ⊆ A and A′ ∈ O_G; minimality of A gives A′ = A. An irredundant family contains nothing else. ∎

This is the obstruction-side dual of the minimal-support construction: minimal supports generate an upward-closed survival family, and minimal obstructed premise sets generate an upward-closed nonrealizability family. The duality concerns these two monotone Boolean predicates and does not identify their underlying proof responsibilities.

**Proposition 111.3 (the frontier composed from its parts).** Let B(t) be the minimal bad cycles of Theorem 98.2. Then

β_G = Min { A_{e₁} ∪ … ∪ A_{e_k} : C = {e₁, …, e_k} ∈ B(t), A_{e_i} ∈ μ(e_i) }.

*Proof.* By Corollary 98.3, G(S) = 0 exactly when E(S) contains some C ∈ B(t), that is, when every edge e ∈ C has some A_e ∈ μ(e) with A_e ⊆ S, that is, when S contains A_{e₁} ∪ … ∪ A_{e_k} for some C and some choice of supports. So O_G is the upward closure of the finite family of these unions, and the minimal elements of the upward closure of a finite family are the minimal members of the family. ∎

So the frontier is computed from the two minimal data, the support antichains and the bad cycles, without enumerating the 2^{|B|} premise states of §115; its size is bounded by the number of bad simple cycles times the products of the support counts along them, which can itself be exponential.

**Corollary 111.4 (minimal repairs).** A withdrawal set W restores global realizability from the full premise state, G(B ∖ W) = 1, exactly when W meets every member of β_G. The inclusion-minimal such W are the minimal transversals of β_G, its blocker (Laboratory 2, Theorem 34.4).

*Proof.* G(B ∖ W) = 0 exactly when some A ∈ β_G has A ⊆ B ∖ W, that is, A ∩ W = ∅. ∎

A minimal repair withdraws premises, so by §110 it may remove certification from edges that were never on an obstructed cycle; that cost is read from μ, not from β_G.

## 112. The exact information boundary

The representation (μ, [t]) determines both edge survival and global realizability; β_G determines only the global verdict, and the two need not carry the same responsibility information.

**Countermodel 112.1.** Let Γ be a single edge e joining two vertices, B = {p, q}, and t arbitrary. Γ is a tree, so H¹(Γ; F₂) = 0, every active subgraph is a forest, and G(S) = 1 for every S. System A has μ_A(e) = {{p}}; System B has μ_B(e) = {{q}}. Both have G = 1 everywhere and β_G = ∅, but at S = {p}, e ∈ E_A(S) and e ∉ E_B(S). Identical global verdict information does not determine edge-certification responsibility. ∎

## 113. The second information boundary

Even (μ, [t]) does not reconstruct the complete certificate system. Two justification networks can have identical minimal supports while differing in intermediate proof routes, independent certificate identities, checker evidence, validation states, adjudication states and structural morphisms between proofs (Laboratory 10, Proposition 10.40). Complete survival information with complete global verdict information does not give complete certificate reconstruction. The composite theorem is exact for its declared outcome language, not a theorem of full proof-provenance reconstruction.

## 114. The categorical form

For each edge e, χ_e is a subfunctor of the terminal functor on K_B, so (χ_e)_{e ∈ E} is an object of [K_B, Set]^E. The global verdict G : Ob(K_B) → {0, 1} is antitone, S′ ⊆ S ⇒ G(S) ≤ G(S′), so the obstruction predicate O = 1 − G is monotone and defines a subfunctor of the terminal functor on K_B with representable decomposition O = ⋃_{A ∈ β_G} y_A. Both edge survival and global obstruction admit representable decompositions on the same finite premise-state category, with generating antichains μ(e), the minimal supports of an edge, and β_G, the minimal premise states producing global obstruction. Proposition 111.3 gives their relation explicitly through the minimal bad cycles of the fixed graph and transition class.

## 115. The computable construction

Input: Γ, B, μ, [t]. For each S ⊆ B, compute E(S), construct Γ_S, restrict [t] to Γ_S, decide whether the restricted class vanishes (Corollary 74.4), and record G(S). Output: β_G = Min{S : G(S) = 0}. Since B and Γ are finite, the procedure terminates; it examines up to 2^{|B|} premise states, and no polynomial complexity claim is made. Proposition 111.3 gives an alternative that enumerates bad simple cycles and support choices instead of premise states.

## 116. What has been established, and what remains open

Established in the finite monotone model: Theorem 109.1 (minimal supports and a fixed transition class jointly determine global realizability after every premise withdrawal); Proposition 110.1 (global realizability is downward closed under withdrawal); Theorem 111.2 (the global verdict profile has a unique minimal-obstruction antichain β_G); Proposition 111.3 (β_G from minimal supports and minimal bad cycles); Corollary 111.4 (minimal repairs are the blocker of β_G); Countermodel 112.1 (the global verdict does not determine edge-survival responsibility); the categorical form of §114; the finite algorithm of §115. No historical novelty is claimed.

Open. A, structural reconstruction: the least additional data that make the representation fully faithful for a specified category of responsibility-preserving morphisms. B, non-monotone correction: reinstatement, invalidation and adjudication changes beyond withdrawal-only histories. C, provenance-sensitive obstruction: transition constraints built from actual certificate comparison morphisms rather than an independently assigned cochain. D, descent: when locally certified transition data glue into a global certificate object, not merely a global assignment of binary values. E, minimal complete responsibility: the smallest representation preserving every authorized certificate and adjudication outcome, not only survival and realizability.

Composition: minimal supports → certified edge sets → restricted obstruction classes → global realizability verdicts → minimal obstruction antichain. Every arrow has a declared mathematical meaning; the composite is exact for the specified finite model and lossy with respect to complete proof provenance. The minimum information that determines a global verdict is not necessarily the minimum that determines which relations remain certified, and neither is necessarily the minimum that reconstructs the certificates that established them. A representation is judged against the responsibility it is required to preserve.

## 117. The functorial information-loss theorem: source and scope

From the owner's proposed Laboratories 9 × 10 insert (23 November 2026), placed here under the split ruling. Sources: §98 and §§105 to 116 of this laboratory; Laboratory 10, §§54 to 57. Minimal supports reconstruct survival, bad cycles reconstruct obstruction, the obstruction frontier reconstructs every global verdict under withdrawal, and outcome equivalence is weaker than structural equivalence. §§118 to 128 determine the exact categorical information loss in the map F_t : μ ↦ β_G, for a fixed finite graph, premise set and transition class. No general certificate reconstruction theorem is asserted.

## 118. The source and target posets

Fix a finite graph Γ = (V, E), a finite premise set B and a class [t] ∈ H¹(Γ; F₂). Let P be the set of families μ = (μ(e))_{e ∈ E} with each μ(e) an antichain of subsets of B, E_μ(S) = {e : some A ∈ μ(e) has A ⊆ S}, and μ ≤ ν when E_μ(S) ⊆ E_ν(S) for every S ⊆ B. This is a partial order, since the complete survival profile determines each antichain (Laboratory 10, Theorem 10.35 (i)); it is the edge-level analogue of the outcome order of Laboratory 10, Proposition 10.39. Let Q be the set of antichains of subsets of B, with U_β = {S : some A ∈ β has A ⊆ S} and β ≤ γ when U_β ⊆ U_γ. Each antichain is the unique minimal generating family of its upward closure, so Q is a poset.

## 119. The obstruction functor

For μ ∈ P let O_μ(S) = 1 exactly when [t|_{Γ_{E_μ(S)}}] ≠ 0, and F_t(μ) = Min{S : O_μ(S) = 1}, the frontier β_G of §111.

**Theorem 119.1 (functoriality).** F_t : P → Q is monotone, and so a functor between the associated thin categories.

*Proof.* If μ ≤ ν, then E_μ(S) ⊆ E_ν(S) for every S. If the constraints on Γ_{E_μ(S)} are obstructed, so are those on Γ_{E_ν(S)}, since a realization on the larger graph would restrict to one on the smaller. So O_μ(S) ≤ O_ν(S) for every S, U_{F_t(μ)} ⊆ U_{F_t(ν)}, and F_t(μ) ≤ F_t(ν). ∎

## 120. The exact kernel

*Definition 120.1 (obstruction equivalence).* μ ≡_t ν when F_t(μ) = F_t(ν), equivalently O_μ(S) = O_ν(S) for every S ⊆ B.

**Theorem 120.2 (exact outcome quotient).** The classes of ≡_t are exactly the responsibility profiles indistinguishable by all global realizability verdicts under authorized premise withdrawal.

*Proof.* By Theorem 111.2 the frontier determines the global verdict at every premise state, and the complete verdict profile determines its minimal obstructed premise sets; so equality of frontiers is equality of all global verdicts. ∎

The quotient is exact for the declared global-verdict observations and not complete for edge survival, proof provenance or structural certificate morphisms.

## 121. The universal factorization

Let R_t = F_t(P) ⊆ Q with the inherited order, and q_t : P → R_t, q_t(μ) = F_t(μ).

**Theorem 121.1 (canonical image factorization).** There is a canonical bijection P/≡_t ≅ R_t, which is an isomorphism of posets when P/≡_t carries the image order, [μ] ≤ [ν] exactly when F_t(μ) ≤ F_t(ν). The factorization is P → R_t → Q, with q_t surjective and monotone and the inclusion R_t → Q an order embedding.

*Proof.* The fibres of F_t are the classes of ≡_t, so the induced map from the quotient to R_t is bijective, and by the declared order it preserves and reflects order. The rest follows from the definitions. ∎

**Proposition 121.2 (set-level universal property).** If h : P → X is a function with F_t(μ) = F_t(ν) ⇒ h(μ) = h(ν), there is a unique h̄ : R_t → X with h = h̄ ∘ q_t.

*Proof.* Put h̄(F_t(μ)) = h(μ); fibre constancy makes it well defined and surjectivity of q_t makes it unique. ∎

If X is a poset, h̄ is monotone exactly when F_t(μ) ≤ F_t(ν) ⇒ h(μ) ≤ h(ν); fibre constancy alone does not give monotonicity. The factorization is universal among maps respecting the image order, not among all monotone maps constant on fibres.

## 122. Failure of responsibility recovery

**Theorem 122.1 (no reflection of isomorphism classes).** In general F_t is not injective on objects and does not reflect isomorphism classes.

*Proof.* Let Γ be a single edge e, B = {p, q}, μ(e) = {{p}} and ν(e) = {{q}}. At S = {p}, e ∈ E_μ(S) and e ∉ E_ν(S), so μ ≠ ν, and they are not isomorphic in P. Γ is a tree, so H¹(Γ; F₂) = 0, both obstruction profiles vanish, and F_t(μ) = F_t(ν) = ∅. ∎

Every functor between thin categories is faithful, so the failure is not of faithfulness in the hom-set sense; it is failure to reflect isomorphism classes, and hence to be full.

## 123. A countermodel with nonzero obstruction

**Countermodel 123.1.** Let Γ be a triangle with edges e₁, e₂, e₃ and [t] nonzero on its cycle, and B = {p, q, r}. System A: μ_A(e₁) = {{p}}, μ_A(e₂) = {{q}}, μ_A(e₃) = {{r}}. System B: μ_B(e₁) = {{p}}, μ_B(e₂) = {{q}}, μ_B(e₃) = {{p, r}}. In both, all three edges survive exactly when {p, q, r} ⊆ S, so both have β_G = {{p, q, r}}; but at S = {r}, e₃ survives in A and not in B. F_t(μ_A) = F_t(μ_B) with μ_A ≠ μ_B: the loss is not confined to trivial cohomology. ∎

## 124. Failure to preserve joins and meets

The poset P has binary joins and meets, computed edgewise as Min(μ(e) ∪ ν(e)) and as the minimal members of {A ∪ A′ : A ∈ μ(e), A′ ∈ ν(e)}; Q has them likewise.

**Theorem 124.1 (no general join preservation).** F_t need not preserve binary joins.

*Proof.* Let Γ be a triangle with nonzero cycle obstruction and B = {p}. Let μ certify e₁ and e₂ at {p} and never e₃, and ν certify e₃ at {p} and never e₁ or e₂. Neither activates the obstructed cycle, so F_t(μ) = F_t(ν) = ∅. Their join certifies all three edges at {p}, so F_t(μ ∨ ν) = {{p}}, while F_t(μ) ∨ F_t(ν) = ∅. ∎

So F_t is not in general a left adjoint, since left adjoints preserve existing joins. The obstruction is relational: separately unobstructed edge families may jointly complete a bad cycle.

**Theorem 124.2 (no general meet preservation).** F_t need not preserve binary meets, so it is not in general a right adjoint either.

*Proof.* Let Γ be two disjoint triangles T₁ and T₂, with [t] nonzero on each cycle, and B = {p}. Let μ certify the three edges of T₁ at {p} and nothing else, and ν the three edges of T₂ at {p} and nothing else. Then F_t(μ) = F_t(ν) = {{p}}, so their meet in Q is {{p}}. The meet μ ∧ ν certifies no edge at any premise state, so F_t(μ ∧ ν) = ∅ ≠ {{p}}. ∎

Joins fail because separate families can complete one bad cycle together; meets fail because two families can each be obstructed by a different bad cycle while sharing none.

## 125. The exact observational loss

μ determines S ↦ E_μ(S); F_t(μ) determines only S ↦ O_μ(S). The loss is the partition of P into the fibres Fib_t(β) = {μ : F_t(μ) = β}: a singleton fibre means the global verdicts determine the responsibility profile within P; a larger fibre means distinct profiles have the same global verdict consequences. The lost distinctions are the pairs μ ≠ ν in one fibre. This is observational minimality, not minimum description length, and needs no preferred encoding.

**Proposition 125.1 (the fibres described).** For a minimal bad cycle C ∈ B(t) (Theorem 98.2), let μ(C) = Min{⋃_{e ∈ C} A_e : A_e ∈ μ(e)}. Then F_t(μ) = Min ⋃_{C ∈ B(t)} μ(C), and μ ≡_t ν if and only if Min ⋃_C μ(C) = Min ⋃_C ν(C).

*Proof.* The formula is Proposition 111.3 grouped by cycle; the equivalence is Definition 120.1. ∎

**Corollary 125.2 (invisible responsibility).** (i) If an edge e lies on no minimal bad cycle, F_t(μ) does not depend on μ(e): every change of support on such an edge stays in one fibre. (ii) On a minimal bad cycle, only the cycle-support antichains μ(C), and only through the minimal members of their union, are visible; how a cycle's support is distributed among its edges is not.

*Proof.* (i) μ(e) does not occur in the formula of Proposition 125.1. (ii) The formula depends on μ only through the μ(C), and only through Min of their union. ∎

Countermodel 123.1 is (ii): μ_A and μ_B have the same cycle-support antichain {{p, q, r}} with different distributions on the edges. Theorem 122.1 is (i) on a graph with no cycles.

## 126. The combined representation

J_t(μ) = (μ, F_t(μ)) is injective because its first coordinate is μ, and its image is the graph of F_t; the second coordinate is determined by the first with fixed Γ and [t]. J_t adds a computed consequence, not independent information: it is complete for edge survival and global realizability, it is not a more compressed representation of responsibility, and it does not recover the original justification network.

## 127. The structural reconstruction limit

Laboratory 10, Proposition 10.40, shows that two justification networks can have identical minimal supports and different structural justification sets, so even (μ, F_t(μ)) does not in general distinguish them. The hierarchy complete justification structure → minimal-support responsibility → global obstruction frontier is strict in general: each map can identify structures distinguished above it. The first loss concerns proof routes and structural morphisms; the second, certified edge-survival distinctions invisible to global realizability, located exactly by Corollary 125.2. The observation language determines the legitimate quotient.

## 128. The next open boundary, and the result of §§117 to 127

The finite verdict quotient is characterized. The remaining problem is whether one representation can preserve together: correction-sensitive survival; global obstruction; certificate comparison morphisms; authorized adjudication changes; composition of transformations; reconstruction after noninvertible correction. A full solution needs a declared category of certificate structures and a representation fully faithful for the chosen morphisms; this finite functor does not supply it.

Result. The map from responsibility to global obstruction is functorial. Its fibres are the exact global-verdict equivalence classes, described by cycle-support antichains, and its image is a canonical ordered outcome quotient with an exact set-level factorization property. It is not in general object-reconstructive, and preserves neither joins nor meets in general. It does not reconstruct structural proof morphisms. The information lost is the exact distinction between objects in one obstruction-observation fibre. The minimum responsibility required by a verdict is not the responsibility required to reconstruct the relations that produced it.

## 129. Correction-sensitive certificate reconstruction: the governing question

From the owner's proposed insert following §128 (23 November 2026). §§105 to 128 establish the chain complete justification structure → minimal-support responsibility → global obstruction frontier, each reduction able to lose information. The question here: can a relational representation preserve the certificate structure itself, including dependencies and noninvertible correction? The first task is a category whose morphisms carry a declared form of certificate responsibility; only then is full faithfulness meaningful.

## 130. Finite certificate universe

Fix a finite set U of certificate atoms. An atom may represent a premise identity, a proof identity, a dependency assertion, a checker-evidence identity, a validation-state assertion or an adjudication-state assertion; these are distinct typed atoms, and presence in U does not assert truth or validity. Fix a family C ⊆ 2^U of admissible certificate states, with: (A1) U ∈ C; (A2) C is closed under intersections; (A3) every S ∈ C is dependency-complete according to the declared rules; (A4) distinct proof identities remain distinct atoms; (A5) correction may withdraw atoms provided the resulting state remains in C. A1 and A2 make C a finite closure system; A3 to A5 give its intended certificate interpretation. Not every subset of U is assumed admissible.

## 131. The dependency closure

cl(X) = ⋂{S ∈ C : X ⊆ S}, which exists because U ∈ C. The operator is extensive, monotone and idempotent, and cl(S) = S for every admissible S. For an atom a, P_a = cl({a}) is the smallest admissible state containing a, so it contains every atom the declared rules require whenever a is retained. This is the closure-system mathematics of §2a (Proposition 9.1c); no new closure theory is claimed.

## 132. The certificate-state category

*Definition 132.1.* Cert_C is the thin category with objects the admissible states and a unique arrow S → T exactly when S ⊆ T. The operational correction category is Corr_C = Cert_C^op: a correction arrow S → T exists exactly when T ⊆ S. Every correction removes zero or more atoms and keeps an admissible state; nonidentity corrections are noninvertible, and no removed certificate is reinstated by reversing an arrow.

## 133. The relational test objects

Let 𝒟 be the full subcategory of Cert_C on the distinct principal closures P_a, and for an admissible state S let R(S) : 𝒟^op → Set, R(S)(P) = Hom_{Cert_C}(P, S), which is {∗} if P ⊆ S and ∅ otherwise. By closure, P_a ⊆ S if and only if a ∈ S, so each test object P_a detects whether its generating atom survives. A certificate state is observed through the admissible test objects that map into it.

## 134. The reconstruction theorem

**Theorem 134.1 (fully faithful certificate-state representation).** The restricted Yoneda functor R : Cert_C → [𝒟^op, Set] is fully faithful.

*Proof.* Hom_{Cert_C}(S, T) is a singleton exactly when S ⊆ T and empty otherwise. If S ⊆ T, then P ⊆ S implies P ⊆ T for every P ∈ 𝒟, so there is a unique family of component maps R(S)(P) → R(T)(P), natural because all nonempty values are singletons and 𝒟 is thin. Conversely, let η : R(S) → R(T) be natural and a ∈ S. Since S is closed, P_a ⊆ S and R(S)(P_a) = {∗}; a component map from this singleton exists only if R(T)(P_a) = {∗}, so P_a ⊆ T and a ∈ T. Hence S ⊆ T, Hom_{Cert_C}(S, T) ≅ Nat(R(S), R(T)) for all S and T, and the correspondence preserves identities and composition. ∎

## 135. Exact object reconstruction

**Corollary 135.1.** R(S) determines S: S = {a ∈ U : R(S)(P_a) ≠ ∅}.

*Proof.* a ∈ S exactly when P_a ⊆ S. ∎

The representation reconstructs every retained atom, proof identity, dependency assertion, checker-evidence atom and adjudication assertion, provided these distinctions are encoded as distinct atoms of the fixed universe. It does not manufacture distinctions absent from it.

## 136. Noninvertible correction

**Theorem 136.1 (exact correction detection).** For admissible S and T, there is a correction arrow S → T in Corr_C if and only if R(T) is a subfunctor of R(S).

*Proof.* The arrow exists exactly when T ⊆ S, which by Theorem 134.1 holds exactly when there is a natural transformation R(T) → R(S); its components are maps between empty sets and singletons, so it is a subfunctor inclusion. ∎

A destructive correction is represented as loss of relational test outcomes. The original state need not be recoverable from the corrected one: full faithfulness does not make correction invertible.

## 137. Independent proof paths

**Countermodel 137.1 (conclusion-only observation forgets proof identity).** Let U contain distinct proof atoms p₁ and p₂ and a conclusion atom v, and let S₁ = {p₁, v}, S₂ = {p₂, v} and S₃ = {p₁, p₂, v} be admissible. Observation of the conclusion alone gives v in all three and cannot distinguish them; the principal test for p₁ separates S₁ from S₂, the test for p₂ separates S₂ from S₁, and both detect S₃. The full relational representation preserves proof identities that the conclusion verdict forgets: the certificate-state analogue of Laboratory 10's structural reconstruction distinction. ∎

The countermodel needs one qualification. By (A2), S₁ ∩ S₂ = {v} is then admissible, so the declared rules do not require v to have any support. This is not an accident of the example:

**Proposition 137.2 (closure systems carry conjunctive dependency only).** (i) A family C ⊆ 2^U with U ∈ C is closed under intersections if and only if it is the set of subsets of U closed under some set of implications X → b (if every atom of X is present, so is b). (ii) No intersection-closed family can enforce a disjunctive requirement "if v is present, then p₁ or p₂ is present" while admitting both {p₁, v} and {p₂, v} with p₁ ≠ p₂.

*Proof.* (i) If C is intersection-closed, take all implications X → b with b ∈ cl(X); a set closed under them is closed under cl, hence in C, and every member of C is closed under them. Conversely, sets closed under a family of implications are closed under intersection, and U is closed. (ii) {p₁, v} ∩ {p₂, v} = {v} would be admissible, and it contains v and neither p₁ nor p₂. ∎

So the closure system renders conjunctive dependency ("a requires b"), and the alternative-route responsibility of §§66 and 104, where a conclusion survives if any one of several supports survives, is not a closure rule. It is carried instead by survival functors on the state category:

**Proposition 137.3 (alternatives as survival subfunctors on Cert_C).** Let v be a derived claim whose certification is monotone in the state: v certified at S and S ⊆ T imply v certified at T. Its survival functor χ_v on Cert_C is the union of the representables Hom_{Cert_C}(M, −) over the minimal states M at which v is certified, and this is the unique irredundant such family.

*Proof.* As Laboratory 10, Theorem 10.35 (i), with the finite poset Cert_C in place of (2^B, ⊆): the certified states form a finite upward-closed family, every member contains a minimal one, and any generating family of principal upward sets contains each minimal member. ∎

Conjunctive dependency lives in the closure system, and disjunctive responsibility in the survival functors over it; Countermodel 137.1 shows the first, and §104 with this proposition the second.

## 138. The necessary limitation

Theorem 134.1 reconstructs the morphisms of Cert_C, which are inclusions between admissible states of one fixed universe. It does not reconstruct proof-graph homomorphisms, certificate substitutions, renamings across universes, proof composition, checker computations, adjudication transitions that introduce new state information, or transformations changing the dependency rules. These need a larger category with explicitly defined morphisms, and a fully faithful representation of Cert_C is not automatically one of that larger category.

## 139. The adjudication boundary

If a certificate changes from validated to invalidated and both states are positive atoms, the replacement is not in general a subset correction: S = {proof, validated} and T = {proof, invalidated} are incomparable, so no arrow S → T exists in Corr_C. This identifies a missing morphism type, not a defect in the theorem. A complete adjudication category specifies transition arrows separately from withdrawals and establishes which evidence and responsibility records each transition preserves.

## 140. The minimal test family

Theorem 134.1 shows the principal closures are sufficient; the question is the smallest family 𝒟′ for which Cert_C → [𝒟′^op, Set] remains fully faithful. This is a finite density problem, distinct from minimizing the bits needed to encode states. Cert_C is a finite lattice: meets are intersections and joins are closures of unions.

**Theorem 140.1 (the minimal dense test family is the join-irreducibles).** Let L be a finite lattice and 𝒟′ ⊆ L a full subposet. The restricted Yoneda functor L → [𝒟′^op, Set] is fully faithful if and only if 𝒟′ contains every join-irreducible element of L. Hence the join-irreducible elements form the unique inclusion-minimal, and minimum-cardinality, dense test family. In Cert_C every join-irreducible state is a principal closure P_a, so the minimal family is {P_a : P_a is not the join of the principal closures strictly below it}.

*Proof.* For thin categories, full faithfulness is the condition: if every d ∈ 𝒟′ with d ≤ p satisfies d ≤ q, then p ≤ q. If 𝒟′ contains the join-irreducibles J(L), every p is the join of the members of J(L) below it (standard for finite lattices), so the condition gives p ≤ q. Conversely, let j ∈ J(L) be outside 𝒟′. As j is join-irreducible it has a unique lower cover j₋, and every element strictly below j is below j₋. Then every d ∈ 𝒟′ with d ≤ j satisfies d < j, hence d ≤ j₋, while j ≰ j₋, so the condition fails. Finally, in Cert_C every state S is the join of the P_a with a ∈ S, since S = ⋃_{a ∈ S} P_a; a join-irreducible S is therefore one of them. ∎

This is the join-density theorem of finite lattice theory (Birkhoff; formal concept analysis), stated as a reconstruction result; it is the poset counterpart of Laboratory 10, Proposition 10.9, where a single test object suffices.

## 141. Relation to §§105 to 128

§§105 to 116: minimal supports determine edge survival and obstruction. §§117 to 128: the obstruction functor loses responsibility information. §§129 to 140: a richer relational representation keeps every declared atom and every inclusion morphism. The results are compatible because they concern three observation languages: the global verdict detects obstruction only; edge survival detects certified edge activity; the certificate state detects every retained typed atom and its dependency closure. No lower observation is assumed to reconstruct a higher one.

## 142. Relation to Laboratory 10

Laboratory 10 establishes that relational reconstruction depends on the test family and the declared morphism class. Here the finite test family 𝒟 = {cl({a}) : a ∈ U} is dense in the certificate-state poset, in the sense that restricted Yoneda is fully faithful, and Theorem 140.1 gives the minimal one. This is not a claim that primitive identity has been eliminated from the formal definition: the atoms and their identities remain part of the model. What is proved is that the complete relational test profile recovers those identities and the inclusion structure.

## 143. Status and result of §§129 to 142

Proved within the finite model: the certificate-state inclusion category and its noninvertible withdrawal correction category; full faithfulness of restricted Yoneda on principal closures (Theorem 134.1); exact reconstruction of retained atoms (Corollary 135.1); exact detection of admissible withdrawal corrections (Theorem 136.1); conjunctive-only expressiveness of closure systems (Proposition 137.2); alternatives as survival subfunctors (Proposition 137.3); the minimal dense test family (Theorem 140.1). Countermodel 137.1: conclusion-only observation loses independent proof identities. Not established: the full certificate transformation category; non-monotone adjudication morphisms; provenance-derived obstruction; descent for the complete certificate language; reconstruction across changing certificate universes.

Result. A finite dependency-closed certificate-state category admits a fully faithful relational representation by its principal dependency closures, minimally by its join-irreducible states. It reconstructs every declared atom and every admissible state-inclusion morphism, and noninvertible correction is preserved as relational loss. Closure systems render conjunctive dependency; alternative routes are rendered by survival functors over the states. The result does not extend automatically to transformations outside the declared category; the next boundary is the construction of the full responsibility-preserving certificate transformation category.

## 144. Terminal question

Which known renderings carry the Negative Simplex's certified exclusion exactly, and can any rendering return to it an obstruction or exclusion it did not already state?

Can a global impossibility be certified by an invariant that is invisible on every individual local region? The circle construction (§28) establishes the phenomenon for global sections, and §§35 to 39 give it as an exclusion with a proved bridge (Theorem 38.2). The remaining task is to establish it for an exclusion problem of the framework's own certificate data through a certified necessary-condition bridge (§30, III.A to III.D): not merely to glue local exclusions, but to construct an invariant that detects why a globally admissible object cannot exist even though all required local structures exist.

Can a correction-sensitive certificate system support effective descent while retaining independent proof paths, noninvertible corrections, necessary dependencies and adjudication states? If so, does a naturally arising restricted torsorial layer admit an obstruction whose nonvanishing excludes admissible candidates through an independently proved bridge? If not, can the failure itself be characterized by a useful invariant? The target is not another abstract torsor but a certificate system whose own responsibility structure generates the obstruction. In the minimal model correction commutes with restriction and gluing, and no Outcome C arises under route-set records (§66). A transition-constraint model gives a computable cohomological obstruction to global realization (§§68 to 78), and single-route admission gives literal Outcome C, repaired by sheafification (§82). The open question is an obstruction generated by the framework's own certificate records, with transition data derived from proof responsibility and a candidate bridge proved independently (§81). Verdict information is compressed exactly by the cohomology class (§§92 to 98); survival responsibility in monotone networks by the minimal-support antichains (§104); what remains is responsibility beyond survival, and an encoding model in which the smallest representation can be proved.

Jointly with Laboratory 10: determine when the exact finite responsibility invariants of §§92 to 104 lift to a correction-compatible categorical representation without losing responsibility (Laboratory 10, Theorem 10.35 and §§55 to 57).

The laboratory succeeds mathematically when its constructions yield independently checkable consequences beyond reformulation. It remains open when those consequences have not been established. The objective is not maximum generality. The objective is productive generality. A sufficiently general structure should make some previously difficult mathematical work unnecessary, not by concealing the work, but by proving a result that genuinely subsumes it.

## Final principle

Do not attack every candidate.

Construct the conditions under which candidates can exist.

Prove when those conditions cannot be satisfied.

Then determine whether the construction itself generates new mathematics.

Protect the test. Never the result.

End — Laboratory 9 · R21
