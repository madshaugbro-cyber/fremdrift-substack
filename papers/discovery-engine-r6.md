# FREMDRIFT · Laboratories 1 × 4 × 7: A Proof-Responsible Mathematical Discovery Engine

*Typed exclusion · recoverable transformation · lawful verdict transport*

Mads Haugbro · 23 November 2026

STRUCTURAL · NON-ONTOLOGICAL · TYPE-CLEAN · CORRECTABLE · OPEN

## Abstract

This paper specifies a mathematical discovery architecture that joins three responsibilities: lawful exclusion of candidates (Laboratory 1, The Negative Simplex), lawful transformation and continuation (Laboratory 4, The Architecture of Rose), and lawful transport of verdicts between representations (Laboratory 7, Relational Adjudication). No individual component is new: constraint propagation, proof checking, representation theory, provenance tracking and theorem proving all exist. The proposal is that their joint assignment of responsibility can govern exploration itself: a candidate is excluded only by a sound certificate with established coverage; a transformation keeps recoverability without conferring passage, continuation or authority; a verdict obtained in a rendering returns to the originating claim only through a justified bridge; loss of a justification withdraws certification without refuting the claim; and conflicting verdicts are adjudicated at the source, with dependency exposure, established failure, conflict discharge and verdict release kept as separate operations.

A typed calculus of candidates, renderings and certificates is given, with certificate covers, a conflict-aware proof ledger and a transactional correction procedure. Ten propositions establish sound exclusion under coverage, the factorization criterion for transport, sound one-sided exclusion through a rendering, the information bound of a lossy rendering, certification by composite coverage, decertification without refutation, conditional soundness of a finite certificate ledger, source-level conflict adjudication, the separation of conflict discharge from verdict release, and conditional transactional preservation. The first four propositions restate elementary mathematical results. The remaining propositions specify consequences of the declared certificate, dependency and adjudication semantics under explicit assumptions. Countermodels show why non-discovery, local consistency and a correct test on a lossy rendering do not entail global conclusions. A diagnostic case from Fermat's equation at exponent five shows the withdrawal of an erroneous modular exclusion without converting lost certification into refutation. A conformance suite, a reference ledger contract and an experimental protocol state what an implementation would have to show.

## Contents

1. Type discipline
2. The question
3. Three responsibilities and their non-identity
4. A typed discovery calculus
5. Formal results
6. Countermodels
7. Conflict lifecycle and correction semantics
8. Worked diagnostic: Fermat exponent five
9. Engine architecture
10. Reference ledger contract
11. Correction transaction
12. Governing invariants
13. Conformance tests and worked results
14. Measuring discrimination
15. Research hypotheses and experimental protocol
16. What the paper does not claim
17. Status of the results
18. Open program
19. Final result

## 1. Type discipline

The engine operates in Z. Its candidates, renderings, tests, certificates, ledgers and proofs are Z-side objects, and every verdict it records is a verdict in Z. The constitutional architecture of the source laboratories, Y–MDSL–V–Z–V–Y, is retained as source architecture; it is not identified with a software pipeline, a data flow or a physical process, and no ledger test certifies anything about Y. The laboratories' responsibilities enter the engine as Z-side renderings: each engine module is held to the non-identities of its source responsibility, not identified with that responsibility.

Persistence of a mathematical invariant is not constitutional Persistence. Termination of a bounded search is not constitutional Return. A passed ledger test is not a certificate of the architecture.

A rendering in this paper (Definition 4.2) is a Z-side typed map between mathematical representations. It is not V-rendering: V projects and renders constitutionally and has no mathematics, and no engine object, map or module represents V itself (Laboratory 10, Typing).

## 2. The question

Can a mathematical exploration engine govern not only the generation and checking of calculations but also the lawful scope of its conclusions?

Existing systems have logic, proof certificates and typed transformations in various forms. The question is whether an explicit joint protocol can prevent four recurring errors in exploratory research:

1. treating failure to find a candidate as proof of exclusion;
2. treating a useful new representation as a complete or obligatory continuation;
3. treating a verdict about a representation as a verdict about the source without a proof of transport;
4. treating a broken justification as a disproof.

A fifth problem arises when different derivations reach opposing conclusions. The disagreement does not identify the defective derivation, and a contradiction in one part of a dependency graph does not justify withholding or invalidating every related result.

The engine makes these failures separately typed proof obligations. Its governing principle is:

PROPOSE FREELY. TEST EXACTLY. TRANSPORT ONLY WITH A BRIDGE.
ABSTAIN WHERE THE BRIDGE IS MISSING. DECERTIFY WHERE IT BREAKS.
STOP WHEN THE DECLARED OBLIGATION IS RESOLVED.

## 3. Three responsibilities and their non-identity

**Laboratory 1, The Negative Simplex: lawful exclusion.** A missing simplex, an unobserved simplex, an inadmissible simplex, an exhaustively excluded candidate and a limit of valid representation are not equivalent absences. The laboratory separates a realized structure from an admissibility specification, an observation process, an exclusion certificate and a transition policy. Typed negative homology is relative homology of a specified admissible pair, not a new invariant of ordinary complexes. Its operational consequence here: a negative verdict needs a certificate, not an empty search log. With N a survivor set after prior lawful reductions and A an independently specified admissible class, an empty N ∩ A proves a target theorem only under the soundness obligation

Counterexamples ⊆ N ∩ A.

The existence of an admissible extension creates no obligation to take it: ∃ L ≻ K ⇏ Must(K → L).

**Laboratory 4, The Architecture of Rose: lawful transformation and continuation.** Six responsibilities, each defined by what it refuses to identify:

- *Recovery.* Designated information can be recovered under a declared observation and receiver test.
- *Release.* Carrier ≠ survivor. Recovery ≠ preservation. Correctness ≠ continuing authority. A construction that carried a result may be released without discarding what it carried.
- *Passage.* Local possession ≠ system operability. Every necessary governing interface must be passed, or its necessity lawfully removed. One necessary veto blocks passage.
- *Necessity.* Available next ≠ required next. Admissible next ≠ necessary next.
- *Persistence.* Persistence ≠ invariance. It is recoverability of the designated relation through lawful change.
- *Return and lawful termination.* A permitted terminal state is reached with no outstanding required operation. The right to stop is local to the responsibility discharged: stopping a test does not end Z recursion or close the architecture.

The order Recovery, Release, Passage, Necessity, Persistence, Return is a responsibility architecture, not a compulsory temporal pipeline. A substitution may be reversible without preserving integrality; a calculation may be correct without supporting descent; a further test may be available without being necessary.

**Laboratory 7, Relational Adjudication: lawful verdict transport.** A verdict about a rendering returns to its originating object only when the relevant source claim factors through the rendering on the declared domain, equivalently when the claim is constant on each rendering fibre. A transport claim meets seven locks: Object, Type, Dependency, Inference, Return, Corrector and Stop. A local test may be correct while transport is unjustified; an unjustified verdict remains restricted to the rendering or becomes undetermined (⊥) for the source. When a justification in a chain fails, the source certification through that chain returns to ⊥, not to refuted; downstream results keep the validity of their own justifications and lose only their authority to support the source verdict through the broken link. Verdicts from different assessors are not pooled except through a declared rule whose own correctness is shown.

**Joint assignment.**

Laboratory 1: which candidates are lawfully excluded?
Laboratory 4: what must be recovered, and what warrants continuation or termination?
Laboratory 7: which verdicts may cross between representations?

These questions constrain one another without becoming the same question. A correct rendering test cannot repair missing candidate coverage, and a complete local exclusion cannot authorize transport without the requisite relation.

## 4. A typed discovery calculus

**Definition 4.1 (source problem).** A source problem is a tuple P = (D, C, H, G), where D is the declared domain of candidate objects, C : D → {0, 1} the counterexample predicate, H the constitutive hypotheses and G the precise research goal. The engine may propose a revision of P; it may not silently substitute a different problem, and P is not inferred from the engine's preferred technique.

**Definition 4.2 (rendering).** A rendering is a typed map r : A → R, A ⊆ D, with a declaration of its domain and codomain, preserved and lost information, required assumptions, available recovery relations and exceptional cases. Injectivity, invertibility and sufficiency for every claim are not presumed.

**Definition 4.3 (test).** A test is a partial decision procedure T : R → {PASS, FAIL, UNKNOWN}. PASS means the tested condition holds, not that the source candidate exists or meets all conditions. FAIL excludes a rendered state only when the test's soundness premise is established. UNKNOWN is an admissible result.

**Definition 4.4 (proof certificate).** A proof certificate is a record π = (Q, S, A, L, K, σ): Q the exact proposition, S its certified source scope, A its assumptions, L its complete dependency set, K its checker and verification evidence, σ its validation state. A certificate is admissible only when its checker succeeds, its assumptions apply, its dependency links remain valid and its scope is justified. A certificate with a necessary dependency named in an unresolved failure intake is not presented as authoritative support for publication on the barred region until a correction transaction has processed it.

**Definition 4.5 (certificate cover).** For a proposition Q and source region S, a certificate cover is a family 𝒫 = {πᵢ} of admissible certificates for Q with S ⊆ ⋃ᵢ Sᵢ, where Sᵢ is the certified scope of πᵢ. The coverage inclusion must itself be established by an admissible coverage certificate. For an infinite family, the coverage and the justification for using the family are represented in a finite, checkable proof object or another explicitly trusted proof mechanism. Enumeration does not establish coverage. Q is CERTIFIED on S only when an admissible cover proves Q throughout S, no applicable unresolved adjudication withholds the source verdict, and no applicable unresolved failure-intake barrier withholds publication. Certification does not require one certificate to cover S alone.

**Definition 4.6 (statuses).** The ledger keeps four families apart.

- *Evidence status:* PROPOSED, CHECKED_LOCAL, CERTIFIED, REFUTED, OPEN. A numerical test without a proof of exhaustive coverage cannot acquire CERTIFIED for an infinite candidate class. REFUTED is assigned only when a claim's own exact check fails or a counterexample to it is exhibited; loss of a supporting justification returns a claim to OPEN.
- *Relational classification:* DIVERGENT, CONFLICT. DIVERGENT records verdicts that disagree in their renderings while transport, identity of proposition or a common applicable source state is not established; it changes no source status. CONFLICT is admissible only under Proposition 5.8(b).
- *Adjudication state of a verdict:* NONE, HOLD_PENDING_ADJUDICATION, INVALIDATED, recorded per scope. A hold is not an invalidation. Release is an event, not a fourth state: it returns a scope to NONE and remains in provenance.
- *Publication condition:* WITHHELD_PENDING_CORRECTION, recorded per scope where an unresolved failure-intake barrier applies. It is a publication condition, not an evidence status, an adjudication state or a lifecycle state, and it changes no truth value: it assigns neither REFUTED nor OPEN to any evidence record. Effective publication status is computed from the committed evidence status, the committed adjudication status and every pending failure barrier together; it, not the committed ledger alone, is current publication authority.
- *Conflict lifecycle:* ACTIVE, DISCHARGED, HISTORICAL, recorded per scope. HISTORICAL is assigned only where no certified explanation discharges the conflict; it is a retained record of a previously established disagreement that no longer constitutes a currently active contradiction on the relevant scope; it is a provenance classification, not a fresh adjudication of the original evidence.

