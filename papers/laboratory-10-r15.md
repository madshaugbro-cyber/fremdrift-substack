# FREMDRIFT — Laboratory 10

## The Mathematics of Relation Without Primitive Identity

Yoneda · universal properties · higher categories · homotopy type theory · univalence · internal logic

Research programme · R15 · 24 November 2026

Structural · non-ontological · type-clean · correctable · open

## Typing

The framework is master. The responsibility examined here is the framework's: distinction held in relation without collapse into identity. It is the primitive form of Laboratory 4, coherent relational asymmetric distinction (Laboratory 4, §2): distinction without isolation, relation without collapse, coherence without identity. Category theory, Yoneda, universal properties, higher categories, homotopy type theory, univalence and topos logic are known renderings of that responsibility. Laboratory 10 tests which renderings carry it, what notion of identity each recovers from relations, and what each loses. A proof holds on its own premises inside its rendering; the typing decides which is source and which is rendering and adds no premise to any proof.

**The Y–V–Z jurisdiction.** V is not a mathematical bridge. V is the crossing responsibility between relation in Y and mathematical rendering in Z. V has no mathematics; V renders, and projects where projection is admissible. Not everything rendered is projected. Mathematics is downstream of projection. The structural dependency, not a temporal succession, is:

Y, relation
↓
admissibility
↓
selection
↓
Primary-Field coordinate
↓
V access
↓
V rendering
↓
MDSL constrains the admissibility of further projection
↓
projection may or may not occur
↓
Z, mathematical availability

V does not originate relation, does not perform admissibility, and becomes neither Y nor Z. Availability to V does not guarantee rendering, and rendering does not guarantee projection; only what is projected becomes available in Z.

Mathematics may investigate composition, distinction, representability, identity reconstruction, observational equivalence, correction, recoverability and invariants of differentiated structure. It may not infer that its own primitive objects, arrows, identities or operations are the origin of relation in Y. A mathematical representation of relation is not the relation's upstream source.

FORMAL RECONSTRUCTION ≠ ORIGINATION
REPRESENTABILITY ≠ EXISTENCE IN Y
MATHEMATICAL COMPLETENESS ≠ UPSTREAM RECOVERY

No mathematical operator representing V itself, no bridge object required to operate V, no category whose morphisms are assumed to constitute V, no mathematical identity imposed on V, and no formal derivation of V from Z is introduced. V may have mathematical consequences without itself becoming mathematical.

V-PROJECTION ≠ MATHEMATICAL OPERATION
V-RENDERING ≠ V
THE RENDERING DOES NOT BECOME ITS SOURCE

A typed mathematical map may represent one declared aspect of a V-crossing. Such a map is not V itself: representation of a crossing ≠ mathematical definition of V. The fidelity of that representation requires its own typed justification. This does not prohibit the Laboratories 4 × 7 formal bridge, whose map v_out : D → S_Z represents one declared aspect of an outward V-crossing and appears in Laboratory 7, §8 (The constitutional crossing), as the rendering r.

The governing architectural question remains: can existence or individuation be established through relation without presupposing independently individuated relata? Laboratory 10 does not replace it with a mathematical existence theorem. It investigates which mathematical structures can faithfully render relation without primitive identity, and which distinctions survive projection, formalization, reconstruction and correction. No mathematical result reverses the Y–V–Z dependency.

No physical interpretation, computational application or practical use is required.

Claim types as in Laboratories 0 to 9: architectural commitment, definition, assumption, proposition (proved in full), standard result (cited), countermodel, open problem, research obligation.

## 0. Governing question

Can mathematical identity be recovered entirely from relational structure? More precisely: under which conditions does the totality of an object's relations determine that object, and what notion of identity does this determination provide?

Six notions are kept apart: literal equality; isomorphism; equivalence; homotopy equivalence; identity types; univalent identification. The objective is not to eliminate primitive identity by declaration, but to identify renderings in which identity is characterized, reconstructed or related to equivalence through precise theorems.

## 1. The first distinction

Equality is not isomorphism. In a category 𝒞, A = B identifies objects within a specified foundational language; A ≅ B means there are f : A → B and g : B → A with g ∘ f = id_A and f ∘ g = id_B. Distinct objects may be isomorphic: {0, 1} and {a, b} are not equal, and are isomorphic in Set. The first question is what relational information determines an object up to isomorphism.

## 2. The Yoneda construction

Let 𝒞 be locally small. For each object A, the representable presheaf h_A = Hom_𝒞(−, A) assigns to X the set Hom_𝒞(X, A), and to u : Y → X the map h_A(u) : f ↦ f ∘ u. The Yoneda lemma: for every presheaf F : 𝒞^op → Set there is a natural bijection Nat(h_A, F) ≅ F(A); in particular Nat(h_A, h_B) ≅ Hom_𝒞(A, B), and the Yoneda embedding y : 𝒞 → [𝒞^op, Set] is fully faithful (standard).

**Corollary 10.1.** h_A ≅ h_B ⇔ A ≅ B (standard).

The complete representable relational profile determines an object up to isomorphism. It does not establish literal equality.

## 3. How much relational information is necessary?

Yoneda uses all morphisms from all objects. Let 𝒟 be a full subcategory of test objects and N_𝒟(A) = Hom_𝒞(−, A)|_𝒟 the restricted relational profile, a presheaf on 𝒟. When does N_𝒟(A) ≅ N_𝒟(B) imply A ≅ B?

Results already in the archive, cited:

- Set-level case. A record map identifies its source exactly when it is injective (Laboratory 4, Theorem 4.1); a property is recoverable exactly when it is constant on the fibres (Laboratory 4, Theorem 4.2; Laboratory 7, Theorem 5.3); the most any rendering can decide is its fibre verdict, and the coarsest sufficient rendering for a set of claims is the quotient they induce (Laboratory 7, Theorem 5.7 and Proposition 5.9); a family of observations is minimally sufficient exactly when each member has an exclusive witness (Laboratory 2, Theorem 27.1).
- Detection of the empty object. A class of test objects detects initiality exactly when the initial object is strict, and the noninitial members of a strong generating set do so (Laboratory 9, Theorem 18.1 and Proposition 23.1). A generating family need not detect (Laboratory 9, §23).

**Proposition 10.2 (dense test families determine identity).** If 𝒟 is dense in 𝒞, the restricted Yoneda functor N_𝒟 : 𝒞 → [𝒟^op, Set] is fully faithful (standard), and so N_𝒟(A) ≅ N_𝒟(B) implies A ≅ B.

*Proof.* A fully faithful functor reflects isomorphisms: an isomorphism φ : N_𝒟(A) → N_𝒟(B) and its inverse are images of unique maps f : A → B and g : B → A, and full faithfulness gives g ∘ f = id_A and f ∘ g = id_B. ∎

**Countermodel 10.3 (a generator that does not determine identity).** In the category of groups let 𝒟 = {ℤ}, a generator. N_𝒟(G) is the underlying set of G with the action of End(ℤ) ≅ ℤ by power maps g ↦ g^n. Let p be an odd prime, H the Heisenberg group of order p³ (upper unitriangular 3 × 3 matrices over F_p) and E = (ℤ/pℤ)³. Both have exponent p, so in each every nonidentity element generates a subgroup of order p, the nonidentity elements fall into (p³ − 1)/(p − 1) lines of p − 1 elements, and n acts on each line as multiplication of the exponent by n mod p. A bijection that matches lines to lines and, within each line, g^k to g′^k for chosen generators g and g′ commutes with every power map, so N_𝒟(H) ≅ N_𝒟(E). But H is nonabelian and E is abelian, so H ≇ E.

*Proof of the exponent.* For p odd, (I + X)^p = I + pX + (p choose 2)X² = I for strictly upper triangular X, since X³ = 0 and p divides (p choose 2). ∎

So being a generator is not enough. The relational profile determines identity exactly up to the kernel relation A ∼ B ⇔ N_𝒟(A) ≅ N_𝒟(B), which here is coarser than isomorphism.

Research obligation 10.A. Investigate dense subcategories, restricted Yoneda embeddings, generating families, faithfulness and full faithfulness, and reconstruction from partial relational data; determine the minimum structural conditions under which relational reconstruction succeeds.

## 4. Universal properties

An object may be characterized not by its internal construction but by the morphisms it admits. A product A × B has projections p_A, p_B such that for every X and f : X → A, g : X → B there is a unique u : X → A × B with p_A ∘ u = f and p_B ∘ u = g. This determines the product up to unique isomorphism compatible with the projections (standard). Universal characterization does not require a preferred construction.

Research obligation 10.B. Study initial and terminal objects, products and coproducts, pullbacks and pushouts, limits and colimits, adjunctions and representable functors, and determine which uniqueness statements follow from each universal property. Uniqueness is proved for each property, not assumed (used in Laboratory 9, research obligation 9.D).

## 5. The relational reconstruction problem

Suppose an object is specified only through its relations to other objects. Can its internal presentation be eliminated? Five distinct problems: R1, reconstruction up to isomorphism; R2, up to categorical equivalence; R3, up to homotopy equivalence; R4, identification through an identity type; R5, reconstruction from incomplete relational data. A solution to one does not solve the others.

Exact instances already in the archive (Laboratory 2, Part VI), each with an established boundary:

- A finite group is reconstructed from its tensor category of representations with the fibre functor; ordinary naturality without tensor coherence gives only its group algebra (Laboratory 2, Theorem 24.1 and Proposition 24.2). Instance of R1 with a boundary at R5.
- An algebra is reconstructed from its module category only up to Morita equivalence, until a generator is distinguished (Laboratory 2, Proposition 25.1). Instance of R2: the relations determine identity only up to equivalence.
- A Stanley–Reisner ring is reconstructed from its multigraded minimal relations, and not once the multigrading is released (Laboratory 2, Theorem 22.1 and Proposition 22.2). Instance of R5.
- k[[x]] is reconstructed from its Koszul dual only in completed form, so k[x] and k[[x]] are not told apart (Laboratory 2, Proposition 23.1 and Theorem 23.2). Instance of R5 with an identification boundary.
- The transformation groupoid of a torsor does not determine its group: ℤ/4ℤ and ℤ/2ℤ × ℤ/2ℤ have isomorphic action groupoids (Laboratory 9, Proposition 44.2). The relations determine the object only up to contractibility.

## 6. Higher categories

In a 2-category, morphisms are related by 2-morphisms; in higher categories, relations between relations continue through higher dimensions. The hierarchy objects → 1-morphisms → 2-morphisms → 3-morphisms → … does not make each level a function of the previous one: composition and coherence must be specified, and in an ∞-category higher morphisms and their coherences are part of the structure.

Research obligation 10.C. Investigate strict and weak higher categories, coherence conditions, equivalences in ∞-categories, mapping spaces, the homotopy category, and higher Yoneda embeddings. Central question: what becomes of relational reconstruction when morphisms are structured spaces rather than sets?

## 7. Identity as mathematical structure

In intensional type theory identity is an identity type Id_A(a, b), or a =_A b, and a proof of identity is a term of it. Identity need not be proof-irrelevant: different identity proofs may carry distinct higher structure. Under the homotopical interpretation types correspond to spaces, terms to points, identities to paths and higher identities to homotopies, which leads to homotopy type theory.

Research obligation 10.D. Study identity introduction and elimination, path induction, transport along equality, higher identity types, contractibility and equivalences of types. Do not assume all identity types are mere propositions.

## 8. Univalence

For a universe U and A, B : U there is a canonical map idtoequiv : (A =_U B) → Equiv(A, B). The univalence axiom asserts that this map is an equivalence, so (A =_U B) ≃ Equiv(A, B). It does not assert that equivalent types are judgmentally identical; it relates identity in the universe to equivalence of types, and the distinction between propositional identity and judgmental equality remains essential.

Research obligation 10.E. Determine why equivalence is the appropriate notion; how univalence affects transport; how it relates to function extensionality; how it changes reasoning about structures; which higher identities become visible.

## 9. Toposes and internal logic

An elementary topos is a category with finite limits, exponentials and a subobject classifier. It supports an internal higher-order intuitionistic logic that need not satisfy excluded middle, so different toposes support different internal logical environments. This does not make statements arbitrary; their interpretation depends on the specified universe. In a topos the subobjects of every object form a Heyting algebra and the initial object is strict (standard; used in Laboratory 9, Propositions 15.3 and 15.8).

Research obligation 10.F. Investigate subobject classifiers, Heyting algebras, internal languages, geometric morphisms, sheaf toposes and logical interpretations. Central question: how does the meaning of identity depend on the ambient categorical structure?

## 10. Countermodels

A. Isomorphism does not imply literal equality: distinct sets can be bijective.

B. Partial relational profiles may fail to distinguish objects: an insufficient family of test objects may give identical observations for nonisomorphic objects. Countermodel 10.3 gives one for a generating family.

C. Equivalence of categories does not imply isomorphism of categories.

D. An equivalence of types is not automatically a judgmental equality; univalence does not erase the distinction.

E. Not every category is a topos; internal higher-order logic requires specific categorical conditions.

F. Not every higher-categorical construction has strictly associative composition; weak composition requires coherent higher data.

## 11. The central mathematical problem

Characterize a class of mathematical structures in which (1) objects are recoverable from relational data; (2) the recovery is unique up to a specified notion of equivalence; (3) that notion is intrinsic to the ambient structure; (4) higher relations preserve the reconstruction; (5) no preferred external presentation is needed. Identify precise hypotheses and prove the corresponding reconstruction theorems, distinguishing established results from new questions. Yoneda already solves an important instance; higher Yoneda theory and univalent foundations provide further established machinery; Laboratory 2, Part VI supplies exact instances with boundaries. Any extension must say exactly what remains unresolved.

## 12. Development path

Stage I: the Yoneda lemma. Stage II: uniqueness of universal objects up to the appropriate unique isomorphism. Stage III: reconstruction from restricted classes of test objects (§3). Stage IV: relational reconstruction in higher categories. Stage V: identity types and univalence. Stage VI: internal logic in toposes. Stage VII: the independent structural question of §13. No stage justifies another through conceptual resemblance; each claim stands on its own definitions and proof.

## 13. Stage VII: the identity a relation determines

*Definition 13.1 (relational identity of a rendering).* A relational rendering is a functor Φ : 𝒞 → 𝒟 assigning to each object its declared relational data. Its relational identity is the relation A ∼_Φ B ⇔ Φ(A) ≅ Φ(B).

Every relational rendering determines identity exactly up to ∼_Φ, which always contains isomorphism, since functors preserve isomorphisms. The question "do relations determine identity?" becomes, for each declared rendering, the comparison of ∼_Φ with the notions of §0:

- ∼_Φ equals isomorphism when Φ is the full Yoneda embedding (Corollary 10.1), or the restricted Yoneda functor of a dense subcategory (Proposition 10.2).
- ∼_Φ is strictly coarser than isomorphism for the generator ℤ in groups (Countermodel 10.3), for module categories (Morita equivalence, Laboratory 2, Proposition 25.1), and for action groupoids of torsors (Laboratory 9, Proposition 44.2).

Stage VII question. For a declared class of relational renderings, characterize when ∼_Φ coincides with isomorphism, and when it does not, identify ∼_Φ intrinsically: as an equivalence notion of the ambient structure (Morita, homotopy, contractibility), rather than as an artefact of the chosen test family. In particular: (i) is there a restricted Yoneda functor that reflects isomorphism classes without being fully faithful, that is, with 𝒟 not dense? (Answered: yes, Theorem 10.4.) (ii) for which ambient structures is the coarsest identity recoverable from a given test family itself characterized by a universal property? This is the relational-identity counterpart of the coarsest sufficient rendering (Laboratory 7, Proposition 5.9), with isomorphism classes in place of truth values.

## 14. Governing distinctions

L10.1 Equality ≠ isomorphism.

L10.2 Isomorphism ≠ equivalence of categories.

L10.3 Equivalence ≠ judgmental equality.

L10.4 Representation ≠ represented object.

L10.5 Relational reconstruction ≠ literal identity.

L10.6 Universal property ≠ chosen construction.

L10.7 Higher structure ≠ repeated ordinary structure.

L10.8 Internal logic ≠ arbitrary logic.

L10.9 Generality ≠ mathematical depth.

L10.10 Established theorem ≠ new discovery.

L10.11 Preserve exactly the distinctions required for lawful correction and reconstruction. (This is G0′, Laboratory 0 §12; instances here: Theorem 10.35, Propositions 10.39 and 10.40.)

## 15. Status of the results