Every state that can differ across source scopes is a scope-indexed state. A global identifier identifies the enduring object; a scoped state identifies its current condition on a particular region. Two states of the same object may differ only on disjoint scopes, and overlapping states are refined into a common partition before any projection. A claim can therefore hold different statuses on different scopes: CERTIFIED on a finite region and OPEN globally is not contradictory. Evidential support and publishable certification are separate scoped states: a claim may be supported on S and publishable only on T ⊆ S.

Local admissibility and joint admissibility are distinct. A derivation is LOCALLY ADMISSIBLE on a scope when its checker accepts its inference steps relative to its explicitly declared assumptions, its dependency and transport obligations are recorded, and its scope is justified. Local admissibility does not establish that its assumptions are true or jointly satisfiable with those of another derivation. A family of derivations is JOINTLY ADMISSIBLE only when its combined assumptions and applicable inference conditions are established compatible on the common source scope. An ACTIVE conflict records opposing locally admissible source-level derivations whose joint admissibility is unresolved; it does not certify that both opposing conclusions are true.

**Definition 4.7 (transport bridge).** For C : D → {0, 1} and r : D → R, a total rendered predicate C_R on r(D) transports exactly when C(x) = C_R(r(x)) for all x ∈ D. For a one-sided exclusion the weaker implication C(x) ⇒ r(x) ∈ N for a necessary rendered class N can suffice, followed by a sound certificate that N is not met on the tested region. This asymmetry is recorded: necessary conditions do not become equivalent reconstructions.

**Definition 4.8 (source conflict).** A source conflict exists on a scope S when two locally admissible derivations purport to establish opposing truth values for the same source proposition at a common applicable source state in S, each through a declared transport bridge or direct source derivation. The conflict certificate establishes: (a) identity of the source proposition; (b) common applicability of the opposing verdicts; (c) individually checked inference and transport obligations relative to declared assumptions; (d) the opposing conclusions; (e) the joint assumptions whose simultaneous validity would produce a contradiction. The conflict establishes that these joint conditions cannot all hold; it does not identify which condition fails. Local admissibility is sufficient to register a conflict for adjudication. Joint admissibility is not presumed. Where assumptions are combined for certification or publication, established compatibility is required.

**Definition 4.9 (dependency exposure).** A verdict is dependency-exposed on a scope when its recorded justification on that scope relies on an assumption, verdict map or inference step participating in an unresolved certified conflict, and that dependency is relevant to the conflict's contradiction. Exposure establishes a reason for further adjudication. It does not establish that the dependency is false, that the inference is unsound or that the derivation must be discarded.

**Definition 4.10 (search state).** A search state is 𝒮 = (P, U, ℛ, Π, 𝒞, ℰ, ℒ, B): the source problem, the unresolved candidate region, the rendering registry, the certificate collection, the conflict ledger, the exposure ledger, the dependency graph and the remaining budget. It records why each continuation is material to the declared goal. It is not a proof that every imaginable transformation has been explored.

## 5. Formal results

**Proposition 5.1 (sound exclusion under coverage).** Let C ⊆ D be the true counterexample class and N ⊆ D a necessary superset, C ⊆ N. Let A ⊆ D be a tested region, and suppose an independently checked certificate proves N ∩ A = ∅. Then C ∩ A = ∅. If additionally C ⊆ A, then C = ∅.

*Proof.* C ∩ A ⊆ N ∩ A = ∅. With C ⊆ A, C = C ∩ A = ∅. □

The assertion C ⊆ A is a coverage obligation. It cannot be supplied by the fact that the search happened to enumerate A. Here A is the region being tested, not the admissible universe: in the notation of Laboratory 1, with Adm the admissible class and Surv a survivor set after lawful reductions, the global soundness requirement is C ⊆ Surv ∩ Adm and the local certificate is Surv ∩ Adm ∩ A = ∅; a global exclusion follows only if C ⊆ A, or if a cover of certified regions contains C.

**Proposition 5.2 (factorization criterion).** Let r : D → R and C : D → {0, 1}. A predicate C_R : r(D) → {0, 1} with C = C_R ∘ r exists if and only if C is constant on every fibre r⁻¹(z).

*Proof.* If C = C_R ∘ r and r(x) = r(x′), then C(x) = C_R(r(x)) = C_R(r(x′)) = C(x′). Conversely, if C is constant on fibres, C_R(z) = C(x) for any x with r(x) = z is well defined and satisfies the identity. □

This is standard mathematics. Its role here is the assignment of proof responsibility.

**Proposition 5.3 (sound one-sided exclusion through a rendering).** Let r : A → R be a typed rendering of a tested region A ⊆ D, C ⊆ D the source counterexample class and N ⊆ R a necessary rendered class. If

∀ x ∈ A, x ∈ C ⇒ r(x) ∈ N

is certified and an exact check proves r(A) ∩ N = ∅, then C ∩ A = ∅.

*Proof.* If x ∈ C ∩ A, the implication gives r(x) ∈ N, while x ∈ A gives r(x) ∈ r(A), contradicting the empty intersection. □

Neither injectivity nor two-sided factorization is required. A positive verdict about C requires stronger information: passing N is not a witness for C. With r the identity, Proposition 5.3 is the soundness of a single search step. *Corollary.* A sequence of such steps is exclusion-sound on the union of its certified regions; completeness for D requires a separately certified coverage statement, and soundness of the steps does not imply it.

**Proposition 5.4 (lossy renderings limit adjudication).** If r(x) = r(x′) but C(x) ≠ C(x′), no determinate test using only the rendering value decides C correctly for both x and x′.

*Proof.* The test receives identical input on x and x′ and returns the same value; the true values differ. □

This is an information bound, not a claim that the question is undecidable from other representations.

**Proposition 5.5 (certification by composite coverage).** Let 𝒫 be a family of admissible certificates proving Q on scopes Sᵢ, under compatible assumptions for the same source proposition, and let an admissible coverage certificate establish S ⊆ ⋃ᵢ Sᵢ. Then Q holds throughout S. If some certificates are invalidated, evidential support for Q survives exactly on the region covered by admissible surviving certificates under compatible assumptions. Publication of Q as CERTIFIED additionally requires that no applicable unresolved adjudication withholds its source verdict. A surviving certificate cover preserves mathematical support; it does not override an independently applicable conflict hold.

*Proof.* Every x ∈ S lies in some Sᵢ, and the corresponding certificate establishes Q at x. After invalidation the same argument applies to the surviving covered region; no conclusion follows for a region without admissible coverage. The coverage argument establishes evidential support. Publishable source-level certification is the conjunction of admissible coverage and clearance of applicable adjudication obligations. □

Coverage cannot combine incompatible hypotheses without a further admissibility argument.

**Proposition 5.6 (decertification without refutation).** Fix a source claim Q with a finite family of candidate certificates. Suppose a necessary dependency L of some of them is shown invalid on a scope F. Re-evaluate on F every certificate that necessarily depends on L, directly or through the transitive closure of recorded necessary dependencies, and leave the others untouched.

(a) Where no admissible cover remains, Q loses CERTIFIED and returns to OPEN, unless Q has independently been REFUTED by a counterexample or a checked proof of its negation.
(b) Where an admissible cover avoiding L remains, evidential support for Q is preserved on the region covered by the surviving admissible certificates under compatible assumptions. The original certified scope is preserved only if the surviving cover still covers that scope. Q retains publishable CERTIFIED status only where no independently applicable unresolved adjudication withholds the source-level verdict and no unresolved failure-intake barrier withholds publication.
(c) The invalidity of L alone establishes neither Q nor ¬Q.

After invalidation, the evidential support represented by the current ledger survives on the certified union of scopes covered by admissible surviving certificates under compatible assumptions. This does not assert that the proposition lacks independent proofs outside the ledger. LEDGER COMPLETENESS ≠ MATHEMATICAL COMPLETENESS.

*Proof.* Certification requires an extant admissible cover. Invalidating L defeats on F every certificate whose recorded necessary dependencies reach L, by induction along the finite acyclic dependency graph, and no other; a certificate with an independent path avoiding L keeps that path. By Proposition 5.5, the surviving certificates support Q exactly on the union of their certified scopes; this region may be a proper part of the original certified scope, and the original scope is preserved only where an admissible coverage certificate shows that the union still contains it. On any part of the original scope left uncovered, case (a) applies. If no cover remains, the certification predicate is false: a statement about evidence, not about the truth of Q. Models in which Q is true and in which Q is false are both compatible with the bare fact that L is invalid. Independent refutation, when present, is a separate warrant. The survival of an admissible certificate cover preserves mathematical support, but does not independently discharge conflict holds. Certification for publication requires both admissible surviving certificate coverage and clearance of applicable adjudication holds; neither condition substitutes for the other. □

This is a theorem about the declared certificate semantics, not a claim that a failed proof makes a proposition undecidable. It is the correction rule of Laboratory 7: correction runs back to the first failed crossing, every justified prefix remains valid on its declared domain, and repair of the failed link requires re-examination of each downstream justification that depends on it.

**Proposition 5.7 (soundness of a finite certificate ledger).** Assume that primitive checkers are sound on their declared scopes, every inference records all its premises, every certificate has a verified scope, composite coverage is certified, the dependency graph is finite and acyclic, and source-level adjudication prevents incompatible verdicts from being published together as unqualified conclusions. Then (i) every claim recorded CERTIFIED in the committed ledger is supported by admissible evidence covering its recorded scope, and removing invalid certificates cannot create a new unsupported certification; (ii) where an admitted failure certificate shows a necessary dependency of a committed certification defective and the correction is not yet committed, (i) is not available on the affected region, and publication is sound there only if effective publication withholds every region under an unresolved failure barrier.

*Proof.* (i) By induction over the dependency graph, a CERTIFIED leaf has a sound certificate, and a CERTIFIED internal node has a sound inference and certified premises. The coverage certificate extends the pointwise result to the recorded scope. Invalidation removes evidence and can only shrink the covered region; it introduces no proof path and enlarges no scope. The adjudication condition prevents an unresolved conflict from being promoted to an unqualified verdict. (ii) An admitted failure certificate establishes that a premise of (i), the soundness of a check or the validity of a recorded dependency, failed for the affected certificate, so the committed record on that region is no longer covered by (i). Withholding publication on every region under an unresolved barrier ensures that no published CERTIFIED conclusion rests on the defective dependency; the barrier makes no claim about the truth of the proposition. □

An omitted dependency, an unsound checker or a misstated scope defeats the guarantee of (i). The case that motivates correction lies outside the premises of (i): a link certified and later found invalid implies an unsound check, an omitted dependency or a misstated scope. That case is governed by Proposition 5.6, and its publication by (ii).

*Temporal scope.* Part (i) concerns certification supported by the assumptions and admissible evidence of a committed ledger snapshot whose required soundness and dependency-validity premises hold. When a later independent failure certificate defeats one of those premises, the old committed certification may remain recorded until the correction transaction commits, but it is no longer authoritative for publication on the affected region. Part (ii) governs that interval through the durable failure-intake barrier. Committed ledger state is not current publication authority.

**Proposition 5.8 (conflict is a verdict and must be adjudicated).** Let v₁ = 1 and v₂ = 0 be verdicts produced in renderings r₁ and r₂ concerning propositions P₁ and P₂.

(a) *Divergence.* If admissible transport to the source is absent, source-proposition identity is unestablished, or the relevant scopes do not share an applicable source state, the disagreement establishes no source-level conflict. The rendered verdicts retain their rendering-scoped status, and the source proposition retains the status supported by its independently admissible certificates.

(b) *Certified conflict.* Suppose both verdicts are transported through purportedly D-correct verdict maps to the same source proposition P, and there is a source state s in their common applicable scope at which they assert opposing truth values for P(s). Then the conjunction of the following is inconsistent: 1. the first verdict map is D-correct; 2. the second verdict map is D-correct; 3. the common state s belongs to D; 4. both verdicts apply to P(s). At least one fails. The conflict establishes failure of the joint admissibility conditions, not the identity of the defective component.

(c) *Local holds.* A certified conflict places its opposing verdicts under adjudication on their common applicable source scope. Further provisional holds may propagate only along recorded dependency traces connecting other verdicts to assumptions implicated in the unresolved conflict and relevant to it. Such propagation establishes exposure, not invalidity. A verdict may be invalidated only when a specific necessary dependency or inference has independently been demonstrated defective. A verdict supported by an independent admissible justification is unaffected by that conflict; its source-level verdict remains subject to adjudication against any opposing verdict on the same proposition and state. No precedence rule between certificate and counterexample is admissible without an independent proof of its correctness.

*Proof.* (a) Without admissible transport a rendered verdict establishes no source verdict; without proposition identity or a common applicable state, no contradiction P(s) ∧ ¬P(s) follows. (b) If all four hold, D-correctness of the first map yields P(s) and of the second ¬P(s). (c) The contradiction refutes the conjunction of the joint assumptions, not any one of them, and not every proposition sharing its declared domain. Provisional holds follow recorded justification dependencies; no derivation is invalidated by the contradiction alone. □

Part (b) applies unchanged when one or both verdicts are derived directly at the source, with soundness of the derivation in place of D-correctness of a map. Assumption 3 is itself among the implicated assumptions: a verdict on P(s) whose justification passes through membership of s in D is held pending adjudication, not invalidated, while a verdict on P at another state, or one derived at the source without that membership, is not. Conflict detection is therefore subject to the same locks as any other verdict: whether CONFLICT is admissible is decided by the Object, Type, Dependency, Inference and Return locks, not by the assessor who reports the disagreement. A counterexample found in a rendering refutes the source claim only when its witness is reconstructed at the source.

**Proposition 5.9 (conflict discharge and verdict release).** Let C be an ACTIVE conflict and F an admissible independent failure certificate identifying a defective joint assumption sufficient to explain C on a region S. Then C may be discharged on S, and only on S; on the rest of its scope C keeps its lifecycle state, under the same conflict identity. On every segment the classification follows the order of section 7: DISCHARGED where such a certificate explains the contradiction, otherwise ACTIVE where current locally admissible opposing evidence establishes it, otherwise HISTORICAL. Discharge does not certify the remaining assumptions or verdicts. A held verdict may be released on a region T only if every hold imposed on it on T has been cleared, no other active conflict or adjudication obligation imposes a hold on T, the verdict retains an admissible certificate cover on T, and T lies within its originally justified scope.

*Proof.* F explains the contradiction on S, which removes C there as a source of exposure. Locating one defective assumption explains why the joint assumptions cannot all hold; it does not establish that the others are correct. The remaining verdicts therefore stand on their own surviving certificates, and release depends on those and on the absence of applicable holds. □

Release is a scoped event: on T the verdict's adjudication state becomes NONE, and its states on other segments are unchanged. Release does not clear a failure barrier, and clearance of a barrier does not release a verdict; a released verdict on a region under an unresolved barrier is not published there. Release restores only the status its surviving certificates justify. It creates no certificate and does not enlarge a scope.

**Proposition 5.10 (conditional transactional preservation).** Suppose a correction proceeds in two phases. In the first, an admissible failure certificate is recorded durably as a failure intake, atomically with fail-closed publication barriers covering a certified enclosing region of the affected publications. In the second, a ledger transaction computes the transitive closure of recorded necessary dependencies of the failed component, works on a certified common scope refinement and aborts without partial commitment if any required scope operation cannot be certified, applies invalidations only under admissible scoped failure certificates, recomputes evidence from surviving certificates for every affected claim and scope, reconciles conflicts against current evidence before discharge, rebuilds holds from active conflicts with recorded traces and relevance, releases only under Proposition 5.9, and commits only after all governing invariants pass, clearing barriers only on certified eligible segments in the same commit. Suppose finally that effective publication is computed from the committed ledger together with every outstanding barrier, and that an abort rolls back staged correction changes but not the failure intake or its barriers. Then, provided its checkers, dependency records, coverage certificates, durable storage and implementation satisfy their declared assumptions, the correction preserves the ledger's certification and adjudication rules, and no conclusion in current authoritative publication rests as CERTIFIED on the defective dependency at any point after intake.

*Proof.* The closure reaches every recorded necessary dependent of the failed component, and the refinement makes every state assignment apply to a segment on which it is uniform. Invalidation removes only evidence whose necessary dependency is certified defective, on that segment. Recomputation rebuilds covers from surviving admissible certificates, so by Propositions 5.5 to 5.7 no unsupported certification arises. Reconciliation classifies a conflict only under Definition 4.8, so by Proposition 5.8 no conflict is registered without its conditions. Holds require a trace and a relevance certificate, and release follows Proposition 5.9. Validation precedes commitment, and an uncertifiable scope operation aborts the transaction, so a violated invariant or an unresolved scope obligation leaves the prior ledger in place. The intake and its barriers are committed before any correction step and are not part of the second phase, so an abort leaves them in force; the rollback restores the prior ledger, not the validity of the dependency already established defective. Because effective publication reads every outstanding barrier, the prior ledger is never presented as unqualified current authority on a barred region, and by Proposition 5.7(ii) publication there is sound. A barrier clears only within a validated commit, on certified segments, so clearance and the corrected publication status become authoritative together. □

This is a conditional specification result, not the verification of an implementation. It does not claim that an aborted correction has completed any dependency invalidation. The publication guarantee concerns current authoritative publication governed by the effective-publication gate; it does not claim retroactive alteration, withdrawal or control of previously exported, independently stored or cached copies. The gate withholds the affected regions immediately after durable failure intake, including while Phase B is incomplete and after it aborts.

## 6. Countermodels

**Countermodel A (search failure is not exclusion).** Let D be the positive integers and C = {10¹⁰⁰}. A search below one million finds no counterexample. The search is correct on its region; the global conclusion C = ∅ is false. Laboratory 1 requires the missing coverage proof.

**Countermodel B (a correct rendering test may not transport).** Let D = {0, 1}, r(0) = r(1) = z and C(x) = x. A test on z cannot determine both C(0) and C(1). Laboratory 7 blocks the return because C is not constant on the fibre.

**Countermodel C (recovery does not mean passage).** A substitution may reconstruct the original parameters but fail to preserve integrality, parity, primitivity or the equation required for the next step. Laboratory 4 keeps the recovered representation useful without calling it a completed descent.

**Countermodel D (an available test is not necessary).** After a claim is certified on its declared domain, infinitely many further congruences remain available. Their availability creates no obligation to compute them.

**Countermodel E (assumption loss).** The condition gcd(X, y) | 2 is weaker than gcd(x, y) = 1 with X = 2x + y. For X = y = 2 the weaker condition holds, yet X⁴ + 10X²y² + 5y⁴ = 256, whose 2-adic valuation is 8, not 4. A conclusion that relies on the stronger condition cannot be transported on the weaker one; the dependency must stay attached to the claim.

**Countermodel F (a broken bridge is not a counterexample).** In section 8 a false congruence withdraws the exclusion of a branch and the reduction chain built on it. Neither becomes false; both return to OPEN. Marking them REFUTED would discard conclusions that may hold by another route. This mirrors Countermodel A: there, ignorance was promoted to exclusion; here, lost justification would be promoted to disproof.

## 7. Conflict lifecycle and correction semantics

The ledger distinguishes three facts. *Historical disagreement:* two recorded derivations once asserted incompatible verdicts. *Active conflict:* currently locally admissible opposing evidence applies to the same source proposition and state. *Discharged conflict:* an admissible failure certificate explains the recorded contradiction on a declared scope.

**Reconciliation.** Reconciliation operates on current locally admissible evidence. A conflict is ACTIVE only where both opposing verdicts remain supported by currently locally admissible derivations and their source-level conditions hold. The lifecycle rule applies only to registered conflicts. A disagreement is registered only if it meets the source-conflict conditions; an unregistered proposal receives no lifecycle state, whatever failure certificate explains it. On each registered conflict identity and certified scope segment one rule classifies the lifecycle state, in this order: first, if an admissible independent failure certificate identifies a defective joint assumption sufficient to explain the recorded contradiction on that segment, the conflict is DISCHARGED; second, otherwise, if currently locally admissible opposing source-level evidence remains and all conflict conditions are satisfied, it is ACTIVE; third, otherwise, if the conflict was previously recorded, it is HISTORICAL. A newly proposed disagreement that fails the source-conflict conditions is not registered as a source conflict. Certified explanatory failure therefore takes precedence over mere loss of current opposing evidence: a conflict whose supporting derivation is invalidated by a failure certificate that explains the contradiction is DISCHARGED, not HISTORICAL. Loss of applicability without a sufficient explanatory failure certificate yields HISTORICAL, and HISTORICAL is not a substitute for DISCHARGED. Neither DISCHARGED nor HISTORICAL imposes a current hold, and DISCHARGED does not certify the surviving verdicts.

**Current status is derived, not inherited.** Historical provenance is preserved, but historical status has no authority to impose present adjudication. A conflict may be ACTIVE only where currently locally admissible opposing evidence establishes the contradiction. A conflict may be DISCHARGED only where an admissible certificate explains the contradiction. Otherwise the previous conflict is retained as HISTORICAL.

HISTORICAL ≠ ACTIVE
INAPPLICABILITY ≠ DISCHARGE
SURVIVING EVIDENCE ≠ PUBLISHABLE VERDICT

**Partial scopes.** A conflict may be discharged on one region and remain active elsewhere. Lifecycle status is scope-indexed, and no single global status may erase an unresolved remainder. Lifecycle states are recorded as segments under one stable conflict identity; the identity is not duplicated when its scope is partitioned. For a fixed conflict, the ACTIVE, DISCHARGED and HISTORICAL scopes are pairwise disjoint, and their union is the currently represented conflict-history scope. A partial discharge changes the lifecycle state only on the certified discharge region; the remainder stays ACTIVE wherever current opposing evidence still establishes the conflict.