Standard, cited: the Yoneda lemma and Corollary 10.1; full faithfulness of restricted Yoneda on a dense subcategory (in Proposition 10.2); uniqueness of products up to unique isomorphism; the facts about toposes in §9; univalence as stated in §8.

Proved in §§110 to 119: Theorem 112.1, Corollary 112.2, Proposition 113.1, Countermodel 113.2, Theorem 114.2, Proposition 114.3, Corollary 114.4, Countermodel 115.1, Proposition 115.2, Theorem 116.1, Countermodels 117.1 and 117.2; elementary. Proved in §§99 to 108: Theorem 101.1 (object recovery under A1 to A3; the object-free presentation of a category, standard), Countermodel 103.1, Corollary 103.2. Proved in §§91 to 98: Theorem 92.2 (the standard representability criterion), Corollary 92.3, Countermodel 93.1, Theorem 94.1, Proposition 95.1, Countermodel 95.2, Proposition 96.1, Countermodel 96.2; elementary. Proved here, elementary: Proposition 10.2 (from the standard fact), Countermodel 10.3, Theorem 10.4, Corollary 10.5, Theorem 10.6, Corollary 10.7, Proposition 10.8, Proposition 10.9. Computed in §90: Proposition 90.2 (exhaustive computation, method validated against Corollaries 84.2 and 86.2). Proved in §§80 to 88: Lemma 82.1, Theorems 83.1, 84.1, 85.1, 86.1, 88.1, 88.3, Corollaries 84.2, 86.2, 88.2. Computed and proved in §79: Proposition 79.2 (exhaustive computation, scripts archived), Proposition 79.3 (full-faithfulness criterion on free categories). Proved in §§59 to 77: Theorems 63.2, 65.1, 68.1, 69.1, 71.1, Propositions 69.2, 69.3, 74.1, Countermodels 64.1, 69.4; elementary or standard (free categories, Yoneda, congruences). Proved in §§55 to 57: Countermodel 10.37, Propositions 10.39 and 10.40 (Definitions 10.35a, 10.36, 10.38). Proved in §54: Theorem 10.35 (responsibility reconstruction), with Definition 10.34; elementary. Proved in §§40 to 53: Theorems 10.23, 10.24, 10.28, 10.30, Propositions 10.31, 10.33, Corollary 10.32, Countermodel 10.25; definitions 10.20 to 10.22, 10.26, 10.27, 10.29. Proved in §§28 to 39: Theorems 10.12, 10.14, 10.16, Corollary 10.15, Propositions 10.17, 10.18, Countermodels 10.13, 10.19. Standard there: thin categories of preorders and partial orders; full faithfulness and reflection of isomorphisms; cover relations and transitive reduction of finite acyclic relations. Not established: that every architectural dependency is a categorical morphism; that composition alone constitutes architectural coherence; that arbitrary transformations preserve asymmetric distinction. Standard results used in §§18 to 25: classification of finite-dimensional vector spaces by dimension; a full subcategory is dense exactly when its restricted Yoneda functor is fully faithful; idempotent completion.

Cited from the archive: Laboratory 2, Part VI (Theorems 22.1, 23.2, 24.1, Propositions 22.2, 23.1, 24.2, 25.1); Laboratory 4, Theorems 4.1 and 4.2; Laboratory 7, Theorems 5.3 and 5.7, Proposition 5.9; Laboratory 9, Theorem 18.1, Propositions 23.1 and 44.2.

Research obligations, not results: 10.A to 10.O, 98.1, 105.2, the programme of §107, 119.1, 119.2; Stages IV to VI; the Stage VII question of §13.

No historical novelty is claimed. Review: the proofs were checked by Claude; none has been independently reviewed.

## 16. Stage VII investigation

Object reconstruction without morphism reconstruction (§§17 to 27). Claim types: definition, proposition and theorem proved in full, countermodel, research obligation. No historical novelty is claimed.

## 17. The separation problem

§§2 to 15 established two boundaries: the full Yoneda embedding reconstructs objects and morphisms (Corollary 10.1), and a generating object need not determine isomorphism classes through its restricted profile (Countermodel 10.3). A third possibility remains: a relational rendering may determine every object's isomorphism class while failing to reconstruct the morphisms between objects. §§18 to 24 construct it and identify additional relational data that remove the failure. This answers question (i) of §13: a restricted Yoneda functor can reflect isomorphism classes without being fully faithful.

## 18. The category and its test object

Let k = F₂ and 𝒞 = FinVect_k, the finite-dimensional k-vector spaces and k-linear maps. Let 𝒟₁ be the full subcategory on the single object k, and N₁ : 𝒞 → [𝒟₁^op, Set], N₁(V) = Hom_𝒞(−, V)|_{𝒟₁}. Since End_𝒞(k) = {0, id_k}, the profile N₁(V) is the set Hom_𝒞(k, V) ≅ V with the action of the zero endomorphism, which sends every element to the zero vector. So N₁(V) is the underlying pointed set of V, and a natural transformation N₁(V) → N₁(W) is exactly a function f : V → W with f(0) = 0. No additivity condition is imposed.

## 19. Object reconstruction does not imply morphism reconstruction

**Theorem 10.4.** N₁ : FinVect_{F₂} → [𝒟₁^op, Set] is (i) faithful; (ii) reflects isomorphism classes, N₁(V) ≅ N₁(W) ⇔ V ≅ W; (iii) not full. Relational profiles can determine every object's isomorphism class without determining all morphisms.

*Proof.* (i) If linear f, g : V → W induce the same natural transformation, their components at k agree; under Hom(k, V) ≅ V and Hom(k, W) ≅ W these components are the underlying functions, so f = g. (ii) An isomorphism of profiles is a bijection of pointed sets, so |V| = |W|; since |V| = 2^{dim V} and |W| = 2^{dim W}, dim V = dim W, and finite-dimensional spaces over one field are isomorphic exactly when their dimensions agree. The converse holds because every functor preserves isomorphisms. (iii) On V = F₂² with e₁ = (1, 0), e₂ = (0, 1), let φ(0) = 0, φ(e₁) = 0, φ(e₂) = 0, φ(e₁ + e₂) = e₁. φ preserves zero, so it is a natural transformation N₁(V) → N₁(V); but φ(e₁ + e₂) = e₁ while φ(e₁) + φ(e₂) = 0, so φ is not linear and is induced by no morphism of 𝒞. ∎

**Corollary 10.5.** 𝒟₁ is not dense in 𝒞.

*Proof.* A dense full subcategory has fully faithful restricted Yoneda functor, and N₁ is not full. ∎

The following are distinct: object detection; object reconstruction up to isomorphism; faithfulness on morphisms; fullness on morphisms; full relational reconstruction. Theorem 10.4 gives a rendering with the first three and not the last two.

## 20. What the first rendering forgets

N₁(V) records the elements of V and the distinguished zero, and does not enforce preservation of vector addition. Over F₂, scalar multiplication adds no requirement beyond preservation of zero. So the first rendering retains enough to recover dimension and not enough to characterize linear maps. This is an exact information boundary: not a claim that the vector-space structure is absent from V, but that the declared rendering does not enforce it on transformations between profiles.

## 21. Adding a second test object

Let 𝒟₂ be the full subcategory on k and k², and N₂ : 𝒞 → [𝒟₂^op, Set] the restricted Yoneda functor. The test object k² brings relations involving pairs of vectors. 𝒟₂ contains the coordinate inclusions i₁, i₂ : k → k², i₁(1) = (1, 0), i₂(1) = (0, 1), the coordinate projections p₁, p₂ : k² → k, and the diagonal Δ : k → k², Δ(1) = (1, 1). The proof of Theorem 10.6 uses i₁, i₂ and Δ.

## 22. Recovery of full faithfulness

**Theorem 10.6.** N₂ : FinVect_{F₂} → [𝒟₂^op, Set] is fully faithful.

*Proof.* Faithfulness follows as in Theorem 10.4, since the component at k determines the underlying function. For fullness, let α : N₂(V) → N₂(W) be a natural transformation, and f : V → W its component at k. Naturality for the zero endomorphism of k gives f(0) = 0. Identify Hom(k², V) ≅ V × V and Hom(k², W) ≅ W × W. Precomposition with i₁ and i₂ extracts the two coordinates, so naturality for them gives α_{k²}(v, w) = (f(v), f(w)). Precomposition with Δ sends (v, w) to v + w, so naturality for Δ gives f(v + w) = f(v) + f(w). Over F₂, additivity with f(0) = 0 is linearity, so f is a morphism of 𝒞. At k and at k², the only objects of 𝒟₂, α and N₂(f) act by f and by (v, w) ↦ (f(v), f(w)), so α = N₂(f). ∎

**Corollary 10.7.** 𝒟₂ is dense in FinVect_{F₂}.

*Proof.* A full subcategory is dense exactly when its restricted Yoneda functor is fully faithful (standard), and Theorem 10.6 gives full faithfulness. ∎

## 23. The exact reconstruction boundary

For 𝒟₁ = {k}: objects recoverable up to isomorphism, yes; morphisms faithfully represented, yes; all profile transformations linear, no; restricted Yoneda fully faithful, no. For 𝒟₂ = {k, k²}: yes to all four. The decisive additional condition is the naturality relation expressing addition. The second rendering does not change the objects represented; it changes which transformations between their profiles are admissible.

## 24. The missing relation is additivity

**Proposition 10.8.** For finite-dimensional F₂-vector spaces V and W, the image of Hom_𝒞(V, W) in Nat(N₁(V), N₁(W)) consists exactly of the zero-preserving functions that preserve binary addition.

*Proof.* Every linear map preserves zero and addition. Conversely, a function preserving zero and addition is F₂-linear, since the only scalars are 0 and 1. Natural transformations of N₁-profiles are exactly zero-preserving functions, so the image consists of those that also satisfy f(v + w) = f(v) + f(w). ∎

The obstruction to fullness is not an unidentified defect: it is the failure of the first rendering to enforce one specified operation, and the second test object supplies the naturality conditions that enforce it. The recovery is exact.

## 25. Limits of the result, and one test object suffices

Theorem 10.4 does not prove that all relational reconstruction needs multiple test objects, and Theorem 10.6 does not prove {k, k²} minimal among all test families or renderings. The results concern the declared category, test subcategories and restricted Yoneda functors. F₂ is deliberate: over other fields scalar compatibility and additivity must both be enforced. Finite dimension makes cardinality recover dimension in Theorem 10.4. Nothing is claimed for infinite-dimensional spaces or for arbitrary categories without further hypotheses.

**Proposition 10.9 (the single test object k² is dense).** Let 𝒟₂′ be the full subcategory on k² alone. Its restricted Yoneda functor N₂′ : FinVect_{F₂} → [𝒟₂′^op, Set] is fully faithful. Hence {k, k²} is not inclusion-minimal: the number of test objects does not separate 𝒟₁ from a dense family; the choice of object does.

*Proof.* Identify Hom(k², V) ≅ V × V, a map g with g(e₁) = v and g(e₂) = w corresponding to (v, w); precomposition with a matrix A ∈ End(k²) = M₂(F₂) acts on the right. Let α : N₂′(V) → N₂′(W) be natural. With E = (e₁ ↦ e₁, e₂ ↦ 0), (v, w) ∘ E = (v, 0), so α(v, 0) = α(v, w) ∘ E = (first coordinate of α(v, w), 0). Hence the first coordinate of α(v, w) depends only on v; call it f(v), so α(v, 0) = (f(v), 0). With the swap S = (e₁ ↦ e₂, e₂ ↦ e₁), (v, w) ∘ S = (w, v), so α(w, v) is α(v, w) with coordinates exchanged, and the second coordinate of α(v, w) is f(w). Thus α(v, w) = (f(v), f(w)). The zero matrix gives α(0, 0) = (0, 0), so f(0) = 0. With A = (e₁ ↦ e₁ + e₂, e₂ ↦ 0), (v, w) ∘ A = (v + w, 0), so (f(v + w), 0) = α(v + w, 0) = (f(v), f(w)) ∘ A = (f(v) + f(w), 0), and f is additive, hence linear. Then α = N₂′(f). Faithfulness: N₂′(f) at (v, 0) returns (f(v), 0), which determines f. ∎

The proof is the standard fact that k is a retract of k² (p₁ ∘ i₁ = id_k), so {k²} and {k, k²} have the same idempotent completion and the same presheaf categories, carried out explicitly. Minimality by number of test objects is therefore 1 for FinVect_{F₂}, attained by k² and not by k.

## 26. New research obligations

10.G (minimal relational signatures). For a declared category 𝒞, characterize test families 𝒟 for which restricted Yoneda reflects isomorphism classes but is not fully faithful, and determine the minimum additional relational structure needed for full faithfulness. Specify the meaning of minimum: number of test objects; number of generating relations; inclusion-minimal test family; minimal presentation; minimal information content. These are not assumed equivalent. Proposition 10.9 settles the number of test objects for FinVect_{F₂} and shows that families with the same idempotent completion are interchangeable, so minimality by inclusion should be stated up to retracts.

10.H (relational operations). Investigate categories of algebraic structures in which the restricted profile remembers underlying elements but not all operations, and determine when adding test objects and naturality constraints reconstructs the forgotten operations. Distinguish recovering objects up to isomorphism, recovering the operations, and recovering all structure-preserving maps.

10.I (higher reconstruction). Replace hom-sets with mapping spaces and determine whether an analogous separation exists between detecting equivalence classes of objects, faithfully retaining mapping-space data, and fully reconstructing higher morphisms and their coherences. Use explicit ∞-categorical definitions; do not transfer the ordinary proof without the required higher-categorical hypotheses.

10.J (universal reconstruction thresholds). For a specified class of categories, determine whether there is a universal characterization of the least relational information sufficient for full faithfulness. A universal construction must be supplied and its universal property proved; no general existence is assumed.

## 27. Outcomes of Laboratory 10 so far

Three distinct outcomes. Full reconstruction: complete representable profiles reconstruct objects and morphisms (Yoneda). Failure of object reconstruction: a generating object can give identical profiles for nonisomorphic groups (Countermodel 10.3). Object reconstruction without morphism reconstruction: a restricted profile can determine every isomorphism class while admitting transformations that represent no morphism (Theorem 10.4), and additional relational constraints restore full faithfulness (Theorem 10.6), already with one test object (Proposition 10.9). The mathematical content is the explicit separation and reconstruction, not historical novelty.

Relations that identify an object need not identify its morphisms. The additional structure required for morphism reconstruction must be established, not assumed.

## 28. Asymmetric relational reconstruction

Investigation of §§29 to 39. Claim types: definition, theorem and proposition proved in full, countermodel, research obligation. No historical novelty is claimed.

## 29. The next distinction

Laboratory 4 states coherent relational asymmetric distinction: distinction without isolation, relation without collapse, asymmetry without dependency reversal, coherence without identity. Laboratory 10 has shown that recovering isomorphism classes is weaker than recovering morphisms (§§17 to 27). The further separation investigated here: recovering morphisms is not automatically recovering a declared dependency relation. Categorical direction and dependency direction are not identified by terminology; a mathematical bridge is required.

## 30. A declared relational model

*Definition 10.10.* A directed relational structure is X = (S, R) with S a set and R ⊆ S × S; write x R y. Its associated thin category C_R has the elements of S as objects and Hom(x, y) = {∗} if x R* y and ∅ otherwise, where R* is the reflexive transitive closure of R; composition comes from transitivity and identities from reflexivity. The construction preserves reachability and need not preserve the edge relation R.

*Definition 10.11.* A strict dependency structure is X = (S, ≺) with ≺ irreflexive and transitive, so x ≺ y implies not y ≺ x. Its thin category has a unique morphism x → y exactly when x = y or x ≺ y; it is skeletal and has no nonidentity isomorphisms. The structure is a strict partial order: one possible rendering of asymmetric dependency, not a definition of the architecture of Laboratory 4.

## 31. The four preservation tests

For a functor F : 𝒞 → 𝒟: O (object distinction), F(A) ≅ F(B) implies A ≅ B; D (direction reflection), if Hom_𝒟(F(A), F(B)) is nonempty then Hom_𝒞(A, B) is nonempty; M (morphism reconstruction), every induced map Hom_𝒞(A, B) → Hom_𝒟(F(A), F(B)) is bijective; C (composition), F(g ∘ f) = F(g) ∘ F(f), which is part of being a functor. M is full faithfulness, and M implies O and D; O does not imply M (Theorem 10.4). The four tests are separate diagnostic questions, not independent axioms.

## 32. Full faithfulness and reconstruction