**Partition normalization.** Before any lifecycle or source-status projection, a common scope refinement is constructed, partitioned at every boundary where certificate applicability, dependency validity, transport validity, source-state applicability, opposing evidence, conflict lifecycle, failure-certificate coverage, direct participation, propagated exposure or hold applicability changes. The segments are mutually disjoint, jointly exhaustive for the affected region, traceable to their original scopes and produced by certified scope operations. The scope algebra must provide certified intersection, difference, emptiness and coverage; arbitrary symbolic regions are not assumed to be comparable by an unverified algorithm. Where a scope operation required for an affected authoritative state transition cannot be certified, the entire correction transaction is aborted and rolled back: the previously committed ledger state stands, the unresolved scope obligation is recorded in a separate diagnostic report, and no release, discharge, source-status publication or partial commitment occurs. No partition is manufactured by heuristic inference. Independently certified partial transactions are outside the present specification.

**Transitive dependency closure.** A certified failure may affect more than its immediate dependents. Starting from the failed dependency L, the closure collects every derivation path necessarily dependent on L, every certificate cover containing an affected path, every source claim whose admissible support may change, every verdict whose source-level applicability may change, every conflict whose opposing evidence may change, and every exposure record and hold derived from those conflicts, and continues until no further affected object or scoped state is found. The closure runs over recorded necessary dependencies, not descriptive associations. An independent alternative derivation is unaffected unless it has its own certified dependency on the failed component. The closure computation is itself validated against the complete recorded dependency graph.

**Reinstatement.** A historical conflict becomes ACTIVE again only when currently locally admissible opposing evidence is re-established, with fresh verification of source identity, transport, scope and supporting certificates. The historical record alone is insufficient.

**Participation and propagation.** A verdict may participate directly in one conflict and be dependency-exposed to another. Direct participation follows from membership in a certified opposing pair. Dependency propagation requires a recorded trace and a relevance certificate. The two relations are recorded and counted separately, and no aggregate exposure count is admissible without an auditable conflict-to-verdict trace.

**Relevance.** A recorded dependency path shows that a verdict relies on an assumption; it does not by itself show that an unresolved conflict justifies withholding that verdict. For a conflict C and a verdict V, a propagated hold requires: C is an active certified conflict; an assumption A is implicated in C; V necessarily depends on A on the affected scope; A is relevant to the unresolved contradiction, in that failure of A remains an admissible explanation of C; and the path and the relevance justification are recorded. A sufficient relevance witness is membership of A in an admissibly established minimal inconsistent assumption set for C. Minimality is sufficient, not universally necessary; other sound relevance certificates may be admitted if explicitly specified.

**Failure intake and publication barriers.** When an independent failure certificate is admitted, the established failure is recorded durably as a failure intake before any scope refinement, invalidation or reconciliation is attempted, and a publication barrier is installed atomically with it. The intake does not invalidate downstream derivations: it establishes that a certified dependency failure requires correction and that potentially affected published conclusions cannot be treated as unqualified CERTIFIED conclusions until their surviving support has been checked. The barrier is fail-closed. Its scope is the certified affected publication region where that can be established; otherwise the smallest independently certified enclosing region available; otherwise the affected parent claim's entire previously published scope. It is a temporary restriction on publication, not an assertion that every certificate or derivation on that region is defective, and it does not infer that an independent alternative proof path has failed. A barrier is never narrowed by heuristic scope subtraction; it may be narrowed or cleared only on independently certified scope segments, after a successful correction transaction has processed all affected necessary dependency paths, recomputed surviving coverage, reconciled every applicable conflict, evaluated all remaining holds and established the publication conditions on a segment lying within the originally justified scope. Clearance and the corrected publication status become authoritative atomically; unresolved remainders stay withheld. From durable intake onward the effective-publication gate withholds the barred region, whether the correction is running, incomplete or aborted. A barrier is not cleared because a correction stopped, a conflict was discharged or an alternative derivation was found. If the durable intake cannot be completed, acceptance of the failure is not acknowledged, and previously published output is treated as unverified against the reported failure until intake and publication safety are resolved.

FAILURE INTAKE ≠ COMPLETED INVALIDATION
FAILURE INTAKE ≠ SOURCE-CLAIM REFUTATION
PUBLICATION BARRIER ≠ CONFLICT HOLD
BARRIER CLEARANCE ≠ VERDICT RELEASE
BARRIER CLEARANCE ≠ NEW CERTIFICATION
COMMITTED LEDGER STATE ≠ CURRENT PUBLICATION AUTHORITY

**Failure, discharge and release.** A dependency is established defective only when an admissible independent check shows that the premise is false, the verdict map is incorrect on the applicable domain, or the inference step is unsound. Invalidation then applies to that dependency and to derivations that necessarily rely on it within the failure scope; an independent derivation that avoids it is preserved. Discharge removes a conflict as an unresolved source of exposure without establishing the correctness of the remaining assumptions. A hold is released only when every conflict imposing it has been discharged or otherwise resolved, the verdict has no other active hold, and its own admissibility conditions are satisfied on the scope being restored.

## 8. Worked diagnostic: Fermat exponent five

An exploratory study begins from a hypothetical primitive signed solution a⁵ + b⁵ = c⁵ and derives cyclotomic and quadratic-field constraints. Under its declared hypotheses, with X = 2x + y and gcd(x, y) = 1, it obtains the coefficient equation

16·5⁶·m¹⁰ = y·F(X, y),  F(X, y) = X⁴ + 10X²y² + 5y⁴.

The engine is applied to this record. Nothing here proves Fermat's Last Theorem or adds number theory: the case tests correction discipline.

**Proposed substitutions.** The exploration introduces variables u and v by

m = uv,  y = 5⁶v¹⁰.

Substitution gives 16·5⁶·(uv)¹⁰ = 5⁶·v¹⁰·F(X, 5⁶v¹⁰), and for v ≠ 0 cancellation yields

F(X, 5⁶v¹⁰) = 16u¹⁰.

The manipulation is exact under the stated substitutions. It is not a certificate for its own applicability. Five obligations remain OPEN until established by source-level certificates: A, whether m = uv is a definition, a derived identity or an additional constraint; B, whether y = 5⁶v¹⁰ is justified on the full claimed candidate domain; C, whether u and v keep consistent meanings throughout the derivation; D, whether v ≠ 0 is established wherever cancellation is used; E, whether the normalized equation is used only as a necessary condition or promoted to an equivalent characterization.

**The modular correction.** The exploration asserted the exclusion of a branch from a reduction modulo 11 with y ≡ 5 (mod 11). There 10y² ≡ 8 and 5y⁴ ≡ 1 (mod 11), so

F(X, y) ≡ X⁴ + 8X² + 1 (mod 11).

The constant term 4 used in the exploration is wrong. For X ≡ 2 the value is 5 (mod 11), compatible with 16u¹⁰ ≡ 5 (mod 11) when 11 ∤ u. The asserted exclusion therefore loses its certificate.

**The ledger response.** The erroneous congruence is REFUTED by its own exact check. The exclusion that depended on it returns to OPEN, as does the reduction chain built on the exclusion. The corrected congruence and the coefficient equation, which do not depend on the error, keep their status. The finite search of Countermodel A passes on its region and leaves the global claim OPEN. Laboratory 1 withdraws the unsupported exclusion; Laboratory 7 withdraws the dependent source verdicts while preserving independently admissible results; Laboratory 4 releases the invalid branch conclusion without discarding the investigation and permits continuation only with a material next test.

## 9. Engine architecture

**Module A, object registry.** Stores source problems, domains, quantifiers, candidate classes and constitutive assumptions, and prevents replacement of the question without an explicit revision.

**Module B, representation generator.** Proposes substitutions, factorizations, norms, quotient maps, embeddings, symmetry reductions and alternative encodings, each with typed domain and codomain and an information-loss declaration.

**Module C, exact checker.** Uses symbolic algebra, finite modular computation, algebraic-number algorithms, SMT solving and proof assistants as appropriate. A finite test is recorded with its finite scope; a formally checked proof receives the stronger status only when its assumptions and statement match the source obligation.

**Module D, negative-simplex ledger (Laboratory 1).** Records excluded regions, necessary-condition bridges, soundness and coverage certificates, unresolved regions, and the difference between unobserved and impossible.

**Module E, transformation and continuation controller (Laboratory 4).** Checks reconstruction conditions, releases disproved hypotheses, demands explicit invariants and interfaces for passage, distinguishes optional from material continuation, and ends bounded searches once their governing obligations are discharged; each termination is local to its obligation.

**Module F, verdict-transport gate (Laboratory 7).** Applies the seven locks. Where the source claim does not factor through a rendering, it refuses a global verdict and returns UNKNOWN or a rendering-scoped statement.

**Module G, provenance and correction.** Keeps a directed acyclic graph of assumptions and inferences, certificate covers, failure certificates, active and historical conflicts, exposure records and release events. When a premise fails, descendants lose only the certification that passed through it.

**Module H, materiality-aware search.** Ranks proposed tests by expected independent discrimination, cost and relevance to the unresolved claim. The ranking is a heuristic and certifies nothing.

**Module I, transactional adjudicator.** Records failure intakes and installs publication barriers durably before correction; then stages evidence changes, reconciles conflicts, recalculates holds, validates invariants and commits the resulting ledger state, with any barrier clearance, atomically. It computes effective publication from the committed ledger and every outstanding barrier.

## 10. Reference ledger contract

The following records are a proposed interface, not a description of an implementation.

```
SCOPED STATE RECORD
    state_id
    parent_object_id
    source_proposition
    source_scope
    source_state_conditions
    evidence_status
    adjudication_state
    lifecycle_state
    supporting_certificate_ids
    applicable_failure_certificate_ids
    active_hold_ids
    provenance
    transaction_version
```

Only the fields relevant to the parent object's type are populated. The parent object is stable; the state record is scoped. Two state records for the same parent may carry different statuses only on disjoint scopes; overlapping records are refined into a common partition before final projection, and no two authoritative states for the same object may contradict each other on the same scope.

```
CLAIM RECORD
    claim_id
    proposition
    source_object
    domain
    assumptions
    rendering_registry
    bridge_direction
    proof_paths
    scoped_evidence_states
    scoped_publication_states
    scoped_counterexamples
    unresolved_scope
    stop_reason
```

bridge_direction records, for each registered rendering, whether its transport bridge is exact or necessary-only (Definition 4.7). A necessary-only bridge licenses exclusion and never equivalence (invariant B3).

Evidential support and publishable certification remain distinct. An admissible certificate cover may establish support on S while an active adjudication hold prevents publication on part of S, so a claim may have supported_scope = S and publishable_scope = T with T ⊆ S. No status projection may silently identify the two regions.

```
CERTIFICATE RECORD
    certificate_id
    proposition_id
    scope
    assumptions
    dependencies
    checker
    verification_result
    admissibility_status
    failure_certificate
```