**Theorem 10.12.** Let F : 𝒞 → 𝒟 be fully faithful. Then (i) F reflects isomorphisms; (ii) F reflects existence and direction of morphisms; (iii) F preserves and reflects the composition structure between morphisms in its image; (iv) F need not preserve an additional dependency relation not included in the categorical structure.

*Proof.* (i) If F(f) is an isomorphism, fullness gives g with F(g) its inverse; then F(g ∘ f) = id and F(f ∘ g) = id, and faithfulness gives g ∘ f = id and f ∘ g = id. (ii) A morphism F(A) → F(B) is F of a morphism A → B by fullness; the converse holds because F maps morphisms to morphisms. (iii) Functoriality preserves composition, and full faithfulness identifies every morphism between represented objects uniquely with its source morphism, so the composition law is recovered. (iv) Equip the objects of any category 𝒞 with two different binary relations ≺ and ≺′ not determined by its morphisms; the identity functor is fully faithful and is the same for both, so full faithfulness alone does not reconstruct the additional relation. ∎

## 33. Reachability is not edge identity

**Countermodel 10.13.** On S = {a, b, c} let R₁ = {(a, b), (b, c)} and R₂ = {(a, b), (b, c), (a, c)}. These are different directed graphs with the same reflexive transitive closure, so C_{R₁} = C_{R₂}. The categorical rendering reconstructs reachability, direction and composition, and not whether the edge a → c was primitive or obtained by composition. Complete categorical reconstruction of reachability does not entail reconstruction of primitive edges. ∎

The same loss occurs in Laboratory 9, §104: the certified set records what is derivable, and the minimal-support labels, not the closure, record which justifications carry it.

## 34. Recovery of asymmetric dependency

**Theorem 10.14.** Let P and Q be strict partial orders regarded as thin categories, and F : P → Q fully faithful. Then x ≺_P y if and only if F(x) ≺_Q F(y), for all x and y, and F is injective on objects.

*Proof.* For distinct x and y, x ≺_P y is equivalent to a morphism x → y, and by full faithfulness to a morphism F(x) → F(y). If F(x) = F(y), morphisms F(x) → F(y) and F(y) → F(x) both exist, fullness gives x → y and y → x, and antisymmetry forces x = y, contrary to distinctness; so F(x) ≠ F(y) and F(x) ≺_Q F(y). Conversely, F(x) ≺_Q F(y) gives a morphism x → y, and x ≠ y since ≺_Q is irreflexive, so x ≺_P y. Finally, F(x) = F(y) gives morphisms in both directions, so x = y. ∎

**Corollary 10.15.** A fully faithful functor between strict partial orders identifies its source with an induced suborder of its target, so the asymmetric dependency relation is exactly reconstructed. This is a theorem about strict partial orders, not a theorem that every dependency in Laboratory 4 is a strict partial order. ∎

## 35. The minimum-structure question

Task A: recover the asymmetric reachability relation; for strict partial orders, full faithfulness suffices. Task B: recover which relations were declared primitive; full faithfulness of the associated thin category does not suffice (Countermodel 10.13). The distinction between a primitive relation and a relation obtained by composition is required, but is not added automatically. For finite partial orders the cover relation is recoverable from the order itself; for arbitrary directed graphs, primitive edges are not in general recoverable from reachability.

## 36. Finite asymmetric reconstruction

**Theorem 10.16.** Let P be a finite strict partial order with cover relation x ⋖ y ⇔ x ≺ y and there is no z with x ≺ z ≺ y. Then (i) the cover relation is determined by the order; (ii) the strict order is the transitive closure of the cover relation; (iii) the cover relation is the unique inclusion-minimal edge relation on P whose transitive closure is the strict order.

*Proof.* (i) The definition depends only on ≺. (ii) If x ≺ y and not x ⋖ y, there is z with x ≺ z ≺ y; since P is finite, repeatedly inserting intermediate elements terminates in a chain x = x₀ ⋖ x₁ ⋖ … ⋖ x_n = y. (iii) Let E be any edge relation whose transitive closure is ≺; every edge of E lies in ≺. If x ⋖ y, an E-path from x to y exists, and a path of length greater than one would contain z with x ≺ z ≺ y, contradicting the cover condition; so (x, y) ∈ E. Every such E contains the cover relation, which generates ≺ by (ii), so it is the least, and hence the unique inclusion-minimal, generating relation. ∎

This is the transitive reduction of a finite acyclic relation (standard). In Countermodel 10.13 it recovers R₁ from the common closure, and no rendering of the closure can say that R₂ declared a → c as well.

## 37. The boundary of minimality

Theorem 10.16 depends on a finiteness condition. In (ℚ, <) the cover relation is empty, since between any two distinct rationals there is a third, while the strict order is not; the order is not the transitive closure of its covers. This is a concrete boundary, not an unresolved ambiguity.

**Proposition 10.17 (locally finite orders).** Theorem 10.16 holds verbatim for every strict partial order in which each interval {z : x ≼ z ≼ y} is finite.

*Proof.* The proof of (ii) inserts intermediate elements only from the interval between x and y, which is finite; (i) and (iii) do not use finiteness. ∎

Local finiteness is sufficient and not necessary: a poset with least element 0, greatest element 1 and infinitely many pairwise incomparable elements a_i, each with 0 ≺ a_i ≺ 1 and nothing else between, has an infinite interval [0, 1], and its covers 0 ⋖ a_i ⋖ 1 still generate the order.

**Proposition 10.18 (cycles collapse distinction).** In the thin category C_R of a directed relational structure, x ≅ y if and only if x and y are mutually reachable. Hence C_R is skeletal if and only if R has no directed cycle through two distinct elements.

*Proof.* In a thin category any morphisms x → y and y → x compose to the unique endomorphisms, which are identities, so they are inverse; and x ≅ y requires morphisms both ways. Mutual reachability of distinct x and y is exactly a directed cycle through them. ∎

So the reachability rendering carries distinction without collapse only for acyclic relations: on each strongly connected component it identifies distinct elements up to isomorphism, which is relation with collapse in the sense of Laboratory 4.

**Countermodel 10.19 (no unique minimal generating relation with cycles).** On S = {a, b, c} the relations R₁ = {(a, b), (b, c), (c, a)} and R₂ = {(a, c), (c, b), (b, a)} are both inclusion-minimal with transitive closure the full relation S × S, and R₁ ≠ R₂.

*Proof.* Each is a directed 3-cycle, whose closure contains every pair. Removing any edge leaves a path whose closure omits the pair from its last to its first vertex, so each is minimal. ∎

Theorem 10.16 (iii) therefore fails without acyclicity: minimal primitive structure is unique for acyclic relations (transitive reduction) and not in general.

## 38. Relation to Laboratory 4

The rendering supports four explicit comparisons. Distinction without isolation: objects may remain distinct while related by nonidentity morphisms. Relation without collapse: the existence of a morphism does not imply isomorphism, and in a thin category collapse occurs exactly on cycles (Proposition 10.18). Asymmetry without reversal: in a strict partial order, full faithfulness reflects the direction of dependency (Theorem 10.14). Coherence without identity: composition is preserved while distinct objects need not be identified. Composition alone does not establish persistence through every correction or transformation. Laboratory 4 requires that distinction, relation and direction survive the declared transformations together; that stronger preservation condition has not been derived.

## 39. Research obligation 10.K: correction-stable relational structure

Let T be a declared class of lawful transformations of relational structures, and for each t : X → X′ specify which distinctions and dependencies must survive. Construct a representation Φ and test whether the required relations commute with transformation, Φ(t(X)) ≅ t′(Φ(X)), where t′ is an explicitly defined transformation on representations and the isomorphism respects the declared relational data. Determine (i) which transformations preserve the asymmetric relation; (ii) which preserve only reachability; (iii) which preserve primitive edges; (iv) which allow reconstruction after correction; (v) which information is necessary and sufficient for that recovery. No universal preservation theorem is asserted. Laboratory 9, §§66 and 104, gives the withdrawal case for justification networks.

Summary of §§28 to 39. Relational identity does not determine every relational responsibility. Full faithfulness recovers categorical morphisms. Asymmetric dependency is recovered when it is faithfully represented in the declared categorical structure. Primitive relations may require additional information. Persistence under correction requires a separate theorem.

## 40. Correction-stable relational reconstruction

Investigation of §§41 to 53. Claim types: definition, theorem and proposition proved in full, countermodel, research obligation. No historical novelty is claimed.

## 41. The correction problem

§§17 to 39 established that object reconstruction is weaker than morphism reconstruction; that morphisms do not determine an additional dependency relation; that reachability need not determine primitive edges; and that acyclicity permits distinctions that cycles collapse up to isomorphism. The remaining question is whether relational reconstruction survives a declared correction. Three responsibilities are kept apart: compatibility with correction, recoverability after correction, and preservation of asymmetric distinction. None is identified with another by definition.

## 42. The formal setting

*Definition 10.20.* Let 𝒞 be a category of source structures, 𝒟 a category of relational renderings, Φ : 𝒞 → 𝒟 a functor, and t : 𝒞 → 𝒞 and s : 𝒟 → 𝒟 correction endofunctors. A correction-compatibility witness is a natural isomorphism η : Φ ∘ t ⇒ s ∘ Φ, so η_X : Φ(tX) ≅ s(ΦX) naturally in X. Compatibility means that rendering after correction agrees, up to the specified natural isomorphism, with correction after rendering. It does not assert reconstruction.

*Definition 10.21.* Φ is object-reconstructing after t if Φ(tX) ≅ Φ(tY) implies tX ≅ tY for all X and Y: reconstruction on the essential image of t.

*Definition 10.22.* Φ is morphism-reconstructing after t if its restriction to the full subcategory of 𝒞 spanned by the objects tX is fully faithful; equivalently, every Hom_𝒞(tX, tY) → Hom_𝒟(Φ(tX), Φ(tY)) is bijective. This is stronger than Definition 10.21. The full subcategory is essential: the definition concerns all morphisms between corrected objects, not only those obtained by applying t to uncorrected morphisms.

## 43. Compatibility and reconstruction are independent

**Theorem 10.23.** Correction compatibility does not imply object reconstruction after correction, and object reconstruction after correction does not imply compatibility with a specified rendering correction.

*Proof.* First: let 𝒞 be discrete on two objects a and b, 𝒟 the terminal category, Φ the unique functor, t = id and s = id. Then Φ ∘ t = s ∘ Φ strictly, but Φ(a) ≅ Φ(b) while a ≇ b. Second: let 𝒞 = 𝒟 be discrete on a and b, Φ = t = id, and s the exchange of a and b. Φ reconstructs all objects and morphisms after correction, but Φ ∘ t = id and s ∘ Φ = s, and a natural isomorphism between them would need a morphism a → b, which does not exist. ∎

## 44. Reconstruction under correction

**Theorem 10.24.** If Φ : 𝒞 → 𝒟 is fully faithful, then for every correction endofunctor t, Φ is morphism-reconstructing, and hence object-reconstructing, after t.

*Proof.* Full faithfulness gives a bijection Hom_𝒞(tX, tY) → Hom_𝒟(Φ(tX), Φ(tY)) for all X and Y, and reflects isomorphisms, so Φ(tX) ≅ Φ(tY) implies tX ≅ tY. ∎

Boundary. Theorem 10.24 does not assert that correction preserves the original distinctions: t may itself identify previously distinct objects. Φ recovers the corrected structure; it does not recover what the correction removed.

## 45. Perfect reconstruction with collapse

**Countermodel 10.25.** Let 𝒞 be the strict partial order a < b < c as a thin category, Φ = id (fully faithful), and t(a) = a, t(b) = a, t(c) = c. This assignment is monotone and defines an endofunctor. The corrected objects are fully recoverable through Φ, but the distinction between a and b has collapsed, t(a) = t(b), and the strict dependency a < b does not survive between their images. Perfect reconstruction after correction does not imply preservation of the original distinction or strict asymmetric dependency. The loss occurs in the correction, not in the rendering. ∎

## 46. Preservation of asymmetry

*Definition 10.26.* For strict partial orders P and Q, a map t : P → Q preserves and reflects strict dependency if x <_P y ⇔ t(x) <_Q t(y) for all x and y. It is an order embedding when it is also injective. Preservation and reflection give distinct images to comparable elements, since x <_P y forces t(x) <_Q t(y) and so t(x) ≠ t(y), but they do not rule out identifying incomparable elements: the constant map from a two-element antichain to a one-element order preserves and reflects strict dependency and is not injective. Injectivity must be imposed separately.

*Definition 10.27.* A correction is distinction-preserving when it is injective on objects in the declared set-based representation; asymmetry-preserving when it preserves and reflects the declared strict dependency relation; fully structure-preserving when it is both.

## 47. Exact asymmetric persistence

**Theorem 10.28.** For strict partial orders P and Q and a map t : P → Q, the following are equivalent: (i) t is an order embedding; (ii) t is injective and x <_P y ⇔ t(x) <_Q t(y) for all x and y; (iii) t induces a fully faithful functor between the associated thin categories.

*Proof.* (i) ⇔ (ii) is the definition. Assume (ii). A morphism x → y exists exactly when x = y or x <_P y, and by injectivity and preservation and reflection this holds exactly when t(x) = t(y) or t(x) <_Q t(y), that is, when a morphism t(x) → t(y) exists; so t is monotone, induces a functor, and since both categories are thin the hom-set maps are bijections. Conversely assume (iii). If t(x) = t(y), morphisms exist in both directions between the images, fullness gives x → y and y → x, and antisymmetry gives x = y; so t is injective. For distinct x and y, a morphism x → y exists exactly when x <_P y, and by full faithfulness exactly when a morphism t(x) → t(y) exists, which by injectivity is t(x) <_Q t(y). ∎

## 48. Correction-stable reconstruction

*Definition 10.29.* Let P be a strict partial order and T a declared family of correction endofunctors on P. A relational rendering Φ : P → 𝒟 is correction-stable relative to T when (A) Φ is fully faithful; (B) every t ∈ T is an order embedding; (C) for every t ∈ T a declared rendering correction s_t exists with a natural isomorphism Φ ∘ t ≅ s_t ∘ Φ. (A) is reconstruction of relational data, (B) preservation of asymmetric distinction by correction, (C) compatibility between source correction and rendered correction; no one substitutes for the other two.

## 49. The correction-stability theorem

**Theorem 10.30.** Under Definition 10.29, for every t ∈ T: (i) distinct source objects remain distinct after correction; (ii) strict dependency is preserved and reflected; (iii) morphisms between corrected objects are reconstructed uniquely through Φ; (iv) correction and rendering commute up to the specified natural isomorphism.

*Proof.* (i) Every t is an order embedding, hence injective. (ii) An order embedding preserves and reflects strict order. (iii) Theorem 10.24. (iv) Condition (C). ∎

This is a sufficient-condition result: its conclusion follows from three independently declared requirements, and it does not establish that they are necessary for every notion of correction-stable reconstruction.

## 50. The limit of correction

Correction may legitimately remove a distinction or dependency; then exact persistence of the original structure is not the right requirement. The weaker problem is whether every distinction and relation that remains can be reconstructed from the corrected structure, which differs from asking whether everything originally present survives. For an arbitrary correction, full faithfulness of Φ recovers the corrected categorical structure and not information discarded by t. Recovery after correction is not recovery of the pre-correction state. This is Laboratory 4, Theorem 18, in the present rendering: completion belongs to the transformation, recoverability to the survivor, and neither entails the other.

## 51. The information-loss boundary

**Proposition 10.31.** For a map of sets t : S → S′, there is r : t(S) → S with r ∘ t = id_S if and only if t is injective.

*Proof.* This is Laboratory 4, Theorem 4.1 (identification), applied to t. If r exists and t(x) = t(y), then x = r(t(x)) = r(t(y)) = y. If t is injective, put r(t(x)) = x. ∎

**Corollary 10.32.** If a correction identifies two distinct source elements, no reconstruction from its corrected value alone distinguishes them; additional information is required. This is an exact impossibility for set-level recovery. It does not prohibit reconstruction of properties constant on the correction fibres (Laboratory 4, Theorem 4.2). ∎

## 52. The structural separation

Five questions are distinguished: (1) does the rendering identify objects up to isomorphism; (2) does it reconstruct morphisms; (3) does it preserve asymmetric dependency; (4) does it commute with correction; (5) does the correction itself retain the information required for subsequent reconstruction. §§17 to 27 resolve explicit instances of 1 and 2, §§28 to 39 of 3, and §§41 to 51 supply formal conditions, countermodels and reconstruction theorems for 4 and 5.