```
CONFLICT RECORD
    conflict_id
    source_proposition
    opposing_verdict_ids
    original_common_scope
    joint_assumptions
    conflict_certificate
    scoped_lifecycle_states
    failure_certificates
    discharge_justifications
    historical_provenance

CONFLICT SEGMENT
    conflict_id
    segment_id
    applicable_scope
    lifecycle_state
    supporting_verdict_evidence
    applicable_failure_certificate
    discharge_justification
    transaction_version

LIFECYCLE STATES
    ACTIVE
    DISCHARGED
    HISTORICAL
```

For a fixed conflict identity the ACTIVE, DISCHARGED and HISTORICAL scopes are pairwise disjoint and their union equals the currently represented conflict-history scope. Segment identifiers are subordinate to the stable conflict identity, which is not duplicated when the scope is partitioned.

```
EXPOSURE RECORD
    exposure_id
    conflict_id
    exposed_verdict_id
    exposure_kind
    implicated_dependency
    dependency_path
    conflict_assumption_set
    relevance_certificate
    applicable_source_state
    applicable_scope
    hold_justification

EXPOSURE KINDS
    DIRECT_PARTICIPATION
    DEPENDENCY_PROPAGATION
```

```
VERDICT RECORD
    verdict_id
    source_proposition
    original_justified_scope
    rendering_id
    derivation_certificates
    transport_certificates
    domain_membership_dependencies
    verdict_map_dependencies
    inference_dependencies
    scoped_evidence_states
    scoped_adjudication_states
    scoped_active_hold_ids
    scoped_invalidation_records
    scoped_release_events

ADJUDICATION STATES
    NONE
    HOLD_PENDING_ADJUDICATION
    INVALIDATED

RELEASE EVENT
    event_type: VERDICT_RELEASED
    verdict_id
    discharged_conflict_ids
    cleared_hold_ids
    admissibility_check
    restored_status
    restored_scope
```

```
FAILURE_INTAKE
    failure_id
    failure_certificate_id
    failed_dependency_id
    certified_failure_scope
    affected_publication_candidates
    dependency_trace_references
    intake_validation
    correction_transaction_id
    correction_status
    publication_barrier_status
    provenance

PUBLICATION BARRIER
    barrier_id
    failure_id
    affected_object_id
    withheld_scope
    scope_basis_certificate
    dependency_relationship
    unresolved_correction_obligation
    clearance_status
    provenance

EFFECTIVE PUBLICATION STATE
    object_id
    scope
    committed_evidence_status
    committed_adjudication_status
    pending_failure_barrier
    effective_publication_status
```

Each barrier identifies the admitted failure, the affected claim or verdict, the publication scope withheld, the certified basis for that scope, its dependency relationship, its unresolved correction obligation and its current clearance status, with stable object identities and full provenance. Failure barriers are kept distinct from evidence statuses, verdict adjudication states, conflict lifecycle states, exposure records and release events. In current authoritative publication, a claim is published as CERTIFIED on a scope only where an admissible certificate cover supports it, no applicable active adjudication hold withholds the verdict, no applicable unresolved failure-intake barrier withholds publication, and all source-scope and transport obligations remain satisfied; otherwise its effective publication status there is WITHHELD_PENDING_CORRECTION, or the status its evidence and adjudication states determine.

A verdict may be INVALIDATED on S1, held on S2 and released on S3, provided S1, S2 and S3 are disjoint. Release is an event, not a permanent fourth adjudication state: after release the adjudication state is NONE on the released scope, the release event remains in provenance, and the surviving evidence decides whether the source verdict is publishable there. No release enlarges the original justified scope. The adjudication state is recorded separately from the claim status. A hold does not erase the original certificate, and an invalidation requires an admissible failure certificate. Each hold is an exposure record; a propagated hold shows the conflict, the implicated dependency, the exposed verdict, the dependency path, the applicable source state and scope, and the hold justification. Each invalidation records the failure certificate, the failed dependency, the affected derivation, the path, the failure scope and the reason. Each discharge records the conflict, the failure certificate, the identified failure, the failure scope and the justification. Suspension and holds follow recorded justification dependencies, not descriptive association: sharing a domain or a proposition does not establish dependency, and a conflict at one state does not by itself affect verdicts at other states.

**Publication.** A ledger state or a document derived from it is constructed and validated in memory and published only after all required assertions succeed: a temporary file is created in the destination directory, the complete validated output is written, flushed and synchronized, and the destination is replaced atomically. If validation or writing fails, the previously published state is unchanged. Atomic replacement assumes filesystem support and does not by itself make directory metadata crash-durable. A record-boundary schema check establishes the declared record structure, not the absence of every semantic conflict elsewhere; a passed schema check is not a completed semantic audit.

## 11. Correction transaction

The following is a normative specification in pseudocode.

```
CORRECTION TRANSACTION

    on independent_failure_certificate F:

        PHASE A, FAILURE INTAKE AND PUBLICATION SAFETY

        validate F against:

            trusted checker
            failed dependency
            failure scope
            declared source states
            dependency identity

        if F is inadmissible:

            record failed verification

            do not acknowledge acceptance of F

            stop

        determine the certified failure scope

        establish the conservative affected
        publication boundary:

            from recorded dependency traces
            of published conclusions

            if exact affected publication scopes
               cannot be certified:

                use the smallest independently
                certified enclosing region

            if no narrower enclosing region
               can be certified:

                use the affected parent claim's
                entire previously published scope

            never narrow by heuristic
            scope subtraction

        atomically record FAILURE_INTAKE
        and install its publication barriers

        if the durable intake cannot be completed:

            do not acknowledge acceptance of F

            treat previously published output
            as unverified against F

            stop

        PHASE B, ATOMIC CORRECTION

        begin atomic ledger transaction


        compute the transitive dependency
        closure of the failed dependency:

            derivation paths necessarily
            dependent on it
            certificate covers containing
            affected paths
            source claims whose admissible
            support may change
            verdicts whose source-level
            applicability may change
            conflicts whose opposing
            evidence may change
            exposure records and holds
            derived from those conflicts

            continue until no further affected
            object or scoped state is found

        construct a certified common scope
        refinement of the affected region

        if any scope operation required for
           an affected authoritative state
           transition cannot be certified:

            abort the entire correction transaction

            roll back all staged changes

            preserve the previously committed
            ledger state

            record the unresolved scope obligation
            in a separate diagnostic report

            perform no release, discharge,
            source-status publication or
            partial commitment

            preserve the failure-intake record
            and its publication barriers

            do not publish the old certification
            as unqualified current authority

            stop transaction

        for each derivation path P in the closure:

            if P necessarily depends on the
               failed dependency on a segment
               within the failure scope:

                invalidate P on that segment only

            else:

                preserve P and its original
                certificate and scope

        for each affected claim Q and segment S:

            invoke:

                source_evidence_recomputation(
                    Q,
                    S
                )

            reconstruct admissible certificate
            covers from the staged evidence

        invoke:

            reconcile_conflict_lifecycle(
                affected conflicts and proposals,
                certified refinement
            )

        reconstruct direct participation

        reconstruct dependency propagation
        using necessary traces and
        relevance certificates

        calculate scoped active holds

        for each held verdict V and segment S:

            if every hold on V on S has cleared
               and admissible evidence for V
               survives on S
               and S lies within V's original
               justified scope:

                record VERDICT_RELEASED on S

                set V's adjudication state
                on S to NONE

                create no new certificate

        recompute scoped source-level
        publication status

        determine barrier clearance on each
        certified segment where every
        clearance condition holds

        recompute certified exclusions
        and unresolved candidate regions

        validate:

            scope partition consistency
            dependency closure completeness
            certificate-cover correctness
            lifecycle exclusivity
            hold provenance
            release eligibility
            original scope preservation
            absence of unsupported certification
            barrier clearance eligibility
            all governing invariants

        if all validations pass:

            commit transaction atomically,
            with barrier clearance on the
            eligible segments in the same commit

        else:

            roll back staged correction changes

            preserve prior ledger state

            preserve the failure-intake record
            and its publication barriers

            record the unresolved obligation

            report failed validation


    on reconcile_conflict_lifecycle(conflicts, refinement):

        preserve distinct conflict identities
        for distinct opposing verdict pairs

        preserve source proposition,
        source state, applicable scope
        and complete provenance

        record lifecycle states as segments
        of the certified refinement under
        the stable conflict identity

        include:

            previously recorded conflicts
            newly proposed conflicts
            currently surviving evidence
            admissible failure certificates

        partition each conflict's scope
        wherever evidence applicability,
        source identity, dependency validity
        or failure-certificate coverage differs

        for each conflict C and scope S:

            evaluate current opposing evidence

            verify:

                proposition identity
                common applicable source state
                admissible source transport
                or direct source derivation
                required inference locks
                certificate applicability
                surviving dependencies

            determine whether an admissible
            independent failure certificate
            identifies a defective joint
            assumption sufficient to explain
            the recorded contradiction on S

            if such a failure certificate exists:

                classify C as DISCHARGED on S

                record:

                    conflict_id
                    opposing_verdict_ids
                    failure_certificate
                    identified_failure
                    certified_failure_scope
                    discharge_justification

                do not impose an active hold
                from C on S

            else if both opposing verdicts
                    remain currently supported
                    and all source-conflict
                    conditions are satisfied:

                classify C as ACTIVE on S

                retain direct participation

                permit propagated exposure
                only with necessary dependency
                traces and relevance certificates

            else if C was previously recorded:

                classify C as HISTORICAL on S

                preserve provenance

                remove its authority to impose
                current holds on S

                do not misclassify loss of
                applicability as discharge

            else:

                do not register a source conflict

                retain DIVERGENT where
                rendering disagreement exists
                without established source conflict

        preserve unresolved ACTIVE remainders
        on their exact applicable scopes

        ensure that ACTIVE, DISCHARGED
        and HISTORICAL are mutually exclusive
        for each conflict identity and scope

        ensure that a discharged conflict
        cannot be reactivated merely from
        historical evidence

        permit reactivation only through
        newly verified current opposing evidence
        and applicable source-conflict conditions

        complete reconciliation before
        rebuilding exposure or hold records


    on source_evidence_recomputation(Q, S):

        partition S by:

            source proposition
            applicable source state
            certificate coverage
            counterexample applicability
            transport admissibility
            dependency validity

        for each resulting scope S_i:

            collect surviving admissible
            proof paths supporting Q

            collect admissible opposing
            source-level evidence

            retain the provenance of
            each independent derivation

            if opposing verdicts exist:

                check:

                    source-proposition identity
                    common applicable state
                    transport or direct
                    source derivation
                    inference dependencies
                    certificate scopes
                    required adjudication locks

                if conflict conditions pass:

                    stage ACTIVE conflict
                    with opposing verdict IDs

                    stage direct-participation
                    records for each opponent

                else:

                    stage DIVERGENT where
                    disagreement exists but
                    source conflict is absent

            stage source-evidence result

        return staged evidence and
        conflict proposals

        do not release verdicts

        do not discharge conflicts

        do not publish source statuses


    on invalidation_request(link L):

        require an admissible independent
        failure certificate for L

        if none exists:

            preserve L's validity status

            retain independently
            justified provisional holds

            record OPEN obligation

        else:

            invoke:

                independent_failure_certificate(F)


    on rendered_verdict_disagreement(V1, V2):

        begin atomic ledger transaction

        verify:

            source-proposition identity
            common applicable source state
            transport or direct derivation
            required inference locks
            applicable source scope

        if source conflict is not established:

            record DIVERGENT

            preserve rendering-scoped verdicts

            do not change source-level
            certification without an
            independent admissible basis

        else:

            stage a conflict proposal
            with the opposing verdict IDs

            submit the proposal to
            reconcile_conflict_lifecycle,
            which alone classifies it

            if reconciliation classifies
               it ACTIVE:

                record DIRECT_PARTICIPATION
                for the opposing verdicts

            rebuild affected exposure
            and hold records

            require relevance certificates
            for propagated holds

            recompute affected source-status
            projections

        validate ledger invariants

        commit atomically only if valid
```