## 53. Remaining research obligations

10.L (minimal correction data). For a specified correction class, characterize the least relational information sufficient to reconstruct all corrected structures, distinguishing reconstruction of the corrected object from recovery of the original.

10.M (primitive-edge persistence). For directed graphs, characterize corrections that preserve primitive edges rather than only reachability, and determine when a corrected graph can be recovered from its thin reachability category. Partial answer:

**Proposition 10.33 (reduced acyclic graphs and edge deletion).** Let R be a relation on a finite set S. (i) R is recovered from its thin reachability category C_R as the cover relation of the strict order R* ∖ {(x, x)} if and only if R is irreflexive, acyclic, and transitively reduced: no edge (x, y) ∈ R is also joined by an R-path of length at least two. (ii) The class of such relations is closed under edge deletion. Hence primitive edges of such a relation are recovered from reachability before and after every edge-deletion correction.

*Proof.* (i) If R is irreflexive and acyclic, its transitive closure R⁺ is a strict partial order equal to R* ∖ {(x, x)}, which C_R determines. Every cover of R⁺ is an edge of R (Theorem 10.16 (iii)). If R is transitively reduced, every edge (x, y) is a cover: a z with x R⁺ z R⁺ y would give an R-path of length at least two from x to y. So R is the cover relation. Conversely, if R equals the cover relation of a strict partial order, it is irreflexive and acyclic, and an edge joined by a longer path would have an intermediate element, contradicting the cover condition. (ii) A subrelation of an acyclic relation is acyclic, and an alternative path in the subrelation is one in R, so transitive reduction is inherited. ∎

Adding edges can break recoverability, as Countermodel 10.13 shows (adding a → c to a → b → c), and cycles break uniqueness of the minimal generating relation (Countermodel 10.19).

10.N (higher correction). Replace categories with ∞-categories and natural isomorphisms with coherent equivalences; specify correction as an ∞-functor or other declared higher transformation; determine which mapping-space equivalences suffice for correction-stable reconstruction.

10.O (universal recovery). Investigate whether correction-stable renderings admit a universal characterization within a specified category of representations, defining its morphisms before asserting initiality, terminality or minimality. No universal construction is assumed to exist.

Summary of §§40 to 53. A rendering can recover a correction without recovering what the correction removed. Compatibility is not recoverability. Recoverability is not persistence. Persistence of asymmetric distinction requires the correction itself to preserve the declared structure.

## 54. Responsibility reconstruction under noninvertible correction

This section connects three strands: minimal responsibility information (Laboratory 9, §104), categorical reconstruction (§§2 to 3, 17 to 27), and noninvertible correction (Laboratory 9, §42; §§41 to 53 here).

*Definition 10.34 (correction category and responsibility profile).* Let N = (V, B, Jst) be a finite monotone justification network (Laboratory 7, Definition 7.5) with withdrawable premises B, and E(S) the certified set when the premises S ⊆ B are active. The correction category 𝒦_B is the poset (2^B, ⊆) as a thin category: a withdrawal moves from S to a subset S′ ⊆ S, and no withdrawal has an inverse except the identity. The responsibility profile of N is the functor E_N : 𝒦_B → Set, S ↦ E(S), with inclusions E(S′) ⊆ E(S) for S′ ⊆ S (Laboratory 9, Proposition 104.2 (i)). For a claim v, its survival functor χ_v is the subfunctor of the terminal functor with χ_v(S) = {∗} exactly when v ∈ E(S). For A ⊆ B, the representable functor y_A = Hom_{𝒦_B}(A, −) is the subfunctor of the terminal functor supported on {S : A ⊆ S}.

**Theorem 10.35 (responsibility reconstruction).** Let N be a finite monotone justification network and v a claim, with minimal supports μ(v) (Laboratory 9, Definition 104.1).

(i) Generation. χ_v = ⋃_{A ∈ μ(v)} y_A as subfunctors of the terminal functor, and μ(v) is the unique irredundant family of representable subfunctors whose union is χ_v.

(ii) Detection. v survives at S if and only if some A ∈ μ(v) has Hom_{𝒦_B}(A, S) ≠ ∅: survival is detected by the test family μ(v), and μ(v) is the unique inclusion-minimal detecting family for χ_v.

(iii) Exact quotient. Networks N and N′ with the same premises and claims are responsibility-equivalent for survival under every withdrawal history if and only if E_N = E_{N′}, if and only if μ_N(v) = μ_{N′}(v) for every claim v.

(iv) Normal form. Each responsibility-equivalence class contains exactly one network whose justifications all have premises only as antecedents and form an irredundant family, namely N_μ with Jst = {(A, v) : A ∈ μ(v)}. The class does not determine the network: networks with different justifications can share N_μ.

(v) Noninvertibility is necessary. Let 𝒦_B^≃ be the groupoid obtained by inverting every withdrawal (reinstatement allowed). A family U ⊆ 2^B underlies a subfunctor of the terminal functor on 𝒦_B^≃ if and only if U = ∅ or U = 2^B. So a survival responsibility that some correction removes and another does not is representable as a functorial invariant only over the noninvertible correction category.

*Proof.* (i) By Laboratory 9, Proposition 104.2, χ_v is supported on the up-closed family U_v = {S : v ∈ E(S)}, and since B is finite every member of U_v contains a minimal member; the minimal members are μ(v). So U_v = ⋃_{A ∈ μ(v)} {S : A ⊆ S}, which is the stated union. If a family of representables y_{A_j} has union χ_v, then each A_j ∈ U_v, and each m ∈ μ(v) lies in some {S : A_j ⊆ S}, so A_j ⊆ m with A_j ∈ U_v, and minimality gives A_j = m. Hence every generating family contains y_m for each m ∈ μ(v), and an irredundant one contains nothing else. (ii) Hom(A, S) ≠ ∅ exactly when A ⊆ S, so the condition restates (i), and by Yoneda Nat(y_A, χ_v) ≅ χ_v(A), so the members of a detecting family are supports; the argument of (i) shows every detecting family contains μ(v), which itself detects. (iii) This is Laboratory 9, Proposition 104.3, with the profile in place of the outcome list: the survival outcomes after all histories are the values of E_N on all S, because every S is reached by the one-step withdrawal of B ∖ S. (iv) In N_μ, E(S) contains the premises in S and exactly the claims v with some A ∈ μ(v) contained in S, so μ_{N_μ} = μ_N; any network of the stated form with the same μ has the same justifications, by irredundancy. For non-uniqueness of N, add to any network a justification whose conclusion is already certified from its antecedents, as in Countermodel 10.13. (v) In a groupoid, a subfunctor of the terminal functor is closed under morphisms in both directions, so it is a union of connected components; 𝒦_B^≃ is connected, since every S is joined to ∅. ∎

Reading. (i) and (ii) are Yoneda applied to the correction category: the minimal responsibility information of Laboratory 9, §104 is exactly the irredundant set of representable generators of the survival functor, the same detection form as Laboratory 9, Proposition 15.9 and Theorem 18.1, but here with a unique minimal detecting family, in contrast to the unbounded detecting families of Laboratory 9, §22. (iii) and (iv) are the responsibility analogue of reachability and transitive reduction (Countermodel 10.13, Theorem 10.16, Proposition 10.33): the profile reconstructs responsibility, and the network is reconstructed only up to its normal form. (v) shows why the full correction category of Laboratory 9, §42, and not its reversible core, carries responsibility: inverting correction collapses every nontrivial survival profile to all or nothing.

Limits. Survival only; adjudication states beyond survival, reinstatement as a separate authorized operation, and non-monotone justifications are not covered. The normal form can be exponentially larger than the network (Laboratory 9, Proposition 104.4). The results are elementary consequences of Yoneda, finiteness and Laboratory 9, §104; no historical novelty is claimed, and the generativity level is not assigned here.

## 55. Correction-observation systems and correction-relative identity

From the cross-laboratory insert of Laboratories 9 and 10 (23 November 2026), split by owner ruling.

*Definition 10.35a (correction-observation system).* (1) A category 𝒞 of certified structures. (2) A declared collection H of authorized correction histories, each an endofunctor t_h : 𝒞 → 𝒞, with an identity history and composition compatible with composition of endofunctors. (3) For each h, a declared outcome map R_h : Ob(𝒞) → O_h into a set of responsibility outcomes. (4) A category 𝒟 of relational representations. (5) A rendering functor Φ : 𝒞 → 𝒟. (6) For each h, where required, a rendering correction s_h : 𝒟 → 𝒟 and a natural isomorphism η_h : Φ ∘ t_h ⇒ s_h ∘ Φ. No outcome map is assumed functorial without further structure, no correction is assumed invertible, and no source distinction is assumed to survive correction.

*Definition 10.36 (responsibility equivalence).* For X, Y ∈ Ob(𝒞), X ∼R Y when R_h(X) = R_h(Y) for every authorized h ∈ H. This is an equivalence relation, the object-level analogue of Laboratory 9, Definition 101.1. It does not assert that X and Y are isomorphic or that their morphisms coincide; it identifies exactly the structures the declared responsibility observations cannot distinguish.

The quotient by ∼R is the coarsest sufficient representation of the outcomes (Laboratory 9, Theorem 101.2 and the remark after it); it is a set-level quotient and does not inherit a category structure.


## 56. The morphism obstruction and the two-layer refinement

Ob(𝒞)/∼R retains exactly the declared correction-outcome information. It need not retain morphisms between certified structures, composition of authorized transformations, independent certificate identities, primitive dependency records, restriction maps, global compatibility conditions, or the difference between correction and equivalence. An object-level minimal quotient is not automatically a minimal categorical representation.

**Countermodel 10.37.** Let 𝒞 have objects a and b and one nonidentity morphism f : a → b, with every responsibility observation constant. Then a ∼R b and the quotient has one element, while 𝒞 carries a noninvertible directed relation between distinct objects. The discrete category on {a, b} has the same constant observations and a different morphism structure. Identical correction-outcome quotients arise from categorically different systems. ∎

The next representation keeps two layers. Layer I, outcome information: X ↦ (R_h(X))_{h ∈ H}, which determines correction-relative responsibility equivalence. Layer II, transformation information: Hom_𝒞(X, Y) with composition and any dependency labels not determined by the hom-sets. A fully faithful Φ reconstructs the categorical part of Layer II, not external dependency labels; if those matter they are encoded as structure and their preservation is proved separately. This is the bridge from Laboratory 9's responsibility records to Laboratory 10's full-faithfulness criterion.

Laboratory 10's order-embedding criterion guarantees persistence of every original strict dependency (Theorem 10.28). Laboratory 9 admits corrections that withdraw dependencies and invalidate certificates, which may legitimately destroy original distinctions. Requiring every correction to be an order embedding is therefore too strong for the general certificate system. Exact persistence (every declared original distinction survives) is distinguished from correction-relative recovery (every distinction and dependency remaining in the corrected structure is recoverable, whether or not the original is). The second is the general target for noninvertible certificate correction. Theorem 10.35 (v) gives its sharpest form for survival: responsibility that varies with correction is functorial only over the noninvertible correction category.

## 57. Categories of justification networks

Use Laboratory 9's finite monotone justification networks. For a claim v, μ(v) is its antichain of minimal supports, and v survives a withdrawal set W if and only if some A ∈ μ(v) has A ∩ W = ∅ (Laboratory 9, Proposition 104.2). The test: define a category whose objects are justification networks and whose morphisms are specified responsibility-preserving transformations, and ask (1) whether the minimal-support representation extends to a functor; (2) whether it is faithful; (3) whether it is full; (4) which transformations preserve the support antichains; (5) which preserve only survival outcomes; (6) whether two networks can have identical minimal-support data but different authorized transformation structures; (7) what additional information, if any, makes the representation fully faithful.

Fix finite sets B of premises and V ⊇ B of claims, and let Net_B be the finite monotone justification networks with these premises and claims. Let 𝒜_B be the set of families α = (α(v))_{v ∈ V} of antichains of subsets of B with α(b) = {{b}} for b ∈ B, ordered by α ≤ α′ when, for every v, each A ∈ α(v) contains some A′ ∈ α′(v); this is a poset, regarded as a thin category. Let M(N) = μ_N.

*Definition 10.38 (two morphism classes).* Net_B^≤ (outcome morphisms): a unique morphism N → N′ exactly when E_N(S) ⊆ E_{N′}(S) for every S ⊆ B, that is, N′ certifies at least what N certifies under every correction. Net_B^⊆ (structural morphisms): a unique morphism N → N′ exactly when Jst_N ⊆ Jst_{N′}.

**Proposition 10.39 (outcome morphisms: the minimal supports are complete).** M : Net_B^≤ → 𝒜_B is a functor and an equivalence of categories. Isomorphism in Net_B^≤ is responsibility equivalence for survival (Theorem 10.35 (iii)).

*Proof.* E_N(S) ⊆ E_{N′}(S) for all S says that for every v the family U_v = {S : v ∈ E_N(S)} is contained in U′_v. By Theorem 10.35 (i), U_v = ⋃_{A ∈ μ_N(v)} {S : A ⊆ S}, so the inclusion holds exactly when every A ∈ μ_N(v) lies in U′_v, that is, contains some A′ ∈ μ_{N′}(v). Hence N → N′ exists exactly when M(N) ≤ M(N′): M is a functor, full and faithful because both categories are thin. Every α ∈ 𝒜_B is M of the normal form N_α with justifications (A, v) for A ∈ α(v) and v ∉ B, since in N_α the claim v is certified at S exactly when some A ∈ α(v) is contained in S; and μ(b) = {{b}} for every premise b in every network. So M is essentially surjective, and an equivalence. ∎

**Proposition 10.40 (structural morphisms: the minimal supports are not complete).** The composite M : Net_B^⊆ → 𝒜_B is a functor and faithful, but, when B has at least two elements and some claim lies outside B, it is not full and does not reflect isomorphism classes. A functor out of Net_B^⊆ that reflects isomorphism classes determines the justification set.

*Proof.* Jst_N ⊆ Jst_{N′} gives E_N(S) ⊆ E_{N′}(S) for all S, since E_{N′}(S) contains S and is closed under the justifications of N; so M is a functor, faithful because Net_B^⊆ is thin. Let v ∉ B, b ∈ B and N₁ with the single justification ({b}, v); let N₂ add the justification ({b, b′}, v) for another premise b′ (B having at least two elements). Then μ_{N₁}(v) = μ_{N₂}(v) = {{b}}, so M(N₁) = M(N₂), but there is no morphism N₂ → N₁, since Jst_{N₂} ⊄ Jst_{N₁}. So M is not full, and N₁ ≇ N₂ while their images are isomorphic. Finally, isomorphism in Net_B^⊆ is equality of justification sets, so a functor reflecting isomorphism classes separates any two different justification sets. ∎

Answers to the seven questions, for these two declared morphism classes. (1) Yes, in both. (2) Yes, in both, because both categories are thin. (3) Full for outcome morphisms; not full for structural morphisms. (4) The isomorphisms of Net_B^≤ are exactly the transformations preserving the support antichains. (5) Outcome morphisms preserve survival outcomes in the monotone sense, and preserve them exactly when invertible. (6) Yes: N₁ and N₂ of Proposition 10.40 have identical minimal supports and different structural morphisms. (7) For outcome morphisms nothing is needed: the minimal supports already give an equivalence. For structural morphisms nothing less than the justification set reflects isomorphism classes, so no compression of the network is fully faithful there. Which answer holds depends entirely on which transformations are declared responsibility-preserving: the same invariant is complete for one declared category and not even object-complete for the other, the network analogue of Theorem 10.4 against Countermodel 10.3.

## 59. The certified ledger reconstruction theorem: governing question

From the owner's proposed insert for Laboratories 1 × 4 × 7 × 9 × 10 (23 November 2026), placed here under the split ruling because its object is a declared morphism class and its question is reconstruction; Laboratory 0, §18 item 11 points here. The engine of Laboratory 0 distinguishes candidate exclusion, representation transport, certificate validity, dependency exposure, established failure, publication barriers, conflict adjudication, verdict release and transactional correction. Laboratory 9 proves that global obstruction verdicts do not in general reconstruct certificate responsibility; this laboratory proves that reconstruction depends on the declared morphism class. The question: can the lawful transformations of a certificate ledger themselves be reconstructed from relational data? The object is not a set of surviving certificates but a ledger with its authorized transformation structure.

## 60. Finite ledger configurations

Fix a finite universe of source propositions, certificate identities, dependency identities, rendering and bridge identities, checker-evidence records, source-scope atoms, conflict identities, failure-certificate identities and transaction identities, with a finite certified scope algebra having effective intersection, difference, emptiness and coverage tests on the relevant regions. A ledger configuration is a typed tuple L = (C, D, S, E, A, H, F, P, V): certificate and proof-path records; necessary-dependency relations; scope-indexed evidence states; conflict and exposure records; adjudication states and events; active holds and their witnesses; admitted failures and intake records; publication barriers and effective publication conditions; transaction and provenance records. L is well-formed when the applicable invariants of Laboratory 0 hold. Well-formedness does not make every recorded claim true; it means the records satisfy the declared certificate and governance conditions.

## 61. Authorized elementary events

A typed transition relation L --(a, w)--> L′ has an event type a and an authorization witness w. Event types include: INTAKE (admit an independently checked failure and atomically install publication barriers); CORRECT (commit a validated correction transaction); ABORT (abort staged correction while retaining durable intake and applicable barriers); HOLD (apply an authorized scoped adjudication hold); DISCHARGE (discharge a conflict on a certified region with sufficient independent failure evidence); RELEASE (release a verdict only after its obligations are cleared); REINSTATE (re-establish currently admissible evidence through fresh verification). Each has its own authorization predicate Auth_a(L, w, L′), and a transition is admitted only when it is established. The event types are not interchangeable: intake ≠ invalidation; hold ≠ established failure; discharge ≠ release; release ≠ certification; abort ≠ rollback of intake; committed state ≠ current publication authority.

## 62. The transaction graph

G is the directed multigraph whose vertices are well-formed configurations and whose edges e : L → L′ are authorized elementary events, each with its event identity and witness. Different event identities are different edges even with the same source and target, because different corrections can produce identical final configurations. G may contain loops and opposing edges; no monotonicity is imposed on all transitions.

## 63. The certified path category

*Definition 63.1.* Path(G) is the free category on G: objects are well-formed configurations, morphisms are finite composable paths of authorized events, identities are empty paths, and composition is concatenation. The empty path is not identified with a nonempty correction cycle, and distinct event histories are distinct morphisms.

**Theorem 63.2 (existence).** Path(G) is a category.

*Proof.* Every edge has a source and target, concatenation of composable paths is associative, and the empty path is a two-sided identity: the defining properties of the free category on a graph. ∎

A morphism records an authorized sequence of transformations, each with its witness. It does not mean that the final configuration certifies every claim certified along the path.

## 64. State reconstruction is insufficient

**Countermodel 64.1 (same endpoints, different transactions).** Let e, f : L₀ → L₁ be independently authorized events with distinct transaction identities. Observation of endpoints records only (L₀, L₁) and identifies e and f, while e ≠ f in Path(G). A representation whose morphism observations depend only on source and target is not faithful here: even perfect reconstruction of both endpoint states need not reconstruct the morphism between them. ∎

## 65. The complete relational representation

Let 𝒞 = Path(G) and Y : 𝒞 → [𝒞^op, Set], Y(L) = Hom_𝒞(−, L), with Y(f) postcomposition: Y(f)_T(g) = f ∘ g.

**Theorem 65.1 (full reconstruction).** Y is fully faithful: Hom_𝒞(L, L′) ≅ Nat(Y(L), Y(L′)).

*Proof.* For natural η : Y(L) → Y(L′), put f = η_L(id_L); naturality gives η_T(g) = η_T(id_L ∘ g) = f ∘ g for every g : T → L, so η is determined by f, and every f defines such an η by postcomposition. The constructions are inverse and respect identities and composition. ∎

The complete profile reconstructs ledger objects up to isomorphism, authorized transaction morphisms, distinct parallel transactions, composition of corrections, and noninvertible transformations; no inverse to a destructive correction is introduced.

## 66. What the theorem does not solve

Theorem 65.1 is a standard application of Yoneda and exact. It is not an economical representation theorem: the full test category is the whole transaction category, so no compression is shown, and it does not prove that an implementation constructs every authorized edge correctly. Those are separate obligations.

## 67. Restricted test families

For a full subcategory 𝒟 of chosen test configurations, R_𝒟 : 𝒞 → [𝒟^op, Set], R_𝒟(L)(T) = Hom_𝒞(T, L), R_𝒟(f)_T(g) = f ∘ g. The aim is a 𝒟 smaller than 𝒞 that keeps the morphisms required by the ledger's declared responsibilities.

## 68. The exact reconstruction criterion

**Theorem 68.1 (restricted full-faithfulness criterion).** R_𝒟 is fully faithful if and only if every canonical map Hom_𝒞(L, L′) → Nat(R_𝒟(L), R_𝒟(L′)) is bijective; equivalently: faithfulness (detection), for distinct f, g : L → L′ there are T ∈ 𝒟 and h : T → L with f ∘ h ≠ g ∘ h; and fullness (realization), every natural transformation R_𝒟(L) → R_𝒟(L′) is induced by an authorized transaction L → L′.

*Proof.* Two induced transformations differ exactly when some component differs on some h : T → L, so the first condition is injectivity of the canonical map; the second is surjectivity; full faithfulness is bijectivity for every pair. ∎

Any proposed economical representation therefore carries two separate obligations, detection and realization, and the first alone is insufficient.

## 69. Finite probes, and what they give in a free category

**Theorem 69.1 (finite probe sufficiency).** If 𝒞 has finitely many objects and 𝒟 is the full subcategory on one representative of each isomorphism class, R_𝒟 is fully faithful.

*Proof.* The inclusion 𝒟 → 𝒞 is an equivalence, restriction along an equivalence induces an equivalence of presheaf categories, and R_𝒟 is the full Yoneda embedding followed by that restriction. ∎

**Proposition 69.2 (no reduction in the path category).** In Path(G) the only isomorphisms are identities, so every isomorphism class is a singleton and Theorem 69.1 gives 𝒟 = 𝒞.

*Proof.* Path length is additive under composition, so if p ∘ q is an empty path, both p and q are empty. ∎

Theorem 69.1 is therefore vacuous for the free path category; reduction needs either a quotient (§74) or a test family that is not a skeleton.

**Proposition 69.3 (detection is cheap in a free category).** R_𝒟 is faithful on Path(G) if and only if every configuration L that is the source of two distinct parallel paths receives a path from some object of 𝒟.

*Proof.* Paths are right-cancellable under concatenation: f ∘ h = g ∘ h implies f = g. So if some h : T → L with T ∈ 𝒟 exists, distinct f and g are separated by it. If no object of 𝒟 maps to L, R_𝒟(L) is empty and all parallel pairs out of L are identified. ∎

**Countermodel 69.4 (detection without realization).** Let G have two configurations T and L and one edge a : T → L, and 𝒟 = {T}. R_𝒟 is faithful by Proposition 69.3, since L is the source of no parallel pair. But R_𝒟(L)(T) = {a} and R_𝒟(T)(T) = {id_T}, and the map a ↦ id_T is a natural transformation R_𝒟(L) → R_𝒟(T), naturality being vacuous because End(T) = {id_T}; while Hom(L, T) = ∅. So R_𝒟 is not full. ∎

In the free path category a single source configuration from which every configuration is reachable already detects every transaction, so the whole difficulty of an economical ledger representation is realization, as Theorem 68.1 warns.

## 70. Operational test families

A candidate operational test family should distinguish at least: certificate identities; independent proof paths; necessary-dependency incidence; scoped certificate coverage; rendering and transport bridges; checker and validation evidence; conflict participation; dependency exposure and relevance; failure intake and publication barriers; adjudication and release; transaction identities and authorization witnesses; composition of authorized transformations. These are proposed responsibilities of the test objects. Listing them does not prove that the subcategory is dense or that restricted Yoneda is fully faithful; Theorem 68.1 is the test.

## 71. Publication authority

For a configuration L and a certified source-scope atom s, Pub(L, s) records the effective publication condition, not only the committed evidence status: surviving admissible certificate coverage, applicable holds, outstanding failure barriers, and scope and transport obligations. Two configurations can have identical committed evidence and differ in Pub because one has a durable unresolved failure intake.

**Theorem 71.1 (publication observation necessity).** If Pub must be recovered from a representation R by a well-defined decoding map, then Pub(L, s) ≠ Pub(L′, s) for some s implies R(L) ≠ R(L′).

*Proof.* If R(L) = R(L′), a deterministic decoding map assigns them the same publication observation. ∎

An elementary information bound (Laboratory 4, Theorem 4.2): committed evidence alone is not a sufficient publication representation.

## 72. Correction and reinstatement

The transaction category admits nonmonotone changes, such as L₀ --INTAKE--> L₁ --CORRECT--> L₂ --REINSTATE--> L₃, whose arrows need not be inclusions of positive certificate-state atoms (compare §§132 to 139 of Laboratory 9), and which remain composable in Path(G). The sequence L₀ --INTAKE--> L₁ --ABORT--> L₄ may leave committed evidence unchanged while retaining the failure barrier. A representation must not identify it with a successful correction because both retain some common certificates. In the free path category different sequences remain distinct unless an equivalence is explicitly imposed.

## 73. The quotient problem

The free path category may keep more history distinctions than the intended responsibility requires; two independent, noninterfering corrections might commute operationally. Whether f ∘ g = g ∘ f is an authorized identification depends on the declared transaction semantics and witnesses, and cannot be inferred from equal final states. A proposed equivalence ≈ on paths defines a quotient category 𝒞/≈ only if it is a congruence: equivalent paths share source and target, and equivalence is preserved by composition on either side. The quotient must also preserve every declared responsibility observation; this is where minimum sufficient reconstruction (G0′, Laboratory 0 §12) enters.

## 74. The minimality boundary, and existence of the coarsest congruence

A fully faithful representation preserves the complete declared morphism structure; a representation may instead be sufficient for a smaller observation language. Global obstruction may identify many certificate configurations; certificate survival distinguishes more; publication authority distinguishes configurations with identical surviving evidence and different barriers; transaction responsibility distinguishes authorized paths with identical endpoints. These languages define different equivalence relations, and no representation is minimal without declaring which distinctions must remain observable. The target: find the coarsest congruence compatible with all authorized responsibility observations, and determine whether the quotient admits an economical fully faithful relational representation.

**Proposition 74.1 (the coarsest admissible congruence exists).** Let an observation language be given by an equivalence relation E on parallel morphisms of a category 𝒞 (f E g only if f and g share source and target), for instance the intersection of the kernels of the declared responsibility observations. Define f ≈_E g when a ∘ f ∘ b E a ∘ g ∘ b for all morphisms a and b composable with f and g. Then ≈_E is a congruence contained in E, and every congruence contained in E is contained in ≈_E. If every observation is a functor, ≈_E is E itself.

*Proof.* ≈_E is an equivalence relation on parallel morphisms because E is. It is preserved by composition: if f ≈_E g, then for c composable, a ∘ (c ∘ f) ∘ b = (a ∘ c) ∘ f ∘ b, so c ∘ f ≈_E c ∘ g, and likewise on the right. Taking a and b identities gives ≈_E ⊆ E. If ∼ is a congruence contained in E and f ∼ g, then a ∘ f ∘ b ∼ a ∘ g ∘ b for all a and b, hence a ∘ f ∘ b E a ∘ g ∘ b, so f ≈_E g. For functors F_i, the intersection of their kernels is already preserved by composition, since F_i(a ∘ f ∘ b) = F_i(a) ∘ F_i(f) ∘ F_i(b). ∎

So the largest admissible congruence always exists once the observation language is declared; what remains open is computing it for the actual ledger semantics and finding an economical fully faithful representation of 𝒞/≈_E.

## 75. Relation to Laboratory 9

Laboratory 9 constructs minimal supports → certified edge sets → global obstruction → minimal obstruction frontier, and shows that global verdicts do not in general reconstruct how responsibility is distributed across proof relations. The ledger construction retains the transaction morphisms those verdict representations discard. It does not claim that the engine's source conflicts are cohomological obstructions: a bridge constructing transition cocycles from actual certificate comparison morphisms, and establishing what their nonvanishing excludes, remains open.

## 76. Relation to §57

§57 distinguishes outcome morphisms and structural justification morphisms. The ledger category adds a third declared class, certified transaction morphisms, which keep their authorization witnesses as part of the event identity and keep composition as an explicit sequence of authorized events. Full Yoneda reconstructs this category; a restricted representation needs the detection and realization conditions of Theorem 68.1. The question is no longer whether relations determine objects, but whether selected relations determine every authorized transformation between them.

## 77. Status and result of §§59 to 76

Proved: Path(G) is a category (Theorem 63.2); distinct authorized paths are distinct morphisms; full Yoneda is fully faithful (Theorem 65.1); endpoint-only observation can fail to distinguish transactions (Countermodel 64.1); restricted full faithfulness has an exact detection-and-realization criterion (Theorem 68.1); one representative per isomorphism class suffices (Theorem 69.1), which in Path(G) is no reduction (Proposition 69.2); detection in Path(G) is reachability from the test family (Proposition 69.3) and does not give realization (Countermodel 69.4); publication distinctions must be retained by any representation required to decode publication (Theorem 71.1); the coarsest admissible congruence exists for any declared observation language (Proposition 74.1). Not proved: that the Laboratory 0 ledger contract has been implemented and verified; that the proposed operational test family is fully faithful or cardinality-minimal; the computation of the coarsest responsibility-preserving congruence for the actual semantics; that actual certificate comparison morphisms generate a nontrivial cohomological obstruction, or that such an obstruction proves source-level exclusion.

Programme summary (owner, 23 November 2026). Existence: full relational reconstruction is available through Yoneda. Information loss: incomplete observations identify distinct responsibilities. Correction: authorized transformations must be represented, not inferred from endpoints. Minimality: the remaining challenge is to find an economical test family for the actual certified transaction category. Minimality has two steps: fix the observation language, so that the coarsest admissible congruence exists (Proposition 74.1); then find an economical fully faithful test family for the quotient, where realization, not detection, is the difficulty (Proposition 69.3, Countermodel 69.4). §79 computes both for a small declared ledger.

Result. The proof-responsible discovery engine admits a category of certified transaction histories, whose complete Yoneda representation is fully faithful. State-only observation does not in general reconstruct transaction responsibility. An economical representation needs both detection of distinct authorized morphisms and realization of every natural transformation as an authorized morphism; in the free path category detection is reachability and realization is the whole problem. The coarsest admissible congruence exists once the observation language is declared; the remaining problem is the smallest responsibility-sufficient relational test family for the actual ledger semantics.

## 79. A computed small ledger

This section carries out the test proposed after §77: a small declared ledger, its coarsest responsibility quotient, and its minimal economical test families. Scripts and outputs: ledger.py, ledger_output.txt, ledger_trace.py, ledger_trace_output.txt (23 November 2026).

*Definition 79.1 (the declared ledger).* Two certificates c₀ and c₁ independently support one proposition φ. Each certificate has the lifecycle A (admitted) → P (failure intake, barrier installed) by INTAKE; P → B (correction aborted, intake and barrier retained) by ABORT; P → W and B → W (withdrawn) by CORRECT; W → R (reinstated by fresh verification, no further intake) by REINSTATE. Events are indexed by certificate, and an event on c_i is enabled exactly when c_i is in its source state. A full configuration is (σ₀, σ₁, log) with an append-only log of events, starting at (A, A, ∅). The declared observation language: committed evidence Comm_i = [σ_i ∈ {A, P, B, R}]; publication Pub(φ) = 1 exactly when no certificate is in P or B (fail-closed barrier) and some certificate is in A or R; and both are observed after every authorized future history.

**Proposition 79.2 (the computation).** (i) There are 507 full configurations and 506 elementary events, with at most one event between any ordered pair of configurations, so endpoints determine the transaction. (ii) The coarsest responsibility quotient (Laboratory 9, Theorem 101.2, computed as the coarsest bisimulation: same observation, same enabled events, equivalent successors) has 25 classes, and each class is exactly one abstract state (σ₀, σ₁); the log is erased. (iii) The path category of the 25-state quotient graph (50 edges) has 1595 morphisms; its minimal dense test family has 24 objects, unique, omitting only (R, R). (iv) Identifying paths with the same event sequence on each certificate, which is a functorial observation and so its own coarsest congruence (Proposition 74.1), gives a category isomorphic to the product of the two per-certificate path categories, with 361 morphisms; its minimal dense test family has 9 objects, unique: the states in which at least one certificate is still A.