**Reconciliation rule.** reconcile_conflict_lifecycle is the single authoritative lifecycle operation, and its three branches apply the order of section 7: DISCHARGED, then ACTIVE, then HISTORICAL. It is invoked within the failure transaction and on every conflict proposal from rendered_verdict_disagreement; no other step registers, discharges or retires a conflict. A historical conflict cannot impose a current hold. A discharged conflict cannot impose a current hold. A conflict becomes ACTIVE again only through fresh verification of current opposing evidence, source identity, transport and applicable scope. An obsolete ACTIVE label does not survive merely because no discharge certificate exists. Loss of applicability is not a certified discharge; discharge requires an admissible failure explanation.

**Order.** Within a failure transaction the governing order is a vertical sequence:

ADMISSIBLE FAILURE CERTIFICATE
↓
CERTIFIED FAILURE SCOPE
↓
CONSERVATIVE AFFECTED PUBLICATION BOUNDARY
↓
DURABLE FAILURE INTAKE AND PUBLICATION BARRIER (PHASE A, COMMITTED)
↓
TRANSITIVE DEPENDENCY CLOSURE
↓
CERTIFIED COMMON SCOPE REFINEMENT
↓
SCOPED DEPENDENCY INVALIDATION
↓
EXPLICIT SOURCE-EVIDENCE RECOMPUTATION AND COVER RECONSTRUCTION
↓
UNIFIED CONFLICT RECONCILIATION AND SCOPE-INDEXED DISCHARGE
↓
EXPOSURE RECONSTRUCTION
↓
SCOPED HOLD RECALCULATION
↓
SCOPED CONDITIONAL VERDICT RELEASE
↓
FINAL SCOPED SOURCE-STATUS PROJECTION
↓
INVARIANT VALIDATION
↓
ATOMIC COMMIT AND BARRIER CLEARANCE (PHASE B)

No discharge outside reconciliation. No release before complete reconciliation. No source-level certification from surviving evidence alone where an applicable unresolved hold remains. No state from an incomplete transaction becomes authoritative. The abort branch applies at every later step as well: if any scope operation required for an authoritative transition cannot be certified during invalidation, recomputation, reconciliation, hold calculation or release, the transaction stops, rolls back and records the unresolved obligation, and does not continue into reconciliation or final projection. A Phase B failure does not undo the committed Phase A intake or its barriers. The final projection assigns, on each segment, CERTIFIED where an admissible cover survives, no applicable hold withholds the verdict and no unresolved failure barrier withholds publication, REFUTED where an admissible source-level counterexample or a checked proof of the negation exists, and OPEN otherwise; a scope with both is a conflict candidate and is classified by reconciliation, not by projection.

**Publication rule.** Every publication reads effective publication status: the committed ledger together with every outstanding failure barrier. No ledger snapshot is published as current authority on a region under an unresolved barrier, whether or not a correction transaction is running, has aborted or has not yet begun. The rule governs current authoritative publication; it does not reach copies already exported, independently stored or cached.

## 12. Governing invariants

**G0. The governing invariant.** A conclusion is licensed by its complete dependency chain, not by the coherence of the framework in which it is expressed. A verdict is admissible only to the extent that its required dependency chain is complete and sound. In particular:

- an architecture may order the tests, but each transition needs its own justification;
- a necessary-condition bridge may transport an exclusion;
- an empty terminal receiver licenses exclusion only when the implication from candidate to receiver is established;
- a missing bridge withholds the corresponding verdict and is not a negative verdict on the target;
- a known conclusion does not repair a defective intermediate argument;
- a correction may change the status of any dependent claim.

**G0′. The preservation principle.** A conclusion can remain correct after the representation has lost the information required to justify why it is correct. The constructive target: preserve exactly the distinctions required for lawful correction and reconstruction, neither more by assumption nor less through compression.

Formal reading. Fix the declared set of lawful correction and reconstruction outcomes. A representation satisfies G0′ when it is the coarsest sufficient rendering for that set (Laboratory 7, Proposition 5.9): it separates every pair of states that some declared outcome separates (no truncation, no loss through compression), and separates no pair that every declared outcome identifies (no replication, no distinction added by assumption; minimum sufficiency of distinctions, §1 of Laboratories 4 and 7). G0 says what licenses a conclusion; G0′ says what a representation must keep for that license to remain checkable after compression and correction. Correctness without the retained justification is the separation of correctness from warrant (Laboratory 4, Definition 4.22 and Countermodel 4.24).

Exact finite instances: for verdicts under edge withdrawal, the cohomology class (Laboratory 9, Theorem 96.1); for survival under premise withdrawal, the minimal-support antichains (Laboratory 9, Proposition 104.3; Laboratory 10, Theorem 10.35); for certificate states under inclusion, the join-irreducible states (Laboratory 9, Theorem 140.1). For transaction histories, the minimum relational test family depends on the declared identity of transaction morphisms: 24 states with every history kept, 9 once independent corrections commute (Laboratory 10, Corollaries 84.2 and 86.2, §87). Witnesses of the first sentence: Laboratory 9, Proposition 99.2, Countermodels 112.1 and 137.1, Theorem 122.1; Laboratory 10, Proposition 10.40.

Scope. G0′ is well defined only relative to a declared outcome set. Relative to that set the coarsest sufficient quotient is unique (Laboratory 7, Proposition 5.9; for congruences of a declared transaction category, Laboratory 10, Proposition 74.1); an economical representation of that quotient, such as a minimum relational test family, need not be unique (Laboratory 10, Countermodel 96.2), and is unique only where the declared structure makes it so. For the full certificate architecture that set (withdrawal, reinstatement, adjudication transitions, non-monotone justification) is not yet declared, so its minimal representation is not yet defined (§18, item 11).

**A. Exclusion and coverage.**

A1. A failed search is never a global absence certificate.
A2. Each exclusion has a necessary-condition bridge and a covered region.
A3. Composite certificate coverage is permitted only with a verified scope union and compatible assumptions.
A4. Completion of one obligation is not termination of all exploration.

**B. Rendering and transport.**

B1. A lossy rendering never supplies a positive source verdict without sufficient factorization or independent witness reconstruction.
B2. An algebraically correct substitution does not establish that its variables have been consistently identified across derivations.
B3. A necessary Diophantine condition cannot be promoted to equivalence without a separate converse proof.

**C. Certificates and dependencies.**

C1. Every dependency is explicit, including integrality and parity.
C2. A broken path withdraws its authority; alternative paths are checked.
C3. REFUTED requires evidence about the proposition itself.
C4. Invalidation requires an admissible certificate identifying a specific defective dependency or inference and its applicable scope.
C5. A dependency or derivation may be invalidated only within the scope of an admissible independent failure certificate.
C6. Every hold and invalidation must carry an explicit dependency trace and justification.
C7. Preserved derivations, provisional holds and established invalidations remain distinct ledger objects.
C8. Rendering identity, domain-membership dependency, verdict-map dependency and inference dependencies remain separately typed ledger fields.
C9. Source-level status is recomputed from surviving admissible evidence, with proposition identity, transport, source state and scope checked before conflict classification.
C10. Every affected claim and scope must undergo an explicit source-evidence recomputation after certified dependency invalidation.
C11. Certified dependency invalidation must propagate through the complete recorded transitive dependency closure on the applicable scope.
C12. A surviving certificate path preserves only the mathematical support justified by its own assumptions and certified scope.

**D. Conflict and exposure.**

D1. Disagreement does not establish source conflict.
D2. Source conflict requires admissible transport, identity of proposition and a common applicable source state.
D3. Conflict identifies inconsistency in the joint admissibility conditions, not its unique cause.
D4. Historical conflict evidence does not independently establish a current active conflict.
D5. Direct conflict participation and propagated dependency exposure are distinct ledger relations and must be counted separately.
D6. Suspension follows implicated dependencies, not mere domain membership.
D7. Every propagated hold requires an auditable conflict-to-verdict dependency trace.
D8. A dependency trace does not independently establish conflict relevance.
D9. Propagated withholding requires a recorded relevance justification in addition to a necessary dependency path.
D10. Minimal inconsistent assumption membership is a sufficient relevance witness where such a minimal set is established.
D11. Uncertified exposure assignments cannot be used as established propagated holds.
D12. Every exposure record identifies the applicable source state and scope.
D13. A dependency-propagation certificate must be reconstructible from the verdict, conflict and exposure records without silently retyping one dependency class as another.
D14. Dependency exposure does not establish dependency failure.
D15. A certified conflict may justify provisional withholding of exposed verdicts, but does not independently invalidate their derivations.
D16. Independent admissible proof paths retain their certificates and original scopes. Their source-level verdicts remain subject to relational adjudication wherever opposing verdicts apply to the same proposition and source state.
D17. Conflict lifecycle states are indexed by disjoint source-scope segments under one stable conflict identity.
D18. ACTIVE, DISCHARGED and HISTORICAL are mutually exclusive on each registered conflict segment, and are assigned in the order DISCHARGED, ACTIVE, HISTORICAL. An unregistered proposal has no lifecycle state.
D19. A historical conflict may not impose a hold without fresh verification of currently applicable opposing evidence.

**E. Discharge and release.**

E1. A conflict is discharged when an admissible failure certificate identifies a defective joint assumption sufficient to explain the recorded contradiction on the applicable scope.
E2. Discharge of a conflict on one scope does not discharge its unresolved remainder.
E3. Conflict discharge removes an unresolved exposure source; it does not certify the remaining assumptions or verdicts.
E4. Loss of applicability is not a certified discharge.
E5. A verdict hold is released only when no active conflict or other obligation continues to impose it and the verdict's own admissibility conditions are satisfied.
E6. Conflict reconciliation and discharge are performed by one authoritative, scope-indexed lifecycle operation.
E7. A conflict identity has exactly one current lifecycle state on each partitioned applicable scope.
E8. Historical evidence alone cannot reactivate a discharged conflict.
E9. Verdict adjudication states are scope-indexed. No scalar status may erase a held, invalidated or released remainder.
E10. A release event records a scoped transition to adjudication state NONE; it does not constitute a new proof certificate.
E11. Partial discharge and partial release preserve all unaffected scope segments.

**F. Transaction and publication.**

F1. Dependency invalidation, source-evidence recomputation, conflict adjudication, conflict discharge and verdict release remain distinct ledger operations.
F2. Conflict reconciliation must precede hold recalculation and verdict release.
F3. Source-evidence recomputation may propose conflict changes but may not independently release verdicts or discharge conflicts.
F4. A control-flow repair creates no new mathematical certificate, expands no existing certificate scope, and does not convert provisional exposure into established failure.
F5. Ledger transactions must be committed only after all applicable invariants pass.
F6. Validation must complete before publication.
F7. A failed publication must not expose a partially written artifact.
F8. Atomic publication of a document and atomic commitment of a ledger transaction are distinct guarantees.
F9. A record-boundary schema check establishes the declared record structure, not the absence of every possible semantic conflict elsewhere in the document.
F10. A reported build digest identifies the published byte sequence; it does not independently certify mathematical validity.
F11. Surviving admissible evidence and publishable source-level certification remain separately determined.
F12. No duplicate lifecycle operation may independently override the result of authoritative conflict reconciliation.
F13. Every transaction must use a certified common scope refinement before authoritative state projection.
F14. A scoped state transition must preserve the stable identity and provenance of its parent object.
F15. A transaction must not commit if overlapping authoritative state records assign incompatible statuses to the same object and source scope.
F16. Failure to certify a scope operation required for an authoritative transition aborts the entire transaction; it neither authorizes an approximate state update nor permits partial commitment.
F17. An admitted independent failure certificate must establish a durable publication-safety barrier before corrective state transitions are attempted.
F18. Aborting a correction transaction preserves outstanding failure barriers even when all staged correction changes are rolled back.
F19. Effective publication status must incorporate both the committed ledger and every applicable unresolved failure barrier.
F20. A failure barrier may be narrowed or cleared only on independently certified scopes after the required correction and evidence checks.
F21. A failure barrier does not constitute derivation invalidation, source-claim refutation, conflict discharge or verdict release.
F22. No known-defective dependency may continue to support an unqualified published certification merely because its correction transaction aborted.

Structural non-identities:

DIVERGENCE ≠ CONFLICT
CONFLICT ≠ IDENTIFICATION OF FAILURE
SHARED DOMAIN ≠ SHARED DEPENDENCY ≠ SHARED DEFECT
FAILED PATH ≠ FAILED INDEPENDENT PATH
DERIVATION VALIDITY ≠ VERDICT COMPATIBILITY
INDEPENDENCE ≠ IMMUNITY FROM ADJUDICATION
PRESERVATION ≠ UNQUALIFIED CERTIFICATION
DEPENDENCY EXPOSURE ≠ DEPENDENCY FAILURE
PROVISIONAL HOLD ≠ INVALIDATION
CONFLICT PARTICIPATION ≠ DEPENDENCY EXPOSURE
TRACE ≠ RELEVANCE
CONFLICT DISCHARGE ≠ VERDICT RELEASE
VERDICT RELEASE ≠ NEW CERTIFICATION
RESOLVED CONTRADICTION ≠ VALIDATED REMAINDER
HISTORICAL CONFLICT ≠ ACTIVE CONTRADICTION
SCOPED CERTIFICATION ≠ GLOBAL CERTIFICATION
INAPPLICABILITY ≠ DISCHARGE
SURVIVING EVIDENCE ≠ PUBLISHABLE VERDICT
SYMBOLIC IDENTITY ≠ VARIABLE CONSISTENCY
NECESSITY ≠ EQUIVALENCE
DISAGREEMENT DOES NOT AUTHORIZE DEMOTION.
NO AGGREGATE COUNT WITHOUT A TRACE.
SUSPENSION REQUIRES A DEPENDENCY TRACE.
IDENTITY ≠ STATE
GLOBAL OBJECT ≠ GLOBAL STATUS
PARTIAL FAILURE ≠ TOTAL INVALIDATION
PARTIAL DISCHARGE ≠ GLOBAL RESOLUTION
PARTIAL RELEASE ≠ GLOBAL CERTIFICATION
CERTIFICATE SURVIVAL ≠ PUBLICATION
HOLD CLEARANCE ≠ NEW PROOF
HISTORICAL RECORD ≠ ACTIVE AUTHORITY
DEPENDENCY CLOSURE ≠ DESCRIPTIVE ASSOCIATION
TRANSACTIONAL CONSISTENCY ≠ MATHEMATICAL TRUTH
LOCAL ADMISSIBILITY ≠ JOINT ADMISSIBILITY
ACTIVE CONFLICT ≠ JOINTLY VALID OPPOSING PROOFS
DERIVATION INVALIDATION ≠ SOURCE-CLAIM REFUTATION
LOSS OF ONE PROOF PATH ≠ LOSS OF ALL CERTIFICATE COVERAGE
VERDICT HOLD ≠ EVIDENCE INVALIDATION
CLEARANCE OF A HOLD ≠ AUTOMATIC SOURCE CERTIFICATION
FAILURE INTAKE ≠ COMPLETED INVALIDATION
FAILURE INTAKE ≠ SOURCE-CLAIM REFUTATION
PUBLICATION BARRIER ≠ CONFLICT HOLD
BARRIER CLEARANCE ≠ VERDICT RELEASE
BARRIER CLEARANCE ≠ NEW CERTIFICATION
COMMITTED LEDGER STATE ≠ CURRENT PUBLICATION AUTHORITY

## 13. Conformance tests and worked results

The tests state expected behaviour. Passing them requires an implementation and reproducible execution; the worked results below are finite computations in the declared models, not a test of an implementation.

**Test A, Laboratory 1 without Laboratory 7.** A modular search may correctly exclude a rendered residue class, but without a necessary-condition bridge the source exclusion is withheld.

**Test B, Laboratory 7 without Laboratory 1.** A valid source-to-rendering bridge does not certify that every possible counterexample has been covered by the searched region.

**Test C, Laboratory 4 without Laboratory 7.** Recovering source coordinates from a transformation does not establish that a theorem about the transformed object transports to the source.

**Test D, all three.** The false modulo-11 lemma is refuted; the branch exclusion and the dependent chain return to OPEN; independent identities stay certified on their original scope; a new test is optional unless material to the unresolved obligation.

**Test E, conflict without transport.** Assessor A certifies P in one rendering and assessor B finds a counterexample in another. Until both verdicts are transported to P and apply to a common source state the record is DIVERGENT, and P keeps the status of its own certificates.

**Test F, dependency-local adjudication.** Test F is the single-state specialization of the scope-indexed semantics: each verdict and each conflict has one segment. Seven verdict records. V1: P(s) true, transported through map M1, depends on s ∈ D. V2: P(s) false, transported through map M2, depends on s ∈ D. V3: P(s) true, depends on M1 and s ∈ D. V4: P(t) true, t ≠ s, independently justified. V5: Q(s) true, independently justified. V6: P(s) true, derived directly at the source, independent of M1, M2 and s ∈ D. V7: P(s) false, derived directly at the source, independent of M1, M2 and s ∈ D.

Conflict index: K1 V1–V2, K2 V1–V7, K3 V3–V2, K4 V3–V7, K5 V6–V2, K6 V6–V7. All six require adjudication at P(s).

Direct participation: V1 = 2 (K1, K2), V2 = 3 (K1, K3, K5), V3 = 2 (K3, K4), V6 = 2 (K5, K6), V7 = 3 (K2, K4, K6); V4 and V5 participate in none.

**Declared finite assumption model.** Fix one source state s and one proposition P(s). The atomic assumptions are: M1, an admissible positive verdict map producing P(s), conditional on s ∈ D; M2, an admissible negative verdict map producing ¬P(s), conditional on s ∈ D; J6, a sound direct source derivation of P(s); J7, a sound direct source derivation of ¬P(s); d, the assumption s ∈ D. The declared inference rules are

M1 ∧ d ⇒ P(s)
M2 ∧ d ⇒ ¬P(s)
J6 ⇒ P(s)
J7 ⇒ ¬P(s)

No additional implications, dependencies, equivalences or inconsistency axioms are assumed. A set of assumptions is inconsistent precisely when these rules derive both P(s) and ¬P(s). A minimal inconsistent assumption set is an inconsistent set whose every proper subset is consistent under the declared rules. Under the declared finite model, the following are pair-relative minimal inconsistent assumption sets: K1 {M1, M2, d}; K2 {M1, d, J7}; K3 {M1, M2, d}; K4 {M1, d, J7}; K5 {J6, M2, d}; K6 {J6, J7}. Each displayed set is minimal relative to the particular opposing derivation pair represented by its conflict identity. These assignments are not a claim that each conflict has a unique minimal inconsistent assumption set, nor that the six indexed conflicts exhaust every possible inconsistent subset of the global assumption model. The distinct minimal inconsistent subsets generated by the four declared inference rules are {M1, M2, d}, {M1, d, J7}, {J6, M2, d} and {J6, J7}; their association with the six conflict identities is determined by the opposing derivations recorded for each conflict.

A relevance certificate must identify: 1. the active conflict; 2. the particular opposing derivation pair; 3. the applicable minimal inconsistent assumption set; 4. the implicated assumption; 5. its necessary dependency path to the exposed verdict; 6. the source scope on which that path applies. Minimality establishes a sufficient relevance witness under the declared finite inference model. It does not establish that the implicated assumption is false, nor that every verdict depending on it is invalid. Relevance is conflict-relative. Propagation from K5 to V1 or V3 through d is permitted because K5 has the minimal inconsistent assumption set {J6, M2, d}, d is an admissible possible explanation of K5's contradiction, V1 and V3 necessarily depend on d, and the dependency paths apply to the same certified source scope. Membership in an arbitrary inconsistent set does not establish relevance; the relevance certificate refers to the specific active conflict and its particular opposing derivations.

Propagated exposure, each with its trace and a minimality witness in this model: V1 through K3 (M1, d), K4 (M1, d) and K5 (d); V2 through K2 and K4 (d); V3 through K1 and K2 (M1, d) and K5 (d); none for V6 and V7, whose direct derivations share no dependency with a conflict they are not party to. Nothing is invalidated.

After an independent failure certificate establishing that M2 is defective on the applicable scope: V2 is INVALIDATED on the failure scope; K1, K3 and K5 are DISCHARGED, their records retained; K2, K4 and K6 remain ACTIVE. V1 is held by direct participation in K2 and by propagation from K4 (M1, d); V3 by direct participation in K4 and by propagation from K2 (M1, d); V6 by K6; V7 by K2, K4 and K6. V4 and V5 are unaffected. No verdict is released, and no source-level certification follows from discharge.

**Test G, composite certification.** Certificate A proves Q on [0, 5] and certificate B on [5, 10], and a coverage certificate establishes their union as [0, 10]. Expected: Q holds on [0, 10], subject to applicable adjudication.