*Proof.* (i), (ii) and the counts in (iii) and (iv) are exhaustive computations in the scripts. For (iii), full faithfulness on a free category is checked by the exact criterion of Proposition 79.3. For (iv), the projection to per-certificate event sequences is a functor; it is bijective on hom-sets because an event on c_i is enabled exactly when c_i is in its source state, so any pair of per-certificate paths can be interleaved; and full faithfulness of each candidate family was checked by counting natural transformations by backtracking and testing detection separately (bijectivity on finite hom-sets). Minimum size and uniqueness in (iii) and (iv) follow by exhaustive search over the individually removable objects. ∎

**Proposition 79.3 (full faithfulness on a free category).** Let 𝒞 = Path(G) for a graph G and 𝒟 a full subcategory. For L ∉ 𝒟, let F(L) be the D-free tails into L: nonempty paths k : s(k) → L with s(k) ∈ 𝒟 and no later vertex in 𝒟. Then R_𝒟(L) ≅ ∐_{k ∈ F(L)} Hom_𝒟(−, s(k)), and R_𝒟 is fully faithful if and only if, for every L ∉ 𝒟 and every L′, the map Hom(L, L′) → ∏_{k ∈ F(L)} Hom(s(k), L′), f ↦ (f ∘ k)_k, is bijective.

*Proof.* Every path g : T → L with T ∈ 𝒟 factors uniquely as g = k ∘ g′ at its last vertex in 𝒟, with k ∈ F(L) and g′ ∈ Hom_𝒟(T, s(k)), and precomposition acts on g′; this is the coproduct decomposition. By Yoneda, Nat(R_𝒟(L), R_𝒟(L′)) ≅ ∏_k R_𝒟(L′)(s(k)) = ∏_k Hom(s(k), L′), and the canonical map from Hom(L, L′) is f ↦ (f ∘ k)_k. For L ∈ 𝒟, R_𝒟(L) is representable on 𝒟 and the map is bijective by Yoneda. ∎

When |F(L)| = 1 with tail k from T₀, the tuple with component id_{T₀} at L′ = T₀ is not of the form f ∘ k, since k is nonempty: a configuration entered from the test family along a single tail cannot be omitted. A configuration can be omitted when it is the colimit of its tails, as (R, R) is, entered by the two final reinstatements from (W, R) and (R, W). This is the free-category counterpart of join-irreducibility (Laboratory 9, Theorem 140.1).

Reading.

- Provenance in the configuration. With an append-only log, Countermodel 64.1 cannot occur: endpoints determine the transaction. Parallel distinct transactions arise only when the observed configuration omits provenance. "Authorized transformations must be represented" is satisfied either by retaining the log in the state or by retaining the path in the morphism.
- G0′ in a finite case. The declared future-outcome language erases the log entirely: a certificate withdrawn after an aborted correction (P → B → W) and one withdrawn directly (P → W) are the same state in the quotient. If an adjudication must know that an abort occurred, that distinction must be declared in the observation language; the quotient keeps exactly what is declared and nothing else.
- Economy depends on the declared morphism identification. With every history kept (free path category) only one of 25 configurations can be omitted from the tests; once independent corrections are declared to commute, 9 configurations suffice, those in which some certificate is still untouched.

## 80. Structural minimality for the two-certificate ledger: the certificate category

From the owner's proposed insert following §79 (23 November 2026). It proves the thresholds 24 and 9 of Proposition 79.2 structurally, without the exhaustive search.

Let K be the free category on the acyclic graph with generating arrows a : A → P, b : P → B, c : P → W, d : B → W, e : W → R. There are two distinct paths P → W, c and d ∘ b, and no relation identifies them. Every nonidentity morphism strictly advances along the lifecycle, so (i) K has no nonidentity endomorphisms; (ii) no nonidentity isomorphisms; (iii) every morphism is left- and right-cancellable where composition is defined; (iv) A reaches every object; (v) R is terminal in the underlying reachability order, although K is not thin. The hom-sets: Hom(A, A) = Hom(A, P) = Hom(A, B) = 1, Hom(A, W) = Hom(A, R) = 2; Hom(P, P) = Hom(P, B) = 1, Hom(P, W) = Hom(P, R) = 2; Hom(B, B) = Hom(B, W) = Hom(B, R) = 1; Hom(W, W) = Hom(W, R) = 1; Hom(R, R) = 1; all others empty. K has 19 morphisms.

## 81. The two ledger categories

On the same 25 objects: F = Path(G), the free category on the Cartesian product of the two lifecycle graphs, each elementary event a separate arrow; and Q = K × K. In F interleavings are distinct paths; in Q two histories are identified when their projections onto the certificates agree. The canonical functor q : F → Q is the identity on objects, sends an interleaved history to its pair of component histories, is surjective on each hom-set, and is not faithful: commuting events on different certificates become equal. |Mor(Q)| = 19² = 361 and |Mor(F)| = 1,595 (§79).

## 82. A one-certificate lemma

**Lemma 82.1.** The only dense full subcategory of K is K itself.

*Proof.* Let 𝒟 be a full subcategory with fully faithful restricted Yoneda functor; each object is shown to lie in 𝒟, in order, using Proposition 79.3. A: if A is omitted, no test object maps to A, its restricted representable is empty and admits exactly one natural transformation to that of W, while Hom_K(A, W) has two elements; so restricted Yoneda is not full. P: the only nonidentity path entering P is a, so with A present, omitting P gives a single tail a from A, and at target A the tuple (id_A) is not of the form f ∘ a, while Hom_K(P, A) = ∅. B: with P present, the single tail b gives the same failure at target P. W: with P and B present, the tails are c and d, and natural transformations from the restricted profile of W to that of R correspond to pairs in Hom_K(P, R) × Hom_K(B, R), of which there are 2 × 1 = 2, while Hom_K(W, R) = {e} has one element; the canonical map is not surjective. R: with W present, the single tail e gives the failure at target W. K is dense in itself by Yoneda. ∎

Checked independently by exhaustive search over all proper full subcategories (k_check.py).

## 83. Minimality in the product category

D_axes = {(A, x) : x ∈ Ob(K)} ∪ {(x, A) : x ∈ Ob(K)} has 5 + 5 − 1 = 9 objects.

**Theorem 83.1.** The full subcategory of Q = K × K on D_axes is dense.

*Proof.* Let X = (x, y), Y = (x′, y′) and η a natural transformation from Hom_Q(−, X)|_{D_axes} to Hom_Q(−, Y)|_{D_axes}. For u : A → x, the morphism (u, id_y) : (A, y) → (x, y) is sent to a pair (a_u, b_u) with a_u : A → x′ and b_u : y → y′; for v : A → y, (id_x, v) : (x, A) → (x, y) is sent to (c_v, d_v) with c_v : x → x′ and d_v : A → y′. The morphism (u, v) : (A, A) → (x, y) factors as (u, id_y) ∘ (id_A, v) and as (id_x, v) ∘ (u, id_A), so naturality gives (a_u, b_u ∘ v) = (c_v ∘ u, d_v): a_u = c_v ∘ u and b_u ∘ v = d_v for all u and v. Fixing u, c_v ∘ u = c_{v′} ∘ u for all v and v′, and cancellation gives a single f : x → x′ with c_v = f; fixing v, likewise a single g : y → y′ with b_u = g. So a_u = f ∘ u and d_v = g ∘ v. Every morphism (s, w) : (A, z) → (x, y) factors as (s, id_y) ∘ (id_A, w) with (id_A, w) a morphism of D_axes, and symmetrically on the other axis, so naturality determines η on every component, and η is induced by (f, g). Faithfulness: if f ≠ f′, precomposition with a path A → x separates them by cancellation, using (A, y); if g ≠ g′, symmetrically with (x, A). ∎

## 84. Necessity of the nine axis objects

**Theorem 84.1.** Every dense full subcategory of Q contains D_axes.

*Proof.* Let 𝒟 be dense. A morphism (u, v) : (z, w) → (A, x) needs a morphism z → A, so z = A: only first-axis objects map to first-axis objects, and Hom_Q((A, z), (A, x)) ≅ Hom_K(z, x). For first-axis X and Y, the restricted profiles vanish at every test object off the first axis, so the naturality constraints off that axis are vacuous and Nat_Q(R_𝒟(X), R_𝒟(Y)) ≅ Nat_K(R_{𝒟₁}(x), R_{𝒟₁}(y)), with 𝒟₁ = {z : (A, z) ∈ 𝒟}. Full faithfulness of R_𝒟 on first-axis pairs is therefore full faithfulness of R_{𝒟₁} in K, and Lemma 82.1 gives 𝒟₁ = Ob(K). The second axis is symmetric. ∎

**Corollary 84.2.** The minimum dense test family in Q has exactly nine objects, and it is unique: D_axes is dense (Theorem 83.1) and contained in every dense family (Theorem 84.1). ∎

## 85. The free-history category

Let F be the free path category on the 25-state product graph; each edge advances one certificate by one event, the graph is finite and acyclic, and every nonidentity path strictly advances in the product reachability order. Let T = (R, R).

**Theorem 85.1.** The full subcategory on all objects except T is dense in F.

*Proof.* For L ≠ T the restricted representable is representable on 𝒟, so only the source T needs checking. T has exactly two incoming edges, k₁ : (W, R) → T and k₂ : (R, W) → T, which are its D-free tails, and no outgoing nonidentity paths. For L ≠ T, Hom_F(T, L) = ∅, and no L ≠ T is reachable from both (W, R) and (R, W), so Hom_F((W, R), L) × Hom_F((R, W), L) = ∅. For L = T both factors have one element and Hom_F(T, T) = {id_T}. The canonical map is bijective in every case, and Proposition 79.3 gives full faithfulness. ∎

## 86. Why no other state can be omitted

**Theorem 86.1.** Every dense full subcategory of F contains every object other than T = (R, R).

*Proof.* Suppose 𝒟 is dense and omits some object other than T, and let L be such an omitted object, minimal in the product reachability order among omitted objects other than T. T has no successors, so every proper predecessor of L lies in 𝒟, and the D-free tails into L are its incoming edges.

Case I, L = (A, A): no nonidentity path enters L, its restricted representable is empty, and there are two distinct paths (A, A) → (W, A), through the two routes P → W of the first certificate; only one natural transformation leaves the empty presheaf.

Case II, a single incoming edge k : U → L: at target U the criterion requires Hom_F(L, U) → Hom_F(U, U) to be bijective; the source is empty by acyclicity and the target contains id_U.

Case III, several incoming edges and an outgoing edge. III(a): if L has an incoming edge k : U → L on certificate i and an outgoing edge on certificate j ≠ i to L′, the j-event is enabled at U, since an event on i does not change the state of j, so there is a second route U → L′ performing the j-event first; it begins with a different edge from k. Assign this route to the tail k and the routes through L to the other tails: the tuple is not of the form (f ∘ k_r)_r, since every f ∘ k begins with k. III(b): otherwise all incoming and outgoing edges of L are on one certificate; several incoming edges on one certificate occur only at W, through P → W and B → W, and the outgoing edge is W → R. With L′ obtained by advancing W → R, assign to the P-tail the path P → B → W → R and to the B-tail the path B → W → R; every f ∘ k from the P-predecessor begins with the edge P → W, so the tuple is not induced. In every case fullness fails.

Case IV, several incoming edges and no outgoing edge: only T, which is excluded. ∎

**Corollary 86.2.** The minimum dense test family in F has 24 objects, and it is unique: Ob(F) ∖ {(R, R)}. ∎

## 87. The exact contrast

F: 25 objects, 1,595 morphisms, minimum dense family 24 objects. Q: 25 objects, 361 morphisms, minimum dense family 9 objects. The difference is not a change in ledger states, which are the same 25, but in the declared identity of transaction morphisms: F retains interleaving order and Q identifies interleavings with the same component paths. The relational information required for full reconstruction changes with the declared morphism equivalence: minimal sufficient relational information is relative to the declared responsibility of the morphisms (G0′, Laboratory 0 §12; L10.11).

## 88. Product-axis generalization

**Theorem 88.1 (axis density).** Let C be a small category with an object 0 such that (i) Hom_C(0, x) is nonempty for every object x and (ii) every morphism u : 0 → x is an epimorphism. Then the full subcategory of C × C on the objects (0, x) and (x, 0) is dense.

*Proof.* The proof of Theorem 83.1 uses only the existence of morphisms from A and the cancellation f ∘ u = g ∘ u ⇒ f = g for u out of A, which is the epimorphism property; it applies verbatim with 0 in place of A. ∎

**Corollary 88.2 (n-fold products).** Under the same hypotheses, the full subcategory of C^n on the objects with at most one coordinate different from 0 is dense.

*Proof.* Write e_i(z) for the object with z in coordinate i and 0 elsewhere. Let η be natural between the restricted profiles of X = (x₁, …, x_n) and Y = (y₁, …, y_n). For a tuple u = (u₁, …, u_n) of morphisms u_j : 0 → x_j, the morphism u : e(0) → X from the all-zero object factors, for each i, through e_i(x_i) by the morphism with id_{x_i} in coordinate i and u_j elsewhere. Let h_j(u) be the j-th component of η at u. Naturality through e_i(x_i) with i ≠ j shows that h_j(u) does not depend on u_i; since this holds for every i ≠ j, h_j depends only on u_j. Naturality through e_j(x_j) gives h_j(u) = φ_j ∘ u_j, where φ_j : x_j → y_j is the j-th component of η at the factoring morphism into X from e_j(x_j); as h_j depends only on u_j and u_j is an epimorphism, φ_j does not depend on the other coordinates. Every morphism from an axis object e_i(z) into X factors through e_i(x_i) by a morphism between axis objects, so naturality determines η, which is induced by (φ₁, …, φ_n). Faithfulness follows by cancellation coordinatewise. ∎

For a category with m objects this family has 1 + n(m − 1) objects: 1 + 4n for K.

**Theorem 88.3 (necessity in K^n).** Every dense full subcategory of K^n contains every object with at most one coordinate different from A. Hence the axis family is the unique minimum dense family in K^n, with 1 + 4n objects.

*Proof.* As in Theorem 84.1: a morphism into e_i(x) from (z₁, …, z_n) needs z_j → A for j ≠ i, so z_j = A; only objects on the i-th axis map to it, Hom_{K^n}(e_i(z), e_i(x)) ≅ Hom_K(z, x) because Hom_K(A, A) = {id_A}, and the naturality constraints off the axis are vacuous. Full faithfulness on i-th-axis pairs is full faithfulness in K of the test family {z : e_i(z) ∈ 𝒟}, which is all of Ob(K) by Lemma 82.1. Together with Corollary 88.2, whose hypotheses hold in K by §80 (iii) and (iv), the axis family is dense and contained in every dense family. ∎

## 89. Status and boundary of §§80 to 88

Proved: the one-certificate category has no proper dense full subcategory (Lemma 82.1, also checked exhaustively); the two-certificate product category has a unique minimum dense family of nine objects (Corollary 84.2); the two-certificate free path category has a unique minimum dense family of 24 objects (Corollary 86.2); the contrast follows from the declared morphism identification, not from the number of states (§87); axis density holds under reachability and epimorphic cancellation (Theorem 88.1), for every n (Corollary 88.2); in K^n the axis family of 1 + 4n objects is the unique minimum (Theorem 88.3). Not established: a general formula for the minimum dense family of the n-certificate free-history category; extension to certificates with shared dependencies or conflicts; preservation of the complete adjudication and publication semantics of Laboratory 0 under the quotient; a cohomological obstruction reconstructed from the certificate transaction category.

Result. The computed thresholds 24 and 9 are consequences of the categorical structure. When event order is retained, almost every ledger state is a necessary relational test; when independent events commute, the coordinate axes suffice, 1 + 4n of them for n certificates. The same states support different minimum reconstruction requirements because the declared morphism identity is different.

## 90. Shared dependencies: a computed case

The product decomposition of §§80 to 88 uses independence: every event changes one certificate. This section computes the minimum dense test families when the two certificates share a dependency, so that some events change both. Scripts and outputs: shared.py, shared_output.txt, and shared_validate.py with its output (23 November 2026).

*Definition 90.1 (the shared-dependency ledger).* The 25 states and individual events of Definition 79.1, together with two shared events on a common dependency d: SHARED_INTAKE, enabled when some certificate is in A, moves every certificate in A to P; SHARED_CORRECT, enabled when some certificate is in P or B, moves every certificate in P or B to W. F_sh is the free category on the resulting graph (75 edges). Q_sh is its quotient by the congruence generated by commuting adjacent individual events on different certificates; shared events commute with nothing.

**Proposition 90.2 (the computation).** (i) F_sh has 6,447 morphisms, and 20 ordered pairs of states are joined by two distinct edges: wherever a shared event affects only one certificate, it has the same endpoints as that certificate's individual event. (ii) The minimum dense test family of F_sh has 24 objects and is unique: all states except (R, R). (iii) Q_sh has 2,669 morphisms, and its minimum dense test family has 19 objects and is unique; the omitted states are (B, B), (B, W), (W, B), (B, R), (R, B) and (R, R).

*Proof.* Exhaustive computation: for (ii) by the criterion of Proposition 79.3; for (iii) by counting natural transformations through generators of the restricted profiles, with detection tested separately, and searching over the individually removable states; only pairs with source outside the test family need checking, since the others are bijective by Yoneda. The method reproduces 24 and 9 on the independent ledger of §§80 to 88 with the shared events removed (shared_validate.py), as Corollaries 84.2 and 86.2 require. ∎

Reading.

- An exact unique minimum still exists in this declared case, in both morphism classes. With histories kept, sharing changes nothing: 24 tests, as without sharing. With commuting individual events, the minimum rises from 9 to 19: the product decomposition fails, and sharing costs ten additional test states.
- In this model the omittable states of Q_sh are exactly the states with no coordinate in A and no incoming shared event. Observed by computation in this model only; it is not proved as a general rule. Its plausible reason is that a shared event is a morphism that does not factor through the coordinate axes, so a state it enters needs its own test.
- Sharing produces Countermodel 64.1 without any omitted provenance: a shared event that affects one certificate and that certificate's individual event are distinct authorized transactions with identical endpoints.
- General existence is not settled. Finite categories need not have a unique minimum dense family (isomorphic objects give several); the acyclic free and trace categories here have no nonidentity isomorphisms, and a proof that a unique minimum always exists for them, and a formula for it under shared dependencies, remain open.

## 91. Existence and reconstruction

Let 𝒞 be a small category and F : 𝒞^op → Set a presheaf. Three problems are distinguished. (E) Realization: is there A ∈ 𝒞 with F ≅ Hom_𝒞(−, A)? (O) Object reconstruction: for a full test subcategory 𝒟, does N_𝒟(A) ≅ N_𝒟(B) imply A ≅ B? (M) Morphism reconstruction: is the restricted Yoneda functor N_𝒟 : 𝒞 → [𝒟^op, Set] fully faithful?

(M) implies (O), since a fully faithful functor reflects isomorphisms (Theorem 10.12 (i)). (O) does not imply (M) (Theorem 10.4). Neither (O) nor (M) by itself decides whether an arbitrary proposed presheaf is representable. Existence of a specification is not existence of its realization.

## 92. The exact relational existence criterion

*Definition 92.1 (category of elements).* For F : 𝒞^op → Set, the category el(F) has objects (X, x) with X ∈ 𝒞 and x ∈ F(X); a morphism (X, x) → (Y, y) is a morphism f : X → Y with F(f)(y) = x.

**Theorem 92.2 (representability criterion).** F is representable if and only if el(F) has a terminal object.

*Proof.* If F ≅ Hom_𝒞(−, A), then el(F) is isomorphic to the slice category 𝒞/A, in which (A, id_A) is terminal. Conversely, let (A, u) be terminal in el(F), and define θ_X : Hom_𝒞(X, A) → F(X) by θ_X(f) = F(f)(u). For every x ∈ F(X), terminality supplies exactly one f : X → A with F(f)(u) = x, so θ_X is bijective. Naturality: for g : Y → X, θ_Y(f ∘ g) = F(f ∘ g)(u) = F(g)(F(f)(u)) = F(g)(θ_X(f)). Hence F ≅ Hom_𝒞(−, A). ∎

**Corollary 92.3.** A representing object, if it exists, is unique up to isomorphism. Yoneda supplies uniqueness conditional on existence; it does not supply existence. ∎

## 93. Coherence without realization

**Countermodel 93.1.** Let 𝒞 be the discrete category on two objects A and B, and F : 𝒞^op → Set with F(A) = F(B) = {∗}. F is a presheaf. Hom_𝒞(B, A) = ∅ and Hom_𝒞(A, B) = ∅, so neither representable presheaf agrees with F at both objects, and F is not representable. Equivalently, el(F) consists of two objects with no morphism between them and has no terminal object. ∎

A relational specification can be well defined without a realization in its declared ambient category. Admissibility of a specification and existence of its realization are distinct.

## 94. Exact separation of reconstruction minima

Let k = F₂ and 𝒞 = FinVect_k. For each integer d ≥ 0 let 𝒟_d be the full subcategory on k^d alone, N_d : 𝒞 → [𝒟_d^op, Set] its restricted Yoneda functor, and the cost of 𝒟_d the dimension d of its test object.

**Theorem 94.1 (strict reconstruction threshold).** (i) N_0 does not reflect isomorphism classes. (ii) N_1 is faithful and reflects isomorphism classes, and is not full. (iii) N_d is fully faithful for every d ≥ 2. Consequently, among these single-object test families, the minimum cost of object reconstruction is 1 and the minimum cost of morphism reconstruction is 2.

*Proof.* (i) The zero space has exactly one linear map into every V, so Hom_𝒞(0, V) = {∗} for all V, and the profiles do not distinguish nonisomorphic spaces. (ii) Theorem 10.4. (iii) For d = 2 this is Proposition 10.9. For d > 2, identify Hom(k^d, V) ≅ V^d and let α : N_d(V) → N_d(W) be natural. For each coordinate j let E_j be the endomorphism of k^d keeping e_j and sending every other basis vector to 0; naturality under E_j shows that the j-th coordinate of α(v₁, …, v_d) depends only on v_j. Naturality under coordinate permutations shows that one function f : V → W acts in every coordinate, so α(v₁, …, v_d) = (f(v₁), …, f(v_d)). Naturality under the zero endomorphism gives f(0) = 0. Under the endomorphism sending e₁ to e₁ + e₂ and every other basis vector to 0, naturality gives f(v + w) = f(v) + f(w). Over F₂ additivity is linearity, so α is induced by the linear map f. Faithfulness: every vector of V is the image of a basis vector under some map k^d → V. ∎

Exact separation: d_object = 1 < d_morphism = 2. Object reconstruction and morphism reconstruction have different exact minimum costs under one declared measurement. The cost is the dimension of the test object, not the number of test objects (compare Proposition 10.9, where the number is 1 for both).

## 95. Existence of restricted profiles

End(k) = {0, id_k}, so a presheaf on 𝒟₁ is a set S with an idempotent map z : S → S representing the zero endomorphism.

**Proposition 95.1.** A finite 𝒟₁-profile (S, z) is realizable as N₁(V) for some V ∈ FinVect_{F₂} if and only if (a) z is constant and (b) |S| = 2^n for some integer n ≥ 0.

*Proof.* For N₁(V) the zero endomorphism sends every vector to the zero vector, so z is constant, and |V| = 2^{dim V}. Conversely, if z is constant and |S| = 2^n, choose V = F₂^n and a bijection S → V sending the value of z to 0; it respects both endomorphisms of k and is an isomorphism of restricted profiles. ∎

**Countermodel 95.2.** Let S have three elements and z be constant. This is a 𝒟₁-presheaf, and since three is not a power of two no finite-dimensional F₂-vector space realizes it. ∎

The restricted profile has an exact existence criterion; realizability is not guaranteed by being a presheaf. This does not establish that representability of arbitrary presheaves on 𝒞 can be decided from 𝒟₁-observations.

## 96. Minimality is not leastness

**Proposition 96.1.** Let 𝒞 have finitely many objects and P an upward-closed property of full test subcategories. If some full test subcategory satisfies P, an inclusion-minimal one exists.

*Proof.* The object sets satisfying P form a finite nonempty poset under inclusion, which has a minimal element. ∎

Existence uses finiteness only. Upward closure makes inclusion-minimality checkable one object at a time: a family satisfying P is inclusion-minimal exactly when removing any single object breaks P, since every proper subfamily lies inside one obtained by a single removal. Density is upward closed (a full subcategory containing a dense full subcategory is dense, standard); this is the form of minimality searched in §§79 and 90.

**Countermodel 96.2 (no least dense family).** Let 𝒞 be a connected groupoid with two distinct isomorphic objects A and B and a nontrivial automorphism group G. The full subcategory {A} is equivalent to 𝒞, hence dense; likewise {B}. The empty full subcategory is not dense: every restricted profile is the empty presheaf, so each set of natural transformations between profiles is a singleton, while Hom_𝒞(A, A) ≅ G has more than one element. So {A} and {B} are distinct inclusion-minimal dense families, neither contains the other, and no least dense full subcategory exists. ∎

Nontriviality of G is needed: if G is trivial every hom-set of 𝒞 is a singleton and the empty family is dense. A minimum may exist without being unique; an inclusion-minimal structure need not be least; a minimum cardinality does not give a canonical minimum representation. This is the case set aside at the end of §90: the acyclic categories of §§79 to 90 have no nonidentity isomorphisms, and there the computed minima are unique.

## 97. Existence under correction

Let t : 𝒞 → 𝒞 be a correction endofunctor. For every A, tA is an object of 𝒞, so Hom_𝒞(−, tA) is representable. This does not establish that an independently specified transformation of relational profiles preserves representability, nor that A can be recovered from tA: a correction may identify nonisomorphic objects (Countermodel 10.25, Corollary 10.32), and a fully faithful rendering of corrected objects reconstructs all corrected morphisms without reconstructing discarded pre-correction distinctions (Theorem 10.24, §50).

EXISTENCE AFTER CORRECTION ≠ RECOVERY BEFORE CORRECTION
RECONSTRUCTION AFTER CORRECTION ≠ PRESERVATION THROUGH CORRECTION

These are independent responsibilities.

## 98. The joint minimum problem

Declare a common class of relational specifications, a common observation operation and one explicit cost preorder. Within it, investigate the minimum information required for four responsibilities. E, existence: decide whether a proposed relational specification has a realization. O, object distinction: determine realizations up to the declared equivalence. M, morphism reconstruction: recover all declared morphisms and their composition. C, correction responsibility: recover the declared distinctions, dependencies and responsibility data that survive lawful correction.

Research obligation 98.1. Determine when these four sufficiency requirements admit minimum witnesses; when the minima coincide; when strict separations occur; whether a least sufficient relational structure exists; how the results change under noninvertible correction.

Status of §§91 to 98. Proved: the representability criterion (Theorem 92.2, standard, proved here) and uniqueness conditional on existence (Corollary 92.3); a well-defined presheaf need not be representable (Countermodel 93.1); the strict separation O < M under the single-test-object dimension cost in FinVect_{F₂} (Theorem 94.1); an exact realization criterion for 𝒟₁-profiles (Proposition 95.1, Countermodel 95.2); existence of inclusion-minimal witnesses for finite upward-closed conditions (Proposition 96.1); a least dense family need not exist (Countermodel 96.2). Not established: a universal minimum sufficient relational structure; a strict numerical E-versus-M separation under one common observation model; a general minimum theorem incorporating all correction responsibilities; a general formula for the reconstruction cost of arbitrary shared dependencies.

Result. Existence, distinction, reconstruction and correction are distinct responsibilities. A valid relational specification need not have a realization; a realized object may be identified without all its morphisms being recovered; morphisms may be reconstructed without preserving independently declared dependency information; corrected structure may be fully reconstructed without recovering what correction discarded. Minimum sufficient relational structure is therefore not one universal quantity: it is relative to the ambient category, the admitted specifications, the required responsibility, the observation structure, the permitted corrections and the declared cost ordering. The task is to characterize when such a minimum exists, what it preserves and whether it is unique.

## 99. The prior question

The results so far reconstruct objects up to isomorphism, reconstruct morphisms, and separate realization from representability. All presuppose an ambient category. The present investigation removes a different assumption: must objects be primitive in the mathematical presentation?

Architectural commitment. The disclosed ground is an operation upon asymmetric distinction and relational structural coherence: one working relation, not three independent objects or successive stages. The investigation does not identify that ground with a category. It tests whether an operational rendering can recover objects without taking them as primitive data.

## 100. The object-free presentation

Let M be a set of arrows with a partially defined composition ∘ : M × M ⇀ M. No separate set of objects is specified, and no source or target functions are declared. An element e ∈ M is a unit when e ∘ x defined implies e ∘ x = x, and x ∘ e defined implies x ∘ e = x. The laws:

A1 (associativity). Whenever a ∘ b and b ∘ c are defined, (a ∘ b) ∘ c and a ∘ (b ∘ c) are both defined and equal. Conversely, either iterated composite is defined only when the corresponding adjacent composites are defined.

A2 (local units). For every arrow a there are unique units L(a) and R(a) with L(a) ∘ a and a ∘ R(a) defined and L(a) ∘ a = a, a ∘ R(a) = a.

A3 (composability). a ∘ b is defined if and only if R(a) = L(b).

These are explicit axioms. They are not consequences of the disclosed ground by naming it. The set M, equality of its elements, partial composition and these laws remain primitive mathematical data.

## 101. Recovery of objects

**Theorem 101.1 (object recovery from operation).** Every structure satisfying A1 to A3 determines a small category whose objects are the units of M, whose morphisms are the elements of M, and whose composition is the declared partial operation.

*Proof.* Let Ob = {e ∈ M : e is a unit}, and regard a as an arrow R(a) → L(a): source(a) = R(a), target(a) = L(a). By A3, a ∘ b is defined exactly when source(a) = target(b).

Units are their own local units. If e is a unit, L(e) ∘ e is defined, and since e is a unit it equals L(e); by A2 it also equals e, so L(e) = e. Symmetrically, e ∘ R(e) is defined and equals R(e), since R(e) is a unit, and equals e by A2, so R(e) = e. Hence source and target take values in Ob, and every unit e is an arrow e → e.

Composites have the expected source and target. Let a ∘ b be defined. b ∘ R(b) is defined, so by A1 (a ∘ b) ∘ R(b) is defined and equals a ∘ (b ∘ R(b)) = a ∘ b; R(b) is a unit, so uniqueness in A2 gives R(a ∘ b) = R(b). Symmetrically, L(a) ∘ a is defined, so L(a) ∘ (a ∘ b) = (L(a) ∘ a) ∘ b = a ∘ b, and L(a ∘ b) = L(a).

Identities. For an object e, take id_e = e. If source(a) = e, then R(a) = e = L(e), so a ∘ e is defined by A3 and equals a because e is a unit; if target(a) = e, e ∘ a is defined and equals a. Associativity for every composable triple is A1. So the category axioms hold. ∎

Object labels are not a separate primitive sort: they are recovered as units. This is object-free category theory in an explicit partial-algebra rendering. No historical novelty is claimed.

## 102. The limit of object recovery

Theorem 101.1 does not establish that identity is absent from the foundations. It establishes something narrower and exact: object labels are derived. The construction still assumes a set M, equality of arrows, a partial operation, associativity, existence and uniqueness of units, and composability determined by units. A2 already guarantees identity-like elements. The theorem recovers objects from units; it does not derive units from associativity.

## 103. Associativity does not produce identity

**Countermodel 103.1.** Let M = {1, 2, 3, …} with a ∘ b = a + b. Composition is total and associative, and no e ∈ M satisfies e + a = a for any a. M is a semigroup with no unit, and no arrow has a local unit. Associativity alone does not imply existence of identities. ∎

**Corollary 103.2.** A nonempty associative operational structure need not contain any categorical object under the unit construction of §101.

*Proof.* In Countermodel 103.1 the set of units is empty while M is not, so the construction yields no objects for the arrows of M, and A2 fails for every arrow. ∎

ASSOCIATIVE OPERATION ⇏ CATEGORICAL OBJECT EXISTENCE without further hypotheses.
COHERENT COMPOSITION ≠ EXISTENCE OF LOCAL IDENTITIES

## 104. The actual minimum question

Theorem 101.1 eliminates primitive object labels. The next investigation asks whether the assumptions needed for identity recovery can be reduced further. Three questions. I, operational sufficiency: what are the weakest laws on a partial operation that guarantee recoverable local identities? II, individuation: can the distinctness of recovered objects be characterized through operational behaviour rather than separately assigned labels? III, primitive identity in the rendering: which identities does the formalism of the construction take as primitive, and which does it reconstruct? The third must keep apart identity of arrows, identity of units, identity of recovered objects and equivalence of operational structures; removing one does not remove the others.

## 105. The relational individuation problem

*Definition 105.1.* The compositional behaviour of a ∈ M is the data of the arrows composable before a, the arrows composable after a, and the results of all permitted composites. The observational equivalence on this data must be specified.