**Test H, partial certificate failure.** Certificate A is invalidated on [0, 5]; B remains valid on [5, 10]. Expected, once the correction transaction has committed: certification retained on [5, 10], published there where no barrier or hold remains; the uncovered region returns to OPEN unless independently resolved.

**Test I, historical conflict.** Two admissible verdicts oppose at P(s), and the necessary derivation of one is later invalidated. Expected: the conflict is not reconstructed as ACTIVE from invalid evidence. Where an admissible failure certificate explains the contradiction, the conflict is DISCHARGED on that scope; where the derivation's loss is not so explained, the conflict is HISTORICAL there. Loss of applicability alone is not recorded as discharge, and neither state imposes a current hold.

**Test J, reinstated evidence.** A replacement admissible derivation independently re-establishes a previously invalidated verdict. Expected: conflicts are reconstructed from current evidence, not from historical labels.

**Test K, transaction failure.** An invariant check fails after evidence and conflict changes have been staged. Expected: no partial ledger publication; the prior committed state is preserved. The same holds when a scope operation required for an authoritative transition cannot be certified: the transaction aborts before any further reconciliation, release or projection, and the unresolved scope obligation is recorded in a separate diagnostic report.

Failure-intake scenario. A claim Q is published CERTIFIED on S. An admissible independent failure certificate establishes that a necessary dependency of its published certificate is defective on F ⊆ S. The failure intake is committed durably and an appropriate publication barrier is installed. The subsequent correction transaction meets an uncertifiable scope operation and aborts. Expected: no partial correction commit; the previously committed ledger preserved; the failure-intake record and the publication barrier retained; Q not presented as unqualified CERTIFIED on the barred region; unaffected independently certified regions publishable where their separation has been established; no automatic REFUTED status; no conflict discharge or verdict release; the correction obligation OPEN.

Successful retry. The scope operation is later certified, the correction transaction completes, independent surviving certificate coverage is reconstructed and all conflicts are reconciled. Expected: the barrier clears only on certified eligible segments; unresolved segments remain withheld; effective publication follows the corrected evidence and adjudication states; no certificate scope is enlarged.

**Test L, partial-scope adjudication.** A verdict V has original justified scope S = [0, 10]. Its recorded necessary derivation dependency fails on S1 = [0, 3). A separate active conflict imposes a provisional hold on S2 = [3, 7). On S3 = [7, 10], an independent admissible derivation supports V and no applicable hold remains. The certified common refinement is S1 = [0, 3), S2 = [3, 7), S3 = [7, 10].

Expected verdict-path states. On S1, V's affected derivation is INVALIDATED; no other derivation is invalidated merely because it supports the same source proposition. On S2, V is HOLD_PENDING_ADJUDICATION; its surviving evidence remains recorded, and publication is withheld on this scope. On S3, V has adjudication state NONE; its surviving admissible evidence may support publication within the originally justified scope.

Expected source-claim states. On S1, the source claim returns to OPEN only if no independent admissible certificate cover survives and no independent refutation is established; if an independent admissible cover survives on S1, the claim retains evidential support there, subject to any applicable adjudication hold. On S2, source-level publication remains withheld while the applicable hold is active. On S3, the source claim is CERTIFIED for publication only if admissible certificate coverage and all publication conditions are satisfied.

All three segments retain the same verdict_id. The original justified scope remains [0, 10]. No new mathematical certificate is created by partitioning, invalidation, hold recalculation or release. The test distinguishes derivation invalidation from source-claim refutation, loss of one proof path from loss of all certificate coverage, a verdict hold from evidence invalidation, and clearance of a hold from automatic source certification.

**Test M, partial conflict discharge.** A conflict K is ACTIVE on S = [0, 10]. An independent failure certificate explains the contradiction on F = [0, 4), and current opposing evidence remains admissible on R = [4, 10]. Expected: K DISCHARGED on [0, 4) and ACTIVE on [4, 10], under one stable conflict_id. The discharged segment imposes no active hold; the active remainder keeps its holds, subject to necessary traces and relevance. No verdict is released merely because the first segment was discharged.

**Test N, transitive decertification.** Let L → π1 → Q → π2 → R, where the arrows are necessary certificate dependencies, and let an independent failure certificate invalidate L on S. Expected: π1 loses admissibility on S; Q is recomputed on S; π2 is rechecked against the surviving support for Q; R is recomputed on S. If R has an independent certificate path avoiding L, that path is preserved. If no admissible cover remains for R on S, R returns to OPEN there. R is not marked REFUTED, and R is not left CERTIFIED merely because the failure was recorded against L rather than R.

## 14. Measuring discrimination

For a finite benchmark universe U with a certified survivor set S ⊆ U, let a new certified test eliminate E ⊆ S. The incremental exclusion gain is |E| / |S| for S nonempty. A test with E = ∅ adds no finite survivor discrimination, even if it introduces a useful representation. For infinite domains this metric is not an exhaustion or density theorem; the engine reports the finite sampling region and keeps it apart from global claims. Materiality is not reducible to immediate elimination: a transformation may enable later certificates or shorten proofs, and the controller may estimate those benefits heuristically without calling the estimate a theorem.

## 15. Research hypotheses and experimental protocol

The mathematical ingredients overlap established work in automated theorem proving, proof-carrying transformations, refinement types, abstract interpretation, constraint solving, symbolic computation, provenance tracking and counterexample-guided abstraction refinement. No priority over these techniques follows from this paper. The hypotheses are:

H1. A joint Laboratory 1 × 4 × 7 controller reduces false exclusions and unjustified transports relative to a matched baseline.
H2. Explicit dependency, coverage and fibre-aware checks improve recovery after an incorrect lemma.
H3. Materiality-aware continuation reduces redundant search without reducing valid discovery under the same budget.
H4. The architecture generalizes beyond the Fermat diagnostic to unrelated mathematical domains.

These are empirical hypotheses. The protocol compares a baseline, ordinary symbolic transformation search with standard verification, against the same search with the exclusion ledger, the continuation controller, the transport gate, certificate covers and conflict lifecycle management, under identical backends, language models if any, budgets, prompts and tasks. Benchmark families: Diophantine equations and modular obstructions; polynomial identity and factorization; finite combinatorial existence and nonexistence; algebraic structures with lossy quotient representations; synthetic tasks with hidden assumption loss; overlapping and composite certificate scopes; conflict invalidation and reinstatement. Predeclared metrics: independently verified new-to-the-run lemmas; rate of false global exclusions; rate of unjustified transports; fraction of known counterexamples recovered; computation per certified result; redundant tests and premature stops; correctness of decertification after injected errors (OPEN, not REFUTED); calibration of UNKNOWN against unsupported certainty. Each laboratory is ablated separately and in all pairs, to separate interaction effects from the contribution of one conventional safeguard. Success would be a demonstrated advantage, not a declaration of conceptual priority; failure would leave a specification without measured gains.

## 16. What the paper does not claim

- A proof of Fermat's Last Theorem, or any new theorem in number theory.
- A certified or verified implementation of any module.
- That the architecture outperforms existing systems.
- That the engine generates useful conjectures or theorems: the paper specifies the governance of exploration more completely than the generation of mathematical ideas, and the discovery component requires its own evaluation.
- That any engine test, ledger state or build certifies the constitutional architecture of the source laboratories.
- That the laboratories' responsibilities are identical to the engine modules that render them.

## 17. Status of the results

**Standard results, restated.** Proposition 5.2 is the factorization of a map through a quotient. Propositions 5.1, 5.3 and 5.4 are elementary set-theoretic and information bounds.

**Conditional results.** Propositions 5.5 to 5.10 hold under their stated premises: sound checkers, complete dependency records, certified coverage, compatible assumptions, finite acyclic graphs and a correct transaction implementation. Proposition 5.10 is a specification result; its guarantee includes durable failure intake, fail-closed barriers, rollback without barrier rollback, effective publication from committed state and pending failures, and atomic clearance, all as specified behaviour of an implementation that is not given here, and it concerns current authoritative publication, not copies previously exported, stored or cached.

**Kinds of result.** Architectural specification, conditional mathematical result, finite worked computation, executable verification and empirical performance are distinct and not interchangeable. This paper contains the first three; it contains no executable verification and no performance measurement. Tests L, M and N state expected conformance behaviour.

**Worked results.** The Test F participation, relevance and exposure assignments and the post-failure state are exact finite computations in the declared model. The modular computations of section 8 are exact.

**Governing principles.** G0 and G0′ (§12) are architectural commitments; the formal reading of G0′ applies Laboratory 7, Proposition 5.9, and its finite instances are proved in Laboratories 9 and 10.

**Open.** The five substitution obligations of section 8; relevance certificates for models other than that of Test F; a certified scope algebra; everything in section 18.

## 18. Open program

1. Formalize the interface between typed negative-homology data and the practical exclusion ledger; do not identify them by name.
2. Specify machine-checkable certificate-cover construction and coverage verification.
3. Implement scope-indexed states for claims, verdicts and conflicts, with a certified scope algebra for intersection, difference, emptiness and coverage, and a validated transitive dependency closure.
4. Verify the correction transaction in executable software, with machine-checked certificates for critical transport and exclusion claims.
5. Prove preservation theorems for each supported rendering class, with domains and exceptional cases explicit.
6. Establish an operational method for candidate generation and transformation ranking.
7. Distinguish heuristic novelty of a generated test from logical independence of its conclusion.
8. Compare against established proof assistants and automated-reasoning systems before any originality claim.
9. Discharge the substitution obligations A–E of section 8.
10. Obtain independent mathematical and software review.
11. Declare the set of lawful correction and reconstruction outcomes for the full certificate architecture (withdrawal, reinstatement, adjudication transitions, non-monotone justification), and construct its minimal sufficient representation under G0′, or prove that none exists in a stated class. The ledger transaction category and its reconstruction criteria are in Laboratory 10, §§59 to 77; the first computed minima, with independent and with shared dependencies, are in §§79 to 90.

## 19. Final result

Laboratories 1, 4 and 7 supply three separate constraints on mathematical discovery: exclusion requires certified coverage; transformation requires recoverable and admissible passage without compulsory continuation; verdict transport requires a proof connecting the rendering to the originating claim. The engine makes them executable as distinct obligations and blocks three illicit promotions, unobserved to excluded, recovered to completed and rendered verdict to source verdict, and one illicit demotion, decertified to refuted. Conflict detection is itself a verdict: disagreement does not become conflict without transport, a conflict does not identify its defect, exposure is not failure, and discharge is not release.

THE CANDIDATE IS NOT THE RENDERING.
THE TEST IS NOT THE VERDICT.
THE VERDICT IS NOT THE SOURCE WITHOUT A BRIDGE.
A BROKEN BRIDGE IS NOT A COUNTEREXAMPLE.
A HISTORICAL CONFLICT IS NOT AN ACTIVE CONTRADICTION.
A COLLECTION OF CERTIFICATES REQUIRES CERTIFIED COVERAGE.
THE NEXT STEP IS NOT OWED.

PROTECT THE TEST. NEVER THE RESULT.