Research obligation 105.2. Determine whether units can be distinguished intrinsically by their compositional behaviour: (a) can two distinct units have indistinguishable operational profiles; (b) which observational structures distinguish every unit; (c) when does observational equivalence coincide with equality of units; (d) can a quotient by observational equivalence preserve composition; (e) when does that quotient collapse distinctions needed for reconstruction? The comparison with restricted Yoneda (§§3, 17 to 27) is direct; unlike restricted Yoneda, the presentation here has no separately specified object set.

## 106. The stronger existence question

First boundary, established: objects can be recovered from an operational presentation satisfying the categorical partial-algebra laws, and primitive object labels are unnecessary for that presentation. Second boundary, a limit of the theorem: the construction begins with M, its equality of elements and its partial operation, so it presupposes arrows to compose. Replacing primitive objects with primitive arrows removes one primitive of the formalism, not every primitive. That limitation belongs to the theorem, not to V. Why there is a structure to render is not a Z-side question: the structure is available in Z only where projection has occurred (Typing), and asking a Z-side construction to produce its own availability reverses the dependency.

## 107. The next programme

Investigate operational structures without separately primitive objects, comparing partial semigroups, semigroups with local units, object-free categories, semicategories and point-free structures. For each rendering determine: (1) which operational laws are primitive; (2) which identity structures are derived; (3) which distinct positions are recoverable; (4) which relations survive quotienting; (5) which structures admit composition without categorical identities; (6) which assumptions are indispensable; (7) which apparent primitives can be removed without losing the intended responsibility. The comparison uses explicit definitions and countermodels; conceptual resemblance is insufficient.

## 108. The governing distinction

The disclosed architecture distinguishes the conditions required to formulate an intelligible question from the conditions required for reality itself to exist, and Laboratory 10 keeps that distinction. A construction recovering objects from operation is a result about mathematical presentation. It does not establish a physical cause of existence, does not identify mathematical structure with the origin of reality, and does not prove that the disclosed ground is uniquely necessary. Method: reduce before answering; remove what is not necessary; observe what survives; state the scope of the result.

Status of §§99 to 108. Proved: Theorem 101.1 under A1 to A3 (standard construction); Countermodel 103.1; Corollary 103.2. Refuted: existence of identities from associativity alone. Established for the declared rendering: elimination of primitive object labels. Not established: elimination of all primitive identity from the formalism. Outside the jurisdiction of Laboratory 10: existence of the operational structure, and existence in Y. Not derived: ontological existence.

Result. An object need not be primitive in the presentation of a category: it is recovered from the identity structure of composition, and that identity structure remains an explicit assumption. Whether objects can be reconstructed from their relations has established answers. The governing mathematical questions now are: what is the minimum operational structure from which individuation of recovered objects can be reconstructed; and which mathematical structures faithfully render relation without primitive identity, and with which identities still primitive?

## 110. The individuation problem

Theorem 101.1 recovers categorical objects as units of a partial operation. It does not establish that units can be individuated without equality of arrows. Four obligations are kept apart. I, operational recognition: whether an arrow is a unit. II, operational individuation: whether two units have distinguishable compositional behaviour. III, quotient admissibility: whether identifying observationally equivalent arrows preserves a well-defined partial composition. IV, axiomatic minimality: which operational assumptions are necessary for the particular recovery theorem.

## 111. Composability as an intrinsic profile

Let (M, ∘) satisfy A1 to A3 of §100. For a ∈ M define its composability domains P(a) = {x ∈ M : a ∘ x is defined} and Q(a) = {x ∈ M : x ∘ a is defined}, subsets of M recording the two directions of composability without an external object set, and its composability profile Π(a) = (P(a), Q(a)).

*Definition 111.1 (composability equivalence).* a ≡Π b if and only if P(a) = P(b) and Q(a) = Q(b). This is an equivalence relation on M, not literal equality of arrows. It still uses equality of subsets of the primitive arrow set M, so it removes object labels, not all primitive individuation.

## 112. Units are distinguished by composability

**Theorem 112.1 (unit separation).** Let (M, ∘) satisfy A1 to A3. For units e and f, Π(e) = Π(f) if and only if e = f.

*Proof.* Suppose Π(e) = Π(f). Units are their own local units (Theorem 101.1), so e ∘ e = e ∘ R(e) is defined, and e ∈ P(e) = P(f). So f ∘ e is defined, and A3 gives R(f) = L(e), that is, f = e. The converse is immediate. ∎

**Corollary 112.2.** The maps e ↦ P(e) and e ↦ Q(e) are each injective on the set of units.

*Proof.* The preceding proof uses only P. If Q(e) = Q(f), then e ∈ Q(e) = Q(f), so e ∘ f is defined, and A3 gives R(e) = L(f), that is, e = f. ∎

Under the categorical partial-algebra axioms, distinct recovered objects have distinct composability profiles. This answers research obligation 105.2 (a) to (c) for the declared full composability observation. It is not a proof that restricted observations distinguish units, and the observation uses equality of elements of M (Definition 111.1): an observation invariant under automorphisms of M cannot separate two units exchanged by an automorphism, as in the two-unit discrete structure of Countermodel 115.1.

## 113. What the profile recovers

**Proposition 113.1 (endpoint characterization).** For a, b ∈ M, a ≡Π b if and only if L(a) = L(b) and R(a) = R(b).

*Proof.* By A3, P(a) = {x : L(x) = R(a)} and Q(a) = {x : R(x) = L(a)}, so equal endpoints give equal domains. Conversely, suppose P(a) = P(b). a ∘ R(a) is defined, so R(a) ∈ P(b), b ∘ R(a) is defined, and A3 gives R(b) = L(R(a)) = R(a). Symmetrically, Q(a) = Q(b), with L(a) ∘ a, gives L(a) = L(b). ∎

The composability profile recovers both endpoints of an arrow and does not in general recover the arrow.

**Countermodel 113.2 (parallel-arrow collapse).** In the free category on the graph with two distinct arrows f, g : A → B, f ≠ g while L(f) = L(g) = id_B and R(f) = R(g) = id_A, so Π(f) = Π(g). ∎

The full composability profile distinguishes objects and not parallel morphisms: at the operational level, the separation of object from morphism reconstruction (Theorem 10.4), and, since by Proposition 113.1 the profile is the endpoint observation, Countermodel 64.1 (endpoints do not determine the transaction).

## 114. The quotient obstruction

*Definition 114.1 (strong partial congruence).* An equivalence relation ≈ on M is a strong partial congruence when a ≈ a′ and b ≈ b′ imply that a ∘ b is defined if and only if a′ ∘ b′ is defined, and that a ∘ b ≈ a′ ∘ b′ whenever these composites are defined.

**Theorem 114.2 (partial-operation descent).** If ≈ is a strong partial congruence, [a] ∘ [b] = [a ∘ b], whenever a ∘ b is defined, gives a well-defined partial operation on M/≈.

*Proof.* The first condition makes definedness independent of representatives, the second the resulting class. ∎

**Proposition 114.3 (composability equivalence descends).** Under A1 to A3, ≡Π is a strong partial congruence.

*Proof.* By Proposition 113.1, a ≡Π a′ means equal endpoints. So for a ≡Π a′ and b ≡Π b′, a ∘ b is defined iff R(a) = L(b) iff R(a′) = L(b′) iff a′ ∘ b′ is defined. For defined composites, L(a ∘ b) = L(a) and R(a ∘ b) = R(b) (Theorem 101.1), and likewise for a′ ∘ b′, so the composites have equal endpoints and a ∘ b ≡Π a′ ∘ b′ by Proposition 113.1. ∎

**Corollary 114.4.** M/≡Π carries a canonical category structure whose objects are the unit classes, with at most one arrow between any two objects: the thin category of the reachability preorder of the original category.

*Proof.* Each arrow class is determined by its ordered pair of endpoints (Proposition 113.1), composition is inherited (Proposition 114.3), every unit class is a unit, distinct units stay distinct (Theorem 112.1), and the category axioms descend from the original laws. Arrows with the same endpoints lie in one class, so there is at most one arrow between any ordered pair. ∎

The quotient preserves objects and the existence and direction of morphisms, and not parallel-arrow identity, multiplicity or distinct transaction histories. Operational individuation of objects is compatible with a quotient that destroys morphism individuation.

## 115. Restricted observation can collapse units

For a declared family of probes T ⊆ M, put P_T(a) = P(a) ∩ T, Q_T(a) = Q(a) ∩ T and Π_T(a) = (P_T(a), Q_T(a)).

**Countermodel 115.1.** Let M = {e, f} with exactly the composites e ∘ e = e and f ∘ f = f, the arrow-only presentation of the discrete category on two objects. With T = {e}, Π_T(e) = ({e}, {e}) and Π_T(f) = (∅, ∅), so the units remain distinguishable; with T = ∅, Π_T(e) = Π_T(f) = (∅, ∅) although e ≠ f. Unrestricted composability distinguishes every unit; a restricted probe family need not. ∎

**Proposition 115.2 (exact restricted unit criterion).** T distinguishes all units exactly when, for all distinct units e and f, P(e) ∩ T ≠ P(f) ∩ T or Q(e) ∩ T ≠ Q(f) ∩ T.

*Proof.* This is injectivity of e ↦ Π_T(e) on units. ∎

The minimum sufficient family of operational probes is a separation problem on the recovered unit set. It need not coincide with a dense categorical test family, since the two test notions observe different data.

## 116. The axiomatic reduction

Theorem 101.1 uses A1 to A3 as a sufficient axiom system. Independence of the stated axioms is distinguished from redundancy within the chosen definitions.

**Theorem 116.1 (A3 follows from A1 and A2).** Under the definition of unit of §100 and the definedness clauses of A1, A1 and A2 imply A3.

*Proof.* A unit e is its own local unit: L(e) ∘ e is defined, equals e by A2 and equals L(e) because e is a unit, so L(e) = e; similarly R(e) = e. If a ∘ b is defined: b ∘ R(b) is defined, so by A1 (a ∘ b) ∘ R(b) is defined and equals a ∘ (b ∘ R(b)) = a ∘ b, and uniqueness of the right local unit gives R(a ∘ b) = R(b); likewise L(a ∘ b) = L(a). Since a ∘ b = a ∘ (L(b) ∘ b) is defined, the converse definedness clause of A1 makes a ∘ L(b) defined; L(b) is a unit, so a ∘ L(b) = a, and uniqueness of the right local unit of a gives R(a) = L(b). Conversely, if R(a) = L(b) = e, then a ∘ e and e ∘ b are defined by A2, so by A1 (a ∘ e) ∘ b, which is a ∘ b, is defined. So a ∘ b is defined if and only if R(a) = L(b). ∎

A3 is redundant under A1 and A2 as stated in §100, and Theorem 101.1 holds with A1 and A2 alone, without changing the definition of unit or the partial-operation semantics. This reduces the declared axiom list; it does not claim that categorical composition follows from arbitrary associativity.

## 117. Local units are not derived from associativity

**Countermodel 117.1.** M = {1, 2, 3, …} with a ∘ b = a + b satisfies A1, including its definedness clauses, since every composite is defined and addition is associative. No element is a unit, so A2 fails. (Countermodel 103.1, here showing that A2 does not follow from A1.) ∎

**Countermodel 117.2 (A2 does not imply A1).** Let M = {e, a, b} with the total operation: e ∘ x = x ∘ e = x for every x; a ∘ a = b; a ∘ b = e; b ∘ a = e; b ∘ b = e. e is the only unit (a ∘ a ≠ a, b ∘ b ≠ b), and every element has unique left and right local unit e, so A2 holds. But (a ∘ a) ∘ b = b ∘ b = e, while a ∘ (a ∘ b) = a ∘ e = a, so A1 fails. ∎

A1 and A2 are independent, and A3 is derivable from their conjunction, so {A1, A2} is irredundant relative to these two axioms. This does not establish minimality among all axiom systems or other formulations of local units.

## 118. The jurisdiction boundary

Four levels are distinct. 1, operational availability: a set M and a partial operation are given. 2, unit existence: A2 guarantees the local units required for the categorical construction. 3, object individuation: distinct units have distinct full composability profiles (Theorem 112.1). 4, morphism individuation: the full composability profile does not in general distinguish parallel arrows (Countermodel 113.2).

ASSUMED ARROWS ≠ DERIVED UNITS ≠ OPERATIONALLY DISTINGUISHED OBJECTS ≠ FULLY RECONSTRUCTED MORPHISMS

The reduction of A3 shows that composability compatibility need not be a separately primitive axiom once strong partial associativity and unique local units are assumed. It does not remove the primitive set M, its equality relation, or the requirement that every arrow have local units; those are primitives of the formalism and limits of the theorem, not of V. That there is an operational structure to render belongs to the dependency of the Typing section: it is available in Z where projection has occurred, and no Z-side construction is asked to produce its own availability. No result here derives existence in Y.

## 119. The next exact problem

Research obligation 119.1 (minimum operational observation). For a declared class of partial algebras and a declared family of probes, characterize the least observational information sufficient to: E, recognize local units; O, distinguish all recovered units; M, distinguish and reconstruct all arrows and their composition; C, preserve the distinctions and relations required after a declared correction. Questions: (a) which classes admit finite separating probe families; (b) when inclusion-minimal separating families exist; (c) when there is a least separating family; (d) under what conditions restricted observational equivalence is a strong partial congruence; (e) when the resulting quotient is skeletal rather than merely thin; (f) which correction maps preserve unit separation but identify parallel arrows; (g) whether the unit-existence assumption can be weakened while every arrow is still recovered as a categorical morphism; (h) whether an operational signature has fewer independent axioms than {A1, A2} under an explicitly comparable notion of cost.

Research obligation 119.2 (for every candidate rendering). For each candidate mathematical structure, determine: A, which identities are primitive; B, which identities can be reconstructed; C, which relational distinctions are retained; D, which distinctions become observationally indistinguishable; E, which quotient or correction operations destroy recoverable Difference; F, which assumptions faithful mathematical representation requires; G, what cannot be inferred about the upstream relation from the resulting mathematical structure. No result may reverse the Y–V–Z dependency.

Status of §§110 to 119. Proved: Theorem 112.1 and Corollary 112.2 (full composability, and either direction alone, distinguishes units); Proposition 113.1 (composability equivalence is endpoint equivalence); Countermodel 113.2 (parallel arrows not distinguished); Theorem 114.2 and Proposition 114.3 (quotient composition; ≡Π is a strong partial congruence); Corollary 114.4 (the quotient is the thin reachability category); Countermodel 115.1 and Proposition 115.2 (restricted probes can collapse units; exact separation criterion); Theorem 116.1 (A3 follows from A1 and A2); Countermodels 117.1 and 117.2 (A1 and A2 independent). Not established: absolute minimality of the operational axiom system; a canonical least separating probe family; full morphism reconstruction from composability domains alone; recovery of primitive arrow equality from relational observations. Outside the jurisdiction of Laboratory 10: existence of the operational structure, and existence in Y.

Result. Primitive object labels are unnecessary in the categorical partial-algebra presentation. Distinct recovered objects are distinguishable by their full composability behaviour, and the same observation does not distinguish all arrows. A3 is redundant under A1 and A2. The remaining mathematical problem is how much operational observation is needed to distinguish units, reconstruct the arrows between them, and preserve those distinctions under correction. The investigation concerns the rendering and its recoverable structure; it does not manufacture its own upstream ground.

Y ADMITS. V RENDERS; V PROJECTS WHERE ADMISSIBLE. Z BOUNDS WHAT V PROJECTS.
Z-SIDE MATHEMATICS INVESTIGATES THE AVAILABLE DIFFERENTIATED STRUCTURE.
RETURN IS TO Y.
RELATION ≠ IDENTITY. RENDERING ≠ SOURCE. RECONSTRUCTION ≠ ORIGINATION.

## 120. Terminal question

What is the minimum structure required for relations to determine identity? Not identity by assertion, by convention, or through a preferred representation, but identity, or an explicitly specified equivalence, characterized through the relations themselves. The investigation remains open wherever the definitions and proofs have not been supplied. There is no requirement for application, utility or a final result.

The joint question with Laboratory 9: what is the least relational structure that determines all authorized responsibility consequences while preserving the distinctions and transformations necessary to reconstruct them? Laboratory 9 supplies exact finite responsibility invariants; this laboratory supplies reconstruction criteria; the task is to determine when those invariants lift to a correction-compatible categorical representation without losing responsibility (§§54 to 57).

Only the mathematics.

End — Laboratory 10 · R15
