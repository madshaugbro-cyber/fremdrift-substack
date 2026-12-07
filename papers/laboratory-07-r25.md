# FREMDRIFT · Laboratory 7: Relational Adjudication

*When a Verdict May Cross*

*Lawful verdict transport*

21 NOVEMBER 2026 · STATE OPEN

By Mads Haugbro

STRUCTURAL · NON-ONTOLOGICAL · TYPE-CLEAN · CORRECTABLE · OPEN

## Abstract

Laboratory 7 studies one question: when a proposition is tested in one representation, what makes the resulting verdict admissible for the object the representation came from? A copy, a translation, a model, a lemma, a formalization or an assessor's reconstruction can each be tested soundly, and none of them is thereby the object. The laboratory calls the lawful passage of a verdict from a rendering back to its source **verdict transport**, and its study **relational adjudication**.

The paper states the responsibility, fixes its types, and gives seven obligations a transport claim must meet, each with a failure criterion. It then proves, in a declared model, what does and does not license transport: a sound local test does not; identity of object and rendering is not required; injectivity of the rendering is neither necessary nor sufficient; transport is licensed exactly when the claim about the source factors through the rendering on the declared domain. It also proves the converse bound: from a given rendering, the most informative verdict anyone can lawfully return on the source is fixed by the fibres of the rendering, so no number of assessors working on the same rendering, agreeing or disagreeing, can exceed it. A question is answerable from a rendering exactly when it is constant on those fibres, and the coarsest rendering that answers a set of claims is the partition those claims induce.

The paper further proves that justified transports compose, and a chain certified step by step needs a justification at every crossing, though a failed crossing does not by itself make the composite fail; that an unjustified verdict must be returned restricted to the rendering or as undetermined for the object; that withdrawing an unjustified verdict does not establish the opposite one; that a requirement added by the assessor makes a test unsound unless it is constitutive of the claim; that a verdict under a stipulated assumption is a verdict on a conditional claim, not on the claim; that a further test which is not material cannot change the verdict; that a determinate verdict leaves no further test material; that a comparison cannot establish one account over another whose verdict has not been justified for the same criterion; and that the failure of a chain's output does not by itself locate the failed step, nor decide the source claim. Worked instances show the same rule forbidding overreach in both directions.

Every result holds in a declared finite or typed model. Several are elementary, and three are standard results restated for this setting; they are credited as such. Nothing here certifies any particular proof, physical theory or institutional verdict, and nothing turns a possible further test into an owed one.

## Contents

1. Claims, types and test discipline
2. The responsibility
3. The six contributions and the seventh
4. Formal setting
5. What licenses transport, and what a rendering can answer
6. Returning, withdrawing, adding and stopping
7. Composition, correction and the formal interface
8. Worked instances
9. What the laboratory does not claim
10. Status of the results
11. Open program
12. Final result

Appendix A. User manual: judgment and correction
Appendix B. The generator

## 1. Claims, types and test discipline

Every claim in this paper has one of six types:

- **Architectural commitment.** What the architecture asserts. Commitments are stated, not proved.
- **Definition.** A specified mathematical object.
- **Assumption.** A premise used but not derived.
- **Theorem** (or proposition, corollary). A result that follows from definitions and assumptions. Every proof is given in full.
- **Countermodel.** A model in which an alleged universal implication fails. A countermodel defeats the implication; it does not establish the opposite one.
- **Open problem.** A construction or proof still required.

Each formal result holds in the model or class it declares. It says nothing about an actual proof, institution or physical universe unless that model is shown to apply. A formal object is never the object it represents by identity.

**Method.** The architectural commitments come from the disclosed architecture and are stated, not proved. The proofs establish their internal consequences within declared models. The models render selected relations; they do not originate the architecture, and the architecture is not derived from them. Disclosure does not make an invalid derivation valid, and validation belongs to the claim being tested.

**Test discipline.** Before any test, the object, the claim, the admissible variations, the conditions and the predictions are fixed and recorded. The target is not changed after results are seen, a failed test is not reclassified as a success, and its scope is not shifted to protect a favoured model. Changing any of the fixed items after a result is seen does not repair the old claim; it states a new claim, with its own version, which must be tested afresh. The criterion, the authority that selected it and the selector of the claim are examined along with the object; the corrector is not exempt. A correction is itself tested: which responsibility it preserves, which dependency it locates, which boundary it requires, and which error would follow from removing the distinction or from adding it. Before a verdict 0 is issued against a source, the strongest reply available from within the source's own declared system is stated and tested. Where no material failure is found, no correction is invented, and the test stops.

**Minimum sufficiency of distinctions.** A distinction is kept only when collapsing it would lose a responsibility, dependency or boundary that a claim of this paper requires, and no distinction that a claim requires is removed. Unneeded addition and unauthorized removal both fail. More distinctions are not more coherence, and no category is added to complete a pattern.

**Verdicts.** A verdict on a declared test takes one of three values: 1 (established), 0 (failed) or ⊥ (undetermined, because a required determination is unavailable). A claim is asserted only at 1; 0 establishes failure under the declared test; ⊥ establishes neither, and never becomes a provisional 1 or 0. The absence of a justification is ⊥, not 0. A ⊥ on a condition that gates an action does not permit the action: undetermined is not permission to operate.

**Reception and adjudication.** *Accept first · recover why second.* Acceptance means faithful reception of the claim as the fixed object of inquiry, without granting it an established verdict. Recovery examines its grounds and dependencies. Assertion remains governed by the declared test: only verdict 1 establishes the claim. Reception precedes adjudication; it does not replace it. The lawful sequence is: receive, fix the object, declare the claim, test, justify the transport, return the verdict. In the terms of Definition 4.4, acceptance completes σ₁ and assigns no value. Neither reception nor testimony by itself establishes knowledge (Proposition 4.8), and the rule therefore does not conflict with the test discipline: it fixes the object so that the learner's existing frame does not veto examination before the examination has begun.

**Records, not only values.** A verdict is recorded with its claim, object, rendering, assessor, justification and reason (Definition 4.4). Verdicts are indexed by the assessor who issued them, and verdicts from different assessors are not pooled except through a declared rule whose own correctness is shown (Corollary 5.11, Proposition 5.12). Three outcomes that are often run together are kept apart:

- **⊥** is a verdict on a well-typed claim whose determination is unavailable. It carries its reason: the stage at which the determination stopped, or, where the transport is justified and the assessment itself returns ⊥, transported indeterminacy.
- **Rejection** is the outcome for an expression that is not a well-typed claim of the declared space. It is not a verdict, takes no truth value, and has no positive content: rejecting an ill-typed expression asserts nothing about any well-typed claim, including its apparent negation.
- **Out of scope** is the outcome for a state outside the declared domain. A sound assessment says nothing there, and saying nothing there is not unsoundness.

## 2. The responsibility

The following are architectural commitments.

- **The seventh does not arise because six require a seventh.** It arises from an unresolved responsibility appearing between the six: when a proposition is tested in one representation, what makes the resulting verdict admissible for the originating object? Seven is not a target number; seven is the location of the new responsibility.
- **Neither the representation nor the assessor may answer by declaring itself authoritative.** A valid conclusion must be carried across the actual relation between object and representation, with its object, scope, dependencies and correction conditions preserved.
- **Relational adjudication is not a seventh theorem of the Victoria–Kayla architecture, a physical equation, or a replacement for the six laboratories.** It is the study of lawful verdict transport.
- **A structure may persist without its carrier, a proof may remain valid across several representations, and a test may be internally sound on its local object.** None of these alone establishes that a verdict about one object has lawfully become a verdict about another.

Four non-identities fence the responsibility:

- A sound local test is not valid verdict transport.
- Representational similarity is not object identity.
- Fidelity of a rendering to its source is not preservation of an inference.
- Correction of an assessor is not proof of the opposite verdict.

The added responsibility is therefore not only to recover a relation across change, but to recover the legitimacy and the bounded reach of a conclusion about that relation.

**The prohibited inference.** Let O be a fixed source object or proposition, R a rendering, copy or reconstruction of O, and T an assessment applied to R that produces a verdict v_R. The inference

T(R) = v_R, therefore T(O) = v_R

is not licensed by resemblance, shared vocabulary or the assessor's confidence. The lawful form is

O → R (rendering); R → v_R (assessment T); (O, R, T) → v_O (justified transport J).

J must establish the properties relevant to the claim being transported. It need not make O and R identical. It must show that the distinction between them does not alter the validity conditions of that particular verdict, and that the assessor can actually evaluate the rendered claim, not merely that such a claim exists.

The prohibited inference counts as committed only where further authority is actually claimed for v_R. A verdict reported as a verdict on R, with its restriction stated, commits nothing; treating such a report as an overreach is itself an error.

**Errors run in both directions.** Over-transport returns a verdict on O that the rendering does not support. Under-transport withholds from O a verdict that a declared justification does support, or reports as ⊥ what is determined. Both are failures of the return lock. The same holds for attribution: reverence that transports a source's authority to claims it has not earned, and rejection that transports a source's failure to claims it has not lost, are the same error in opposite directions.

**Four illegitimate promotions.** Each promotes a lower-typed claim into a higher-typed one without a justification, and each is blocked by a named result:

| Promotion | Lock | Blocked by |
|---|---|---|
| testimony → certainty: "X reported P" taken as P | inference | Proposition 4.8 |
| resemblance → identity: a faithful rendering taken as the object | type | Theorem 5.1, Proposition 5.4 |
| possibility → obligation: an available test taken as owed | stop | Proposition 6.5, Proposition 6.7 |
| role → authority: an assessor's position taken as correctness | dependency | Corollary 5.11, Proposition 5.12 |

**The seven locks.** A transport claim meets seven obligations. Each lock is stated with the criterion under which it fails, so that a claim can be shown to violate it.

1. **Object lock.** Identify O, the claim examined and its scope before assessing any substitute. The object lock is not a truth lock: it fixes what is being examined, not what the examination must conclude. *Fails* when the object, claim or scope recorded before the test differs from the one the verdict is returned on.
2. **Type lock.** State whether R is a verbatim copy, a translation, a model, a lemma, a formalization or an assessor's reconstruction, and which type of authority the verdict claims: epistemic (what is known), constitutive (what the claim consists of), explanatory (what accounts for it) or governing (what may be done). *Fails* when the rendering type is undeclared or misdeclared, when one authority type is converted into another without justification, or when a quantifier or modality changes in the crossing: "may" is not "will", and "all cases examined" is not "all cases".
3. **Dependency lock.** Preserve the constitutive hypotheses of the claim and reject invented requirements. *Fails* when a non-constitutive condition is added (Theorem 6.4) or a constitutive one is dropped, or when a role is taken as a justification.
4. **Inference lock.** Show why the assessment result applies across the distinction between O and R; do not presume it. *Fails* when v_R is returned on O without J (Theorem 5.1), or a report is returned as its content (Proposition 4.8).
5. **Return lock.** Deliver a verdict on the actual object, or restrict the result explicitly to R. *Fails* when the returned verdict on O is not D-correct (Definition 5.6), or when a determined verdict is withheld.
6. **Corrector lock.** Permit material difference to change the test, the transport justification or the verdict itself. *Fails* when a correction is made without a material difference (Definition 6.6), when a material difference is refused, when the corrector, its criterion or the authority that selected it is exempted from examination, or when a correction is described or acknowledged without a new record that changes the returned verdict.
7. **Stop lock.** Stop when the bounded obligation is discharged. The availability of another representation creates no new obligation. *Fails* when completion is declared before the declared completion condition is met (Countermodel 6.10), or when continuation is demanded without a material test (Countermodel 6.11).

The locks are obligations of a transport claim, not seven further responsibilities, and they do not add an operator.

**Correction.** The corrector lock is refined by four commitments. A reopening of a closed verdict is admissible only on a typed trigger: a conflict with a declared invariant, an operational failure of the claim, or a violation of its declared boundary; preference and aesthetic revision are not triggers. Correction runs against the direction of dependency and begins at the first failed link (Proposition 7.3). Correction is typed by its level: of the state estimate, of the model, of the boundary, of the receiver, of the corrector itself, or of the frame in which the claim is posed; a correction at one level is not a correction at another. And correction of a verdict is a separate, recorded act from revision of the source: returning information to a source does not revise it.

**Stopping.** The stop lock is refined by four commitments. The completion condition is declared at the outset, with the object and the claim (Definition 6.9). A lawful stop may leave ⊥ in place: an undetermined verdict is not an incomplete procedure. Handoff of the record to another assessor is a lawful stop. And the burden runs both ways: whoever demands continuation names a material test or an independently grounded obligation, and whoever stops shows that the declared completion condition is met. Availability neither obliges a further test nor forbids one.

## 3. The six contributions and the seventh

Six laboratories precede the seventh. Each has its own object, which this paper does not re-assess.

- **The Negative Simplex** asks which candidate objects are admissible and how absence or exclusion is certified.
- **The Diamond** asks what remains invariant across renderings, and whether the recovered coherence can reconstruct the structure from which the rendered Differences emerged.
- **Fermat and the Kayla Last Theorem** ask how proof obligations move across type-distinct mathematical representations.
- **The Architecture of Rose** asks when a transformation completes and a survivor remains recoverable, without requiring the old carrier to persist.
- **Navier–Stokes** exposes the error of transferring a verdict about an assessor-created reconstruction to the original claim.
- **Book XXIV** exposes the error of turning an unearned demand for a third equation into a constitutive test of a structural-unification claim.

The first four supply admissibility, crossing, proof transport and recoverable completion. The last two show what can go wrong when an assessor controls the crossing. Together they expose a responsibility not identical to any one of them: whether an assessment itself survives transport.

The seventh does not collapse the six into one theorem; their objects and evidence remain separately typed. Its necessity comes from actual substitution failures in the later laboratories and from unresolved transport questions in the earlier ones, not from numerical sequence.

**Completion and persistence.** Two commitments of the Architecture of Rose bear directly on this laboratory. A specified survivor may remain recoverable through a completed transformation without restoration of its former rendering or reversal of the transformation: completion belongs to the transformation, recoverability to the survivor, and neither entails the other. A specified relation persists through lawful variation when it is recovered after each declared variation: persistence through v_n is supported when the recovery verdict is 1 after every v_i with i ≤ n, and the test ends when no further lawful continuation of the same responsibility preserves the required constraints, or when the object of the inquiry is resolved. One recovery is not persistence, and persistence does not entail constitutional Return: Return may be required for certifying a persistence claim without being a condition of persistence itself. Laboratory 7 defines neither commitment. It adjudicates claims made about them (section 8).

**The constitutional crossing.** The architecture assigns the runtime Y → MDSL → V → Z → V → Y: Y holds the originating relation, MDSL constrains, V crosses and renders, Z bounds what V renders and recurses within its admitted window without rendering, V recovers, and Y holds the resolved relation. A formal rendering in this paper may represent one declared aspect of a V-crossing; it is never V itself, and whether it represents a concrete crossing faithfully needs its own justification (section 8).

## 4. Formal setting

The models are many-sorted: sources, renderings, claims, assessments, verdicts and justifications are different sorts, and they remain different when one data structure implements them. A rendering in this paper is the formal map of Definition 4.1, of any declared type, and returning a verdict is the return rule of Definition 4.3; neither is the constitutional rendering or Return of the architecture.

*Definition 4.1 (source, rendering and claim).* A **source space** S is a set of possible states of the source object, with a declared domain D ⊆ S that contains the actual state o; D records what is known about the source before assessment. A **rendering** is a map r : S → S_R into a rendering space S_R, with a declared type τ(r) ∈ {copy, translation, model, lemma, formalization, reconstruction}. A **source claim** is a predicate P on S, and a **rendered claim** is a predicate P_R on S_R. The claim actually at issue is P(o).

*Definition 4.2 (assessment and soundness).* An **assessment** of a rendered claim is a map T assigning to each state y ∈ r(D) a verdict T(y) ∈ {1, 0, ⊥}. T is **sound** for P_R on r(D) if T(y) = 1 implies P_R(y) and T(y) = 0 implies not P_R(y), for every y ∈ r(D). The local verdict is v_R = T(r(o)).

Soundness concerns only the rendered claim on the rendering: a sound T says nothing yet about P. An assessment that returns ⊥ everywhere is sound and uninformative; soundness is a ceiling on error, not a floor on information.

*Definition 4.3 (transport).* The rendered claim **transports** to the source claim on D through r when P(s) holds exactly when P_R(r(s)) holds, for every s ∈ D; equivalently P = P_R ∘ r on D. A **transport justification** J is a declared argument establishing this equivalence. With J, the returned verdict on O is v_O = v_R. Without J, the returned verdict on O is ⊥, and v_R is reported as a verdict on R alone.

The transport condition is required on all of D because the assessor does not know which state of D is actual; a condition that held only at o could not be checked without already knowing P(o).

*Definition 4.4 (verdict record and stages).* A **verdict record** is a tuple (P, O, D, r, τ(r), a, J, v, ρ), where a is the assessor, J the transport justification or the marker "none", v ∈ {1, 0, ⊥} the returned value and ρ the reason. A determination passes through six stages in order:

σ₁ claim declared → σ₂ claim well-typed → σ₃ test executable → σ₄ test executed → σ₅ verdict on R → σ₆ verdict transported to O.

A record whose expression fails σ₂ is a **rejection** and carries no verdict. A record that cannot proceed through σ₃, σ₄ or σ₅ carries v = ⊥ on O, with ρ naming the first stage not reached. A record that reaches σ₅ but lacks a transport justification does not reach σ₆: it carries ⊥ on O and retains v_R as a verdict on R alone, as Definition 4.3 requires. A record reaching σ₆ carries the lawfully transported verdict, which may be 1, 0 or ⊥. Two cases are therefore kept apart: **transported indeterminacy**, where the transport is justified and the assessment returns ⊥; and **unjustified transport**, where a local assessment exists but no justification licenses returning its verdict on O. Both return ⊥ on O, with different reasons, dependencies and correction conditions.

The stages separate four things that are often run together: that a claim is specified (σ₂) is not that it is testable (σ₃), that it is testable is not that it was tested (σ₄), and that it was tested is not that a verdict on the object exists (σ₆). Records are appended, never overwritten: a withdrawal is a new record that cites the one it withdraws (section 6). A record must be legible without its assessor: anything J relies on is either in the record or cited by it. A correction is executed only by such a new record, one that changes the returned value or its restriction; a description or acknowledgment of a correction that leaves the returned value unchanged is not a correction.

*Definition 4.5 (conjunction of verdicts).* For verdicts v₁, …, v_n ∈ {1, 0, ⊥}, their **conjunction** is 0 if some v_i = 0; otherwise ⊥ if some v_i = ⊥; otherwise 1.

This is the strong Kleene conjunction. The order matters: 0 is checked before ⊥.

**Proposition 4.6 (conjunction is sound).** Let T₁, …, T_n be sound for P_{R,1}, …, P_{R,n} on r(D), and let T(y) be the conjunction of T₁(y), …, T_n(y). Then T is sound for P_{R,1} ∧ … ∧ P_{R,n} on r(D). Moreover, T returns ⊥ at y only if no T_i returns 0 there.

*Proof.* If T(y) = 1, every T_i(y) = 1, so every P_{R,i}(y) holds by soundness, and so does their conjunction. If T(y) = 0, some T_i(y) = 0, so P_{R,i}(y) fails, and the conjunction fails. The final clause is the definition. ∎

An order that returns ⊥ as soon as any component is ⊥, before checking for 0, is also sound, since ⊥ is always sound, but it discards a determined failure: on the components (0, ⊥) it returns ⊥ where the conjunction is already settled at 0. That is an under-transport in the sense of section 2.

*Definition 4.7 (report and content).* Let the source space carry, alongside the state of the matter, a record of assertions: states are pairs (s, m), where m lists who asserted what. For an assessor or witness X and a claim P, the **report claim** Rep_X(P) holds at (s, m) when m records X as asserting P. The **content claim** is P, evaluated at s.

**Proposition 4.8 (a report does not transport to its content).** In general Rep_X(P) and P are independent: there is a model in which all four combinations of their truth values occur in D. Hence a verdict 1 on Rep_X(P) returns ⊥ on P unless a justification J connects the record to the matter, and a verdict on P returns nothing on Rep_X(P).

*Proof.* Let s range over {p, q} with P true at p and false at q, let m range over {m₁, m₀} with X asserting P in m₁ and not in m₀, and let D be all four pairs. Each combination of Rep_X(P) and P occurs. For any record value m₁, the fibre of the rendering (s, m) ↦ m over m₁ contains (p, m₁) and (q, m₁), on which P differs, so by Theorem 5.7 below the D-correct verdict on P from the record alone is ⊥. In the other direction, the rendering (s, m) ↦ s has fibres containing both m₁ and m₀, so the verdict on Rep_X(P) from the matter alone is ⊥. ∎

The source claim and the content claim therefore carry separate proof obligations, in both directions: establishing that X said P does not establish P, and establishing P does not establish that X said it. A report of a disclosure is, in this paper's terms, a verdict 1 on Rep and ⊥ on its content; the laboratory takes no position on the content.

*Example (an incomplete record).* A record is itself a rendering of the history of an assessment. A short verdict with no test record attached has in its fibre histories in which thorough testing occurred and histories in which none did. The claim "the assessment was adequately tested" is therefore at ⊥ from such a record (Theorem 5.7), in both directions: absence of a test record is not evidence that no test occurred, and an assessor's confidence is not evidence that testing was sufficient. Inferring either from the brevity or tone of a verdict is an over-transport, and withdrawing such an inference is a correction of the corrector.

*Definition 4.9 (comparative verdict).* Let P_A and P_B be the claims that accounts A and B, respectively, meet a criterion C. Negation of verdicts maps 1 to 0, 0 to 1 and ⊥ to ⊥. The **comparative claim** that A meets C and B does not is P_A ∧ ¬P_B, and its verdict is the conjunction (Definition 4.5) of the verdict on P_A with the negation of the verdict on P_B. A comparison is **symmetrically staged** if both verdicts are justified for the same declared criterion C: each comes from a record that reached σ₆ for the claim that its account meets C, by whatever valid procedure. Testing both accounts by the same procedure is a further, procedural discipline. It makes the shared criterion visible and is recommended, but it is not required by Proposition 4.10, since two claims can be established under one criterion by different valid procedures.

**Proposition 4.10 (a comparison needs symmetric staging).** (i) If either record did not reach σ₄, the comparative verdict is not 1. If the record on P_B did not reach σ₄, the comparative verdict is ⊥ when the verdict on P_A is 1 and 0 when it is 0. If the record on P_A did not reach σ₄, it is ⊥ when the verdict on P_B is 0 and 0 when it is 1. (ii) A record that assigns the value 1 to B's claim without reaching σ₄ violates Definition 4.4. (iii) Let A be tested against C and B against the stricter criterion C ∧ K, where K is not constitutive for C. Sound verdicts 1 on P_A and 0 on "B meets C ∧ K" combine, under Definition 4.9 applied as if both concerned C, to 1; but there is a model in which the comparative claim P_A ∧ ¬P_B is false.

*Proof.* (i) A record stopping before σ₄ carries ⊥ (Definition 4.4), and the negation of ⊥ is ⊥. By Definition 4.5, a conjunction with a conjunct at ⊥ is 0 when the other conjunct is 0 and ⊥ otherwise, and never 1. If P_B is untested, the other conjunct is the verdict on P_A. If P_A is untested, the other conjunct is the negation of the verdict on P_B, which is 0 exactly when that verdict is 1. (ii) Definition 4.4 assigns a value in {1, 0} only to a record that reaches σ₆, which lies after σ₄. (iii) Take a model with one state, at which A meets C, and B meets C but not K; such a state is possible because K is not constitutive for C (Definition 6.3). Sound tests return 1 on P_A and 0 on "B meets C ∧ K", and 1 ∧ ¬0 = 1. But B meets C, so P_B holds and P_A ∧ ¬P_B is false. ∎

An account that has been tested cannot be shown better than one that has not, and a rival's starting commitment accepted without test is a record at 1 with no test behind it. What a comparison needs is that both verdicts be justified for the same criterion; the procedures that justify them may differ. Demanding of one account what is not demanded of the other is case (iii): the extra demand is an added requirement in the sense of Theorem 6.4, imposed on one side only. Neither reputation nor novelty enters the definition. A name is not a premise, familiarity is not evidence, and an unfamiliar account does not gain by being unfamiliar.

## 5. What licenses transport, and what a rendering can answer

**Theorem 5.1 (a sound local test does not transport).** There is a model in which T is sound for P_R on r(D), v_R = 1, and P(o) is false.

*Proof.* Take S = D = {o}, S_R = {y}, r(o) = y, P_R(y) true, T(y) = 1 and P(o) false. T is sound, since T(y) = 1 and P_R(y) holds. The local verdict is 1 and the source claim fails. ∎

Soundness on the rendering is therefore not a verdict on the object. The inference T(R) = v_R, therefore T(O) = v_R, fails as soon as P_R is not the claim P carried through r. Correct logic inside the wrong boundary remains wrong.

**Theorem 5.2 (justified transport is safe).** If P = P_R ∘ r on D, T is sound for P_R on r(D), and v_R ∈ {1, 0}, then v_R is the correct verdict on P(o).

*Proof.* If v_R = 1, soundness gives P_R(r(o)), and transport gives P(o). If v_R = 0, soundness gives not P_R(r(o)), and transport gives not P(o). ∎

**Theorem 5.3 (when a transporting claim exists).** For a rendering r and a source claim P, some rendered claim P_R with P = P_R ∘ r on D exists if and only if P is constant on every set D ∩ r⁻¹(y), for y ∈ r(D).

*Proof.* If P = P_R ∘ r on D and r(s) = r(s′) with s, s′ ∈ D, then P(s) = P_R(r(s)) = P_R(r(s′)) = P(s′). Conversely, if P is constant on each D ∩ r⁻¹(y), define P_R(y) as that common value for y ∈ r(D), and arbitrarily elsewhere; then P = P_R ∘ r on D. ∎

The rendering may therefore discard anything the claim does not depend on, and must keep everything it does: transport is licensed by invariance of the claim, not by identity of object and rendering. The words need not survive; the dependencies must.

**Proposition 5.4 (injectivity is neither necessary nor sufficient).** (i) Transport can hold through a rendering that is not injective on D. (ii) Transport can fail through a rendering that is injective on D.

*Proof.* (i) Let D = {s, s′}, r(s) = r(s′) = y, P true at both, and P_R(y) true: P = P_R ∘ r on D though r identifies s and s′. (ii) Let D = {s, s′}, r injective with r(s) = y and r(s′) = y′, P true at s and false at s′, and let P_R be true at both y and y′: P_R ∘ r is true at s′ where P is false. ∎

Part (ii) is the formal content of "fidelity of a rendering is not preservation of an inference". A verbatim copy is injective, and an assessor can still test a different claim on it than the one at issue: the failure then lies in P_R, not in r. Part (i) is the content of "transport need not make O and R identical".

**Countermodel 5.5 (reconstruction).** Let the states of S record four independent conditions H₁, H₂, H₃ and H₄, let D = S, and let the source claim be P = H₁ ∧ H₂ ∧ H₃. An assessor's reconstruction adds a premise the source does not contain and tests P_R = H₁ ∧ H₂ ∧ H₃ ∧ H₄, with r the identity. At a state where H₁, H₂ and H₃ hold and H₄ fails, P holds and P_R fails. A sound assessment of P_R returns 0 there, and transporting that 0 to the source would be false. The rendering here is exact; the failure lies wholly in the claim tested (Proposition 5.4 (ii), Theorem 6.4).

Theorems 5.2 and 5.3 say when a verdict obtained on a rendered claim may cross. The next results ask the converse question: given only the rendering, what is the most that anyone can lawfully say about the source?

*Definition 5.6 (fibre and D-correct verdict).* For y ∈ r(D), the **fibre** over y is F_y = D ∩ r⁻¹(y); it is non-empty. A **verdict map** for P from r is a map A : r(D) → {1, 0, ⊥} read as returning verdicts on the source claim. A is **D-correct** if, for every s ∈ D, A(r(s)) = 1 implies P(s) and A(r(s)) = 0 implies not P(s). The **fibre verdict** T_r is the verdict map with T_r(y) = 1 if P holds on all of F_y, T_r(y) = 0 if P holds nowhere on F_y, and T_r(y) = ⊥ otherwise.

D-correctness is required at every state of D, not only at o, for the reason given after Definition 4.3. Under the hypotheses of Theorem 5.2 the map y ↦ T(y) is D-correct, since o was an arbitrary state of D in that proof.

**Theorem 5.7 (the best verdict a rendering allows).** (i) T_r is D-correct. (ii) A verdict map A is D-correct if and only if, for every y ∈ r(D), A(y) is either T_r(y) or ⊥.

*Proof.* (i) Let s ∈ D and y = r(s), so s ∈ F_y. If T_r(y) = 1, P holds on all of F_y, so P(s). If T_r(y) = 0, P holds nowhere on F_y, so not P(s).

(ii) If A(y) ∈ {T_r(y), ⊥} for every y, then A agrees with T_r wherever A returns 1 or 0, and ⊥ asserts nothing, so A is D-correct by (i). Conversely let A be D-correct and A(y) ≠ ⊥. If A(y) = 1, every s ∈ F_y has r(s) = y and A(r(s)) = 1, so P(s) by D-correctness; hence P holds on all of F_y and T_r(y) = 1. If A(y) = 0, the same argument gives that P holds nowhere on F_y, so T_r(y) = 0. ∎

T_r is the lower and upper approximation of P with respect to the partition of D into fibres: T_r(y) = 1 is the lower approximation ("P holds on the whole fibre"), and T_r(y) ≠ 0 is the upper approximation ("P holds somewhere on the fibre"). These are the approximations of rough-set theory; the theorem restates them as a bound on lawful verdicts. Two consequences are used below. First, T_r depends only on the fibres: renaming or adding values of S_R, or adding categories to the rendered vocabulary, changes nothing that can be said about P unless it changes which source states are separated. Second, an assessor can return T_r only if the assessor can determine, for the observed y, whether P is uniform on F_y; the existence of the bound is not its availability, and J must show the latter.

*Example (absolute value).* Let S = D = ℤ, r(a) = |a| and o = 3, so the observed value is 3 and F_3 = {3, −3}. For P = "a > 0", T_r(3) = ⊥: the rendering cannot answer the question, however carefully |a| is examined. For P = "a ≠ 0", T_r(3) = 1. The same rendering, at the same state, answers one question and not the other.

**Corollary 5.8 (answerability).** There is a D-correct verdict map for P from r that never returns ⊥ if and only if P is constant on every fibre, that is, if and only if some rendered claim transports P through r (Theorem 5.3). In that case the map is T_r.

*Proof.* By Theorem 5.7 (ii) a D-correct map that never returns ⊥ equals T_r everywhere, so it exists exactly when T_r never returns ⊥, which is when P is uniform on every fibre. The second equivalence is Theorem 5.3. ∎

A question is therefore answerable from a rendering exactly when it is fibre-constant. Where it is not, ⊥ is not a defect of the assessor: it is the correct verdict.

**Proposition 5.9 (the coarsest sufficient rendering).** Let C be a set of source claims, and define s ∼ s′ on D when P(s) = P(s′) for every P ∈ C. Let q : D → D/∼ be the quotient map. (i) Every P ∈ C transports through q. (ii) A rendering r transports every P ∈ C on D if and only if r(s) = r(s′) implies s ∼ s′ for s, s′ ∈ D; equivalently, if and only if q = g ∘ r on D for some map g on r(D).

*Proof.* (i) Each P ∈ C is constant on each class of ∼, which is a fibre of q; apply Theorem 5.3. (ii) By Theorem 5.3, r transports every P ∈ C exactly when each P ∈ C is constant on each fibre of r, that is, when r(s) = r(s′) implies P(s) = P(s′) for all P ∈ C, which is s ∼ s′. Given that condition, define g(y) = q(s) for any s ∈ F_y; it is well defined because all states of F_y are ∼-equivalent, and q = g ∘ r on D. Conversely, if q = g ∘ r on D and r(s) = r(s′), then q(s) = q(s′), so s ∼ s′. ∎

This is the quotient, or minimal sufficient partition, of the standard theory of sufficiency, stated for verdicts. It fixes the two ways a rendering can be wrong in size. A rendering whose fibres cross a class boundary of ∼ is a **truncation**: some claim in C becomes unanswerable (Corollary 5.8). A rendering strictly finer than ∼ is a **replication**: it is lawful, and it carries distinctions no claim in C needs. Faithfulness is therefore relative to the claim set: what must survive the rendering is the partition C induces, not the source's wording.

**A failure is a constraint.** If T_r(y) = ⊥, every rendering that transports P must separate each pair of states of F_y on which P differs: by Theorem 5.3, P is constant on the fibres of any rendering that transports it, so such a rendering cannot identify two states on which P differs. A located failure therefore supplies a necessary condition on any repair. The full target is the partition of Proposition 5.9 for the claims at issue, of which one mixed fibre reveals only part, and supplying a rendering that meets it is a separate construction with its own justification. The constraint arises only for indeterminacy induced by the rendering; a failure of assessment, justification or authorization is repaired by a better method, a new justification or an act of jurisdiction, not by a finer rendering.

**Proposition 5.10 (a sound test must discriminate).** Let T be sound for P_R on r(D). If T returns the same value v ∈ {1, 0} at every y ∈ r(D), then P_R is constant on r(D). Hence, if P_R is not constant on r(D), every sound assessment that is constant on r(D), that is, whose output does not depend on its input, returns ⊥ at every y ∈ r(D).

*Proof.* If T is constantly 1, soundness gives P_R(y) for every y ∈ r(D); if T is constantly 0, not P_R(y) for every y. For the second, a constant assessment has one value at every y ∈ r(D); by the first statement that value cannot be 1 or 0 when P_R is not constant, so it is ⊥ throughout. ∎

The proposition does not say that a constant verdict is an untested one. A rendered claim that is constant on r(D), such as one that holds at every state, can lawfully receive a constant verdict, provided that verdict is justified. Two things are therefore kept apart: a verdict that does not depend on the observed input, and a verdict unsupported by a valid assessment. The first does not entail the second. What the proposition rules out is the use of an input-independent verdict as though it discriminated where the claim varies: there it cannot be sound except at ⊥. Generic caution and generic praise fall under this rule. An objection that would be raised against any account, like approval that would be given to any, says something about the account in hand only if it is justified for every account it would be raised against, and even then it does not distinguish between them.

**Corollary 5.11 (assessments sharing one rendering).** Let T₁, …, T_n be any assessments defined on r(D), and let A be any rule that returns a verdict on P from the values T₁(y), …, T_n(y). If A is D-correct, then A(y) ∈ {T_r(y), ⊥} for every y. In particular, agreement or disagreement among assessments that all factor through r adds nothing to what r allows about P.

*Proof.* The composite y ↦ A(T₁(y), …, T_n(y)) is a verdict map on r(D). Apply Theorem 5.7 (ii). ∎

Repetition is not independence. A hundred assessors reading the same rendering separate no more source states than one, and a consensus among them on a question the rendering cannot answer is not D-correct. A soundness check defined by the rendering itself certifies soundness for the rendered claim, which is Theorem 5.1's situation, not transport. Nor does more material, passed through the same unchanged assessment, correct it: further inputs from the same rendering stay within the bound T_r, and an assessment that is unsound remains unsound however much it is given.

**Proposition 5.12 (joint renderings).** Let r₁ and r₂ be renderings of the same source with the same D, and let r = (r₁, r₂) be the joint rendering s ↦ (r₁(s), r₂(s)).

(i) For every s ∈ D, if T_{r₁}(r₁(s)) ∈ {1, 0}, then T_r(r(s)) = T_{r₁}(r₁(s)); and likewise for r₂. The joint fibre verdict can be strictly more determined than both.

(ii) If A₁ is a D-correct verdict map from r₁ and A₂ a D-correct verdict map from r₂, there is no s ∈ D with A₁(r₁(s)) = 1 and A₂(r₂(s)) = 0.

*Proof.* (i) The joint fibre of s is the intersection of its fibres under r₁ and r₂, so it is a non-empty subset of each. If P is uniform on the r₁-fibre, it is uniform with the same value on the subset. For strictness, let D = {a, b, c} with P true at a only, r₁ identifying a and b, r₂ identifying a and c, and o = a. Then T_{r₁}(r₁(a)) = ⊥ and T_{r₂}(r₂(a)) = ⊥, since each fibre contains a state where P holds and one where it fails, while the joint fibre is {a} and T_r(r(a)) = 1.

(ii) A₁(r₁(s)) = 1 gives P(s) and A₂(r₂(s)) = 0 gives not P(s). ∎

Joint renderings can add discriminating information that neither rendering provides alone. Statistical or epistemic independence is not required by the proposition, nor is it established by its proof; what matters is whether the joint rendering refines the fibres relevant to the source claim. Such refinement is not sufficient for a correct verdict: each verdict map must itself be D-correct, and an external assessor is not correct merely by being external. Part (ii) gives the diagnostic use of disagreement. When two verdicts on the same source conflict, at least one verdict map is not D-correct or the actual state lies outside the declared D. The conflict establishes that a failure exists; it does not identify which assessment failed. The same reasoning is the rendering-artifact test: if a feature appears under one rendering and disappears when the cut is moved, while D and the claim are held fixed, the feature has not been shown to belong to the source.

**Countermodel 5.13 (non-closure does not identify a source).** That a claim is undetermined from a rendering does not establish any particular hypothesis about what the rendering left out. Let a fibre F contain four states with the values (P, Q) = (1, 1), (0, 1), (1, 0) and (0, 0), where Q is a proposed hypothesis about the source, such as the existence of a particular hidden cause. Then T_r = ⊥ for P, and also T_r = ⊥ for Q. The gap in P is compatible with Q and with not Q.

A ⊥ marks where the rendering stops; it does not point to what lies beyond. Inferring from an unclosed account to a specific closing source is a transport without justification, as is inferring that no source exists. The same holds for a regress: that each boundary requires a further one establishes no particular terminus.

*Definition 5.14 (conditional verdict).* Let A be a stipulated assumption, a predicate on S. The **verdict under A** at y is the fibre verdict computed on F_y ∩ A in place of F_y. If F_y ∩ A is empty, A is inconsistent with the record at y, and the verdict under A is a rejection of A there, not a value.

**Proposition 5.15 (what a stipulation buys).** Let y ∈ r(D).

(i) If the verdict on P under A at y is 1, the fibre verdict on the claim "A implies P" at y is 1; if it is 0, the fibre verdict on "A implies not P" at y is 1.

(ii) A verdict 1 under A at y does not give a D-correct verdict 1 on P at y.

(iii) If the verdict on P₁ under A₁ and the verdict on P₂ under A₂ are both 1 at y, and F_y ∩ A₁ ∩ A₂ is non-empty, then the verdict on P₁ ∧ P₂ under A₁ ∧ A₂ at y is 1. If F_y ∩ A₁ ∩ A₂ is empty, the two conditional verdicts stand separately and do not compose.

*Proof.* (i) If P holds on all of F_y ∩ A, then every s ∈ F_y satisfies "A(s) implies P(s)", so the implication holds on all of F_y. The case of 0 is the same with not P. (ii) Let F_y = {s, s′} with A and P true at s, and A and P false at s′. The verdict under A is 1, while P fails at s′ ∈ F_y, so T_r(y) = ⊥ for P. (iii) Any state of F_y ∩ A₁ ∩ A₂ lies in F_y ∩ A₁, so P₁ holds there, and in F_y ∩ A₂, so P₂ holds there; and the set is non-empty, so the verdict under A₁ ∧ A₂ is a value, namely 1. If the set is empty, Definition 5.14 makes the joint verdict a rejection of A₁ ∧ A₂. ∎

A ⊥ cannot be filled by stipulation. A stipulated assumption does not change what is known about P; it changes the claim to "A implies P", and the verdict must be reported in that form: "1 under A". Moving the cut relocates the question; it does not answer it. Conditional verdicts compose only under assumptions that are jointly consistent with the record.

## 6. Returning, withdrawing, adding and stopping

**Proposition 6.1 (the return rule is safe).** Let T be sound for P_R on r(D). Under the return rule of Definition 4.3, every verdict in {1, 0} returned on O is correct whenever the justification J is correct, and without J the verdict returned on O is ⊥.

*Proof.* With J, Theorem 5.2 applies. Without J, Definition 4.3 returns ⊥ for O, which asserts nothing about P(o). ∎

The return lock is therefore not a loss of information: v_R is kept, typed as a verdict on R, and nothing false is said about O.

**Theorem 6.2 (withdrawal is not reversal).** Let a verdict v_R = 0 have been transported to O without justification and then withdrawn. The withdrawal establishes neither P(o) nor not P(o): the verdict on O becomes ⊥, not 1.

*Proof.* Take the data of the withdrawn assessment: a rendering r, a sound T with T(r(o)) = 0, and no transport justification. Two models fit these data. In the first, P(o) is true, as in Countermodel 5.5. In the second, P(o) is false, with P = P_R ∘ r so that the 0 was in fact correct. The data do not decide between them, so the verdict on O is ⊥ (Definition 4.3). ∎

Correcting an assessor therefore removes an unwarranted verdict; it does not prove the claim the assessor had denied. Equally, an unfaithful assessment cannot refute the original claim. Both statements are the same rule.

*Definition 6.3 (constitutive condition).* A condition K on S is **constitutive** for the claim P on D if P(s) implies K(s) for every s ∈ D. Constitutive here means logically necessary for P on D; whether K is an indispensable component of a particular presentation or derivation of P is a separate question.

**Theorem 6.4 (an added requirement).** Let K be a condition that the assessor adds to the claim, testing P ∧ K in place of P. If K is constitutive for P on D, then P ∧ K and P have the same truth value at every state of D, so a D-correct determinate verdict on either is a D-correct verdict on the other. If K is not constitutive, there is a state in D at which P holds and P ∧ K fails, so a verdict 0 on P ∧ K does not transport to P.

*Proof.* If P implies K on D, then P ∧ K = P on D, so their truth values agree at every state, and a determinate verdict correct for one is correct for the other. If K is not constitutive, there is s ∈ D with P(s) and not K(s); at s, P ∧ K fails while P holds. ∎

An unearned demand is therefore not a test of the object: a requirement becomes a boundary of the claim only by being constitutive of it, not by being asked for. A constitutive condition, conversely, may be tested, and the dependency lock does not forbid examination. P ∧ K is a different claim from P, with its own record (Proposition 6.14). Where K is constitutive, the equivalence of the two claims is not equality of assessment outputs: soundness does not make an assessment complete, and two sound assessments of P and of P ∧ K may differ where one returns ⊥.

**Proposition 6.5 (no obligation from availability).** Let a transport claim be discharged, with a verdict returned on O. The availability of a further rendering R′ of O, or of a further assessment of R, does not by itself create an obligation to perform it.

*Proof.* Obligation is a separate predicate, as in the elementary non-entailment of possibility, admissibility and obligation: in a one-state model with R′ available and admissible, the assignment with the obligation false is a model. ∎

The stop lock is the corresponding commitment: stop when the bounded obligation is discharged. Proposition 6.5 says only that availability does not oblige; the next results say which further tests could matter at all.

*Definition 6.6 (material test).* Let the **current compatible set** be a non-empty set F ⊆ D containing o, the states still compatible with the record, with current verdict v = T_F(P), the fibre verdict computed on F. A **further test** is a map t : F → Ω assigning to each state the outcome the test would produce there. For each possible outcome ω ∈ t(F), let F_ω = F ∩ t⁻¹(ω). The test is **immediately material**, or simply **material**, for P if there are possible outcomes ω and ω′ with T_{F_ω}(P) ≠ T_{F_ω′}(P). For a finite sequence of further tests t₁, …, t_m, the **joint test** is s ↦ (t₁(s), …, t_m(s)). Let a **declared procedure** Π be a set of admissible finite sequences of further tests. A test t is **instrumentally material** for P within Π if some sequence in Π contains t, has a material joint test, and has no material joint test once every occurrence of t is removed from it; the joint test of the empty sequence has a single outcome and is not material.

A test is immediately material when its result could change what is lawfully said about P. A test whose every outcome would return the same verdict is not immediately material, however informative it is about something else; it may still be instrumentally material, by refining the compatible states so that a later test in a declared procedure can decide.

**Proposition 6.7 (a non-material test cannot change the verdict).** (i) If t is not immediately material for P, then T_{F_ω}(P) = v for every possible outcome ω. (ii) Two tests, neither of them immediately material, can have a material joint test; each of them is then instrumentally material within any declared procedure containing the joint sequence.

*Proof.* Let w be the common value of T_{F_ω}(P) over ω ∈ t(F). The sets F_ω, for ω ∈ t(F), cover F, since every state of F produces some outcome. If w = 1, P holds on every F_ω and hence on F, so v = 1. If w = 0, likewise v = 0. If w = ⊥, some F_ω contains a state where P holds and a state where it fails; both lie in F, so v = ⊥. In every case w = v.

(ii) Let F = {a, b, c, d}, with P true at a and b and false at c and d. Let t₁ take one outcome on {a, d} and another on {b, c}, and let t₂ take one outcome on {a, c} and another on {b, d}. Each outcome set of t₁ and of t₂ contains a state where P holds and a state where it fails, so every outcome of either test returns ⊥, and neither is immediately material. The joint test has the outcome sets {a}, {b}, {c} and {d}, which return 1, 1, 0 and 0, so it is material. Removing t₁ from the sequence (t₁, t₂) leaves t₂, and removing t₂ leaves t₁; neither is material. The sequence (t₁, t₂) therefore witnesses instrumental materiality for each test in any declared procedure containing that sequence. ∎

Part (i) also shows that Definition 6.6 loses nothing: a test is immediately material exactly when some possible outcome would change the current verdict. If two possible outcomes give different verdicts, at least one differs from v; conversely, if some outcome gives a verdict other than v and the test were not material, all outcomes would share that verdict, contrary to part (i). A deterministic test cannot resolve a mixed compatible set to one new determinate verdict under every outcome.

**Proposition 6.8 (a determinate verdict ends materiality).** If v ∈ {1, 0}, no further test is material for P, immediately or instrumentally, within any declared procedure.

*Proof.* If v = 1, P holds on all of F, and so on every non-empty F_ω ⊆ F, giving T_{F_ω}(P) = 1 for every possible ω. The case v = 0 is the same. The joint test of any finite sequence is itself a further test on F, so by the same argument no joint test is material; and instrumental materiality requires a material joint test. ∎

Proposition 6.7 (i) concerns one test taken alone. Part (ii) shows that a test which cannot change the verdict by itself may still be a lawful step in a declared multi-stage procedure, so a test is not dismissed as idle merely because its immediate outcomes are all ⊥. Neither immediate nor instrumental materiality creates an obligation to continue (Proposition 6.5).

Correction is therefore triggered by material difference and by nothing else: a correction is not withheld where a material test is available and admissible, and not invented where none is. Materiality does not create an obligation: whether a material test is owed is a separate, explicitly grounded obligation (Proposition 6.5). When the verdict is ⊥, a material test may exist; whether it is admissible, affordable or within the declared scope is a separate question, and declining it is lawful (Proposition 6.5) provided the stop is typed correctly.

*Definition 6.9 (completion condition and stop outcomes).* A **completion condition** is a condition on the verdict record declared with the object and claim before the test, such as "a verdict in {1, 0} on P" or "every admissible material test within the declared scope performed". The completion condition also declares whether it counts only immediately material tests, or also tests that are instrumentally material within a declared procedure Π. A stop receives one primary type according to the following precedence rule. The types describe the declared procedure, not the truth of the source claim.

1. **complete**: the declared completion condition is met;
2. **handoff**: if completion has not been reached, the record, including its open items, is transferred to another declared assessor;
3. **forbidden**: if neither completion nor handoff applies, further testing required for the declared completion condition is blocked by an admissibility boundary;
4. **cannot say**: if none of the preceding applies, the verdict is ⊥ and no admissible material test remains within the declared scope, counting instrumentally material tests when the completion condition does;
5. **cessation without completion**: if none of the preceding applies, the procedure stops without meeting its declared completion condition, whether or not further admissible testing remains possible. The record retains its open obligations and carries no declaration of completion.

The precedence rule assigns one primary stop type to every cessation within the declared procedure, even where several descriptive conditions overlap. A cessation that meets none of the first four types falls under the fifth, so the typing is exhaustive. A cessation without completion is not by itself a failure of the stop lock, since availability creates no obligation (Proposition 6.5); where continuation is independently obligatory, it does not discharge that obligation.

A stop typed "cannot say", "handoff" or "cessation without completion" leaves ⊥ in place unless a separately justified source verdict has already been recorded. An undetermined verdict is not an incomplete procedure, and a complete procedure need not yield a determined verdict, if its completion condition did not require one.

**Countermodel 6.10 (premature completion).** Let D = {s, s′}, r(s) = r(s′) = y, P true at s and false at s′, o = s, and let the completion condition require a verdict in {1, 0} on O. An assessor obtains v_R = 1 from a sound test of a rendered claim and declares the procedure complete with verdict 1 on O. The fibre verdict is T_r(y) = ⊥ (Theorem 5.7), so the returned 1 is not D-correct; the completion condition was not met; and the test that separates s from s′ was material and was not performed. The stop was typed "complete" although the declared completion condition was not met.

**Countermodel 6.11 (refusal to complete).** Let F be the current compatible set with v = T_F(P) = 1, D-correctly, and let the completion condition require a verdict in {1, 0}. A demand is made for a further test t before the verdict may stand. By Proposition 6.8, t is not material, immediately or instrumentally; by Proposition 6.7 (i), every outcome of t returns 1. The completion condition is met, the demand names no material difference, and refusing to stop on that ground withholds a determined verdict: an under-transport in the sense of section 2. The countermodel concerns further tests of P. An independently authorized audit of the record, of whether J holds or whether T is sound, tests a different claim and is not excluded.

The two countermodels are the two failures of the stop lock, and each is the other's mirror.

**Proposition 6.12 (refutation without replacement).** Let the source claim be universal, P = "Φ(x) for every x ∈ X", and suppose the current compatible set F gives T_F(Φ(x₀)) = 0 for some x₀ ∈ X. Then T_F(P) = 0, whatever verdict is held on any alternative claim Q.

*Proof.* T_F(Φ(x₀)) = 0 means Φ(x₀) fails at every state of F, so P fails at every state of F, and T_F(P) = 0. The argument does not mention Q, so it holds in particular when every alternative is at ⊥. ∎

A corrector need not supply a replacement in order to refute: a single verified counterexample settles the universal claim at 0, and the absence of a better account does not restore the refuted one.

*Definition 6.13 (aporia).* An **aporia** is the state of a record in which a claim has been refuted (verdict 0) or its transport withdrawn (verdict ⊥, Theorem 6.2), and every proposed replacement is at ⊥.

An aporia is a lawful and recordable state. It is not a failure to finish, and it is not filled by adopting the least objectionable replacement. What survives a withdrawal is typed: the record of the withdrawn verdict remains, the verdict itself is withdrawn, the corrections persist, and any authority the claim had is re-derived from the corrected record rather than inherited.

**Proposition 6.14 (verdicts are per claim and per version).** (i) Holding the current compatible set F fixed, the fibre verdict on P depends only on P and F. Declaring, testing or deciding a further claim Q, including Q = P ∧ K, does not by itself change that verdict. If evidence obtained while testing Q changes F, the verdict on P must be recomputed on the updated compatible set. (ii) Let a requirement K take effect at time t_K. A verdict recorded on P before t_K remains a verdict on P; reading it as a verdict on P ∧ K is a transport without justification, and the adoption of K withdraws nothing.

*Proof.* (i) For fixed F, T_F(P) is computed from the values of P on F (Definition 5.6); Q does not enter. (ii) The record before t_K is a record on P (Definition 4.4). P ∧ K is a different predicate whenever K is not constitutive for P, and then, by Theorem 6.4, a verdict on one does not transport to the other; when K is constitutive, P ∧ K = P on D and nothing changes. ∎

A completed verdict is not an exhausted subject: a new question is a new claim with its own record, and it neither reopens nor retroactively fails the old one. Requirements are versioned and apply from their effective time. Revising a source is a separate, authorised and versioned act; it is not performed by testing the source, by returning information to it, or by adopting a requirement after the fact. By the same rule, changing the subject is not a refutation: an objection that settles a different claim Q returns a verdict on Q, and leaves the verdict on P where it was.

**Proposition 6.15 (reuse of a justification).** Let J establish P = P_R ∘ r on D. (i) If D′ ⊆ D, J establishes P = P_R ∘ r on D′. (ii) J need not establish transport on a domain D′ ⊄ D, nor for a different claim P′ ≠ P on D.

*Proof.* (i) The equivalence holds at every state of D, hence at every state of D′. (ii) For the domain: let D = {s}, D′ = {s, s′}, r(s) = r(s′) = y, P true at s and false at s′, and P_R(y) true. Transport holds on D and fails on D′ at s′. For the claim: on D = {s, s′} with r the identity, let P be true at both states and P_R true at both, so transport holds; let P′ be true at s and false at s′, so P′ ≠ P_R ∘ r at s′. ∎

Provenance is not a premise. That a justification once held is a fact about the record; it licenses a new transport only if it is shown to hold for the new claim on the new domain. A prior result is released into new use without erasure of its record, and only after its provenance has been recorded.

## 7. Composition, correction and the formal interface

**Theorem 7.1 (justified transports compose).** Let r₁ : S → S₁ and r₂ : S₁ → S₂ be renderings. If P = P₁ ∘ r₁ on D and P₁ = P₂ ∘ r₂ on r₁(D), then P = P₂ ∘ (r₂ ∘ r₁) on D.

*Proof.* For s ∈ D, P(s) = P₁(r₁(s)), and r₁(s) ∈ r₁(D), so P₁(r₁(s)) = P₂(r₂(r₁(s))). ∎

**Proposition 7.2 (a gap in a chain blocks the whole chain).** If P = P₁ ∘ r₁ on D but P₁ does not transport to P₂ through r₂ on r₁(D), then P need not transport to P₂ through r₂ ∘ r₁.

*Proof.* Let D = {s, s′} with r₁ the identity, S₁ = S, P = P₁ true at s and false at s′. Let r₂ be injective with r₂(s) = y and r₂(s′) = y′, and let P₂ be true at y and y′. Then P₂ ∘ r₂ ∘ r₁ is true at s′ where P is false. ∎

A chain certified step by step requires a valid justification at every crossing. Failure of an intermediate justification blocks that certification route, but does not by itself establish that the composite transport fails (Proposition 7.3 (ii)). The validity of the composite and the validity of its proposed certification are different claims.

**Proposition 7.3 (correct at the first failed link).** Consider a chain of renderings r₁, …, r_n with claims P₀ = P, P₁, …, P_n, domains D₀ = D and D_k = r_k(D_{k−1}), and steps "P_{k−1} = P_k ∘ r_k on D_{k−1}". Let k* be the first step that fails, and write R_k = r_k ∘ … ∘ r₁.

(i) For every k < k*, P transports to P_k through R_k on D.

(ii) The chain does not decide whether P transports to P_n through R_n: there are models in which every step after k* holds and the composite transport fails, and models in which the composite transport holds.

(iii) If P_{k*} is replaced by a claim P′_{k*} that repairs step k*, the justifications of the later steps, which concerned P_{k*}, are not thereby justifications for P′_{k*}; each must be shown to hold again.

*Proof.* (i) By induction on k, using Theorem 7.1 at each step; every step up to k is justified. (ii) For the first kind, take the model of Proposition 7.2, in which step 2 fails (k* = 2), and add a third step with r₃ the identity on S₂ and P₃ = P₂; step 3 holds, and P₃ ∘ R₃ is true at s′ where P is false. For the second, let D = {s, s′}, r₁ and r₂ the identity, P true at s and false at s′, P₁ true at both states and P₂ = P. Step 1 fails at s′, yet P₂ ∘ r₂ ∘ r₁ = P on D. (iii) This is Proposition 6.15 (ii) applied to step k* + 1, whose justification established transport for the claim P_{k*}, not for P′_{k*}. ∎

Correction follows the direction of justification dependency back to the first failed crossing. Every justified prefix before that crossing remains valid within its declared domain. The failed crossing blocks certification of the source claim through the proposed chain, which leaves that certification at ⊥, not 0, since the conclusion may be true by another route. It does not invalidate later propositions, assessments or transport relations considered independently: they keep whatever validity their own justifications establish, and what they lose is their authorization to support the source verdict through the broken dependency. Repairing the failed crossing requires renewed examination of each downstream justification that depends on the repaired claim or relation; a downstream result need not be reproved if its existing justification remains applicable to the repaired dependency (Proposition 6.15). The validity of an individual result, the validity of its dependency, the validity of the composite certification and the authorization to return the source verdict are therefore distinct, and a failure at one is not a failure at every other. Correcting a downstream error while the upstream one stands removes a symptom and leaves the error to propagate.

**Proposition 7.4 (a failed output does not locate its failure).** (i) For every n ≥ 1 and every k with 1 ≤ k ≤ n, there is a chain of n steps, in the notation of Proposition 7.3, in which the composite transport of P to P_n fails and step k is the only step that fails. (ii) The failure of the composite transport gives no verdict on P(o).

*Proof.* (i) Let D = {s, s′}, every r_j the identity, P true at s and false at s′, and Q true at both states. Put P_j = P for j < k and P_j = Q for k ≤ j ≤ n. Each step j < k reads P = P on D and holds; step k reads P = Q on D and fails at s′; each step j > k reads Q = Q on D and holds. The composite reads P = Q on D and fails at s′. (ii) In the model of (i), the renderings, the claims and the failure of the composite do not depend on which state is actual. With o = s, P(o) holds; with o = s′, it fails. ∎

Knowing that an output is wrong is knowing that some step failed, as Proposition 5.12 (ii) gives for conflicting verdicts; it is not knowing which. The failed link is located only by checking the steps themselves, from the source downward (Proposition 7.3). In particular, a downstream failure is not moved upstream: attributing it to the source claim, or to the source's first rendering, is a further claim with its own proof obligation, and part (ii) shows that the failure does not even decide whether the source claim is true.

Chains are the simplest dependency structure. A certification may also depend on several conditions jointly, or be supported by several independent routes, and correction must then ask whether a sufficient justification survives, not merely whether a claim is connected to the failure.

*Definition 7.5 (justification network and certified set).* A **justification network** N = (V, B, Jst) consists of a set V of claims, a set B ⊆ V of premises and a set Jst of justifications j = (A_j, c_j), each with a finite set of antecedents A_j ⊆ V and a conclusion c_j ∈ V. A justification requires all of its antecedents; a claim may have several justifications, each an alternative route. The **certified set** E(N) is the least set E ⊆ V that contains B and contains c_j whenever A_j ⊆ E. A **derivation** of v in N is a finite sequence v_1, …, v_m = v in which each v_i is a premise or is c_j for some justification with A_j ⊆ {v_1, …, v_{i−1}}. A **failure** f removes a set of premises B_f ⊆ B and a set of justifications J_f ⊆ Jst, giving N_f = (V, B ∖ B_f, Jst ∖ J_f).

**Proposition 7.6 (correction in a monotone network).** (i) E(N) exists and is the set of claims that have a derivation in N. (ii) Preservation: every claim that has a derivation using no removed premise and no removed justification belongs to E(N_f). (iii) Invalidation: no claim without such a derivation belongs to E(N_f). (iv) E(N_f) ⊆ E(N). (v) Claims supported only by one another in a cycle, with no derivation from premises, belong to no certified set.

*Proof.* (i) The intersection of all sets that contain B and are closed under the justifications contains B and is closed, so a least such set exists. Let Der be the set of claims with a derivation. Der contains B, by derivations of length one, and is closed: if A_j ⊆ Der, the derivations of the finitely many members of A_j, concatenated and followed by c_j, form a derivation of c_j. Hence E(N) ⊆ Der by leastness. Conversely, by induction along a derivation, each v_i is a premise or the conclusion of a justification whose antecedents occur earlier and so lie in E(N); closure gives v_i ∈ E(N). Hence Der ⊆ E(N). (ii) and (iii) are (i) applied to N_f, whose derivations are exactly the derivations of N that use no removed premise and no removed justification. (iv) Every derivation in N_f is a derivation in N. (v) Such claims have no derivation, so by (i) they lie outside E. ∎

This is the well-founded support computed by justification-based truth maintenance, restated for certifications; it is a standard result. Proposition 7.3 (i) is the case of a chain. Two limits remain. A claim that leaves E(N_f) is uncertified, not refuted: its verdict on the source returns to ⊥ unless independently determined (Theorem 6.2). And the argument uses monotonicity: if a justification may depend on a claim not being certified, the least certified set need not exist or be unique, and correction then needs a separately declared semantics (section 11, item 13).

**Composite renderings.** A procedure that projects, transforms, selects and then evaluates is a composite rendering V ∘ Sel ∘ Φ ∘ Π, and Theorem 7.1 and Proposition 7.3 apply to it link by link. Each link must be a map. A selection step that returns, for instance, the minimal elements of a set under a partial order is defined only where such elements exist; on an infinite set with an order that is not well-founded the selection can be empty, and the composite is then undefined, not false. The domain lock requires the condition that makes each link total, such as finiteness of the candidate set or well-foundedness of the order, to be declared.

**The interface.** One formal program is to model source objects and their lawful renderings as typed objects and morphisms, with claims and verdicts indexed to the property examined. A transport map is then defined only where the relevant claim is invariant under the morphism (Theorem 5.3), the bound on what any morphism can answer is the fibre verdict (Theorem 5.7), and composition is Theorem 7.1. Commutativity expresses the lawful form of section 2: testing after rendering agrees with justified assessment of the source within the stated scope. This is a proposed research interface, not a proved universal transport theorem.

## 8. Worked instances

The instances are stated structurally. Their sources keep their own claims; this paper does not re-assess them, and no instance is a verdict on a person.

**Navier–Stokes: transport withdrawn.** The claimed object distinguishes a structural result, a separate mathematical proposition about the Navier–Stokes equations, and an external institution with its own certification process; the three are not identical, and a constitutive dependency of the structural claim on the institution is rejected because the structural claim can hold at a state where certification is absent, so it does not imply certification (Definition 6.3). A conditional lemma removing that institutional dependency may be correctly tested. That result does not, without a transport justification, settle the distinct original impossibility claim. An assessment that had tested a four-premise reconstruction as though it were the original proof is the situation of Countermodel 5.5. The correction withdraws the unwarranted transport of the assessor's negative verdict, retains the valid conditional result, and leaves the broader claim at ⊥ on the examined record (Theorem 6.2): correction of the assessor does not prove the stronger claim, and an unfaithful assessment does not refute it.

**Book XXIV: overreach in both directions.** The claimed object is a structural unification in which general relativity and quantum theory remain type-distinct renderings with their existing equations, related through one originating relation; it does not claim that one becomes the other, or that a third equation replaces them. An assessor's demand for a third equation is a condition the source does not contain. By Theorem 6.4 it can become a requirement of the claim only by being constitutive, and it is not: the demand is withdrawn as an unearned condition. In the other direction, a structural verdict of internal coherence does not transport, without justification, into a claim of independently demonstrated physical unification in the mathematical or empirical sense: that is a different claim on a different object (Theorem 5.1). Both overreaches are forbidden by the same rule.

**Recovery, completion and persistence.** Let a claim P about a specified survivor be assessed after a completed transformation, through the rendering r′ that the transformation leaves. P transports through r′ exactly when it is constant on the fibres of r′ (Theorem 5.3): the former rendering need not be restored, and identity with it is not required (Proposition 5.4 (i)). Completion of the transformation does not settle P. "Complete" types a procedure, not the truth of a claim (Definition 6.9), and a completed transformation may leave the survivor claim at 1, 0 or ⊥. For declared variations v₁, …, v_n, let P_i be the recovery claim after v_i on its domain D_i. The claim that persistence is supported through v_n is P_1 ∧ … ∧ P_n, with the verdict of Definition 4.5: 1 only if every recovery verdict is 1, 0 if one is 0, and ⊥ otherwise. One recovery is therefore not persistence, and a justification that establishes transport after v₁ on D₁ does not thereby establish it on D₂ (Proposition 6.15 (ii)): each variation needs its own crossing. Supported persistence is still not completed persistence. Let L be the claim that the declared sequence meets the lawful, type-distinct variation requirements, and E the declared terminal condition of the test. A candidate completed-persistence claim is P_per = L ∧ P_1 ∧ … ∧ P_n ∧ E, a formalization for adjudication, not a replacement for the commitment it renders. P_per implies each of its conjuncts, so L and E are constitutive for it (Definition 6.3), and the dependency lock runs both ways. Testing P_1 ∧ … ∧ P_n in place of P_per drops constitutive conditions: a D-correct 0 on that conjunction gives 0 on P_per, but by Definition 4.5 the verdict on P_per is 1 only if L and E are also at 1. Testing P_per ∧ K, for a condition K that P_per does not imply, adds a requirement the claim does not contain, and its 0 does not transport to P_per (Theorem 6.4). Constitutional Return is such a condition: it is not among the conditions of P_per, and a certification procedure that also requires it adjudicates P_per ∧ Ret, a different claim with its own record. These results hold for arbitrary predicates in their declared models; the commitment governs only which claim is adjudicated when the claim is one of persistence. Withdrawing a recovery verdict that was transported without justification establishes neither survival nor loss (Theorem 6.2). A factorization is not a persistence test, and returning these verdicts is not constitutional Return.

**The constitutional crossing.** Let the rendering r represent one declared aspect of an outward V-crossing, as in section 3. Theorems 5.2 and 5.3 apply unchanged: a determinate verdict from a sound assessment is correct for the source when J establishes P = P_R ∘ r on D, and such a P_R exists exactly when P is constant on the fibres of r. Two further conditions are declared separately and follow from neither: the admissibility of the crossing, and the authorization to return the verdict. Let D = {o}, P(o) true, r(o) = y, P_R(y) true and T(y) = 1. Factorization and soundness hold and the verdict 1 is correct; if authorization has not been established, the procedure has not licensed returning it. Truth, justification and authorization are distinct (section 11, item 12). The crossing does not establish that any responsibility survives it: the six responsibilities stay separately typed, and a compound claim about them needs a declared composition rule.

**A subsystem does not settle the whole.** Let the source be the state of a composite quantum system AB and the rendering the reduced state of A, r(ρ_AB) = Tr_B ρ_AB. If the reduced state ρ_A is mixed and B has dimension at least the rank of ρ_A, its fibre contains pure global states, the purifications of ρ_A, and mixed global states, such as ρ_A ⊗ σ_B for any state σ_B of B, which is mixed because ρ_A is. The claim "the global state is mixed" is therefore at ⊥ from the subsystem (Theorem 5.7), while "the reduced state is mixed" is determined. That information exists in the whole is not that it is recoverable from the part: existence is a property of the source, recoverability a property of the fibres.

**Torsion and truncation.** For the background AdS₄ × S⁷/ℤ_k, with ℤ_k acting freely along the Hopf fibre, the integral homology has H₁(S⁷/ℤ_k; ℤ) ≅ ℤ_k, while the de Rham cohomology, like that of S⁷, has H¹ = 0. De Rham cohomology is a rendering that sends integral to real coefficients and identifies spaces that differ only in torsion: its fibre over the cohomology of S⁷ contains both S⁷ and S⁷/ℤ_k, so the claim "H₁ is trivial" is at ⊥ from it, though the rendering is exact for what it records. Likewise, truncation of a Kaluza–Klein tower to its n = 0 sector is a rendering whose fibres contain towers with and without any given higher mode; truncation to n = 0 is not a verdict that higher modes do not exist. And where a structure fails to factor through a chosen rendering, that failure excludes nothing about the source: it is a ⊥ by Corollary 5.8, not a 0.

**An interface rendering.** A perceptual interface that maps world states to fitness-relevant signs is a rendering that is far from injective. By Proposition 5.4 (i) and Corollary 5.8 it can answer every fitness-constant question exactly, and by Theorem 5.7 it answers at ⊥ every structural question its fibres split. Both statements hold whether or not any particular theory of perception is true; the laboratory takes no position on that theory.

**Recursive estimation.** A recursive estimator renders the measurement history as an estimate with an uncertainty. Under the three-valued semantics of this paper, a binary threshold claim about the state, such as "a component exceeds a threshold", receives verdict 1 only if it holds throughout the compatible region, verdict 0 only if it fails throughout that region, and ⊥ otherwise. A nondegenerate Gaussian posterior gives positive probability to both sides of any threshold, so the corresponding claim is at ⊥. A posterior probability is not itself a verdict in {1, 0, ⊥}; transport of probabilistic or graded assessments requires the extension of section 11. The estimate tracks the state only under the declared conditions of model correctness and observability; without them, convergence of the estimate is not a verdict on the source state. Adaptive and multiple-model estimators revise the model as well as the state, which is a correction at a different level (section 2).

**Audits of claims about evidence.** Five patterns recur in the audit of empirical claims, and each is a transport question.

- *Measured object and claimed object.* A trial that measures a surrogate endpoint has a verdict on the surrogate; the verdict on the clinical outcome needs a justification that the claim factors through the surrogate (Theorem 5.3).
- *Sample and population.* A verdict on all cases examined is a verdict on the examined domain; extending it to a population is transport to a larger domain, which Proposition 6.15 does not license by itself.
- *Assignment and receipt.* An intention-to-treat analysis returns a verdict on the effect of assignment; a per-protocol analysis returns a verdict on a selected subpopulation. Each is lawful for its own claim, and neither transports to the other without a justification.
- *Composite and component.* A verdict on a composite endpoint is not a verdict on any of its components (Theorem 5.7: the composite identifies states that differ in components), and an effect through a mediator is not an effect of the mediator.
- *Two renderings in tension.* Two determinations of one quantity that rest on different model dependencies, such as early-universe and distance-ladder determinations of the Hubble constant, are two renderings. If both are taken as D-correct and they conflict, Proposition 5.12 (ii) shows that some declared domain or some verdict map fails; it does not say which.

**Perturbation.** An intervention on a system, followed by observation of which functions survive it, is a further test in the sense of Definition 6.6: its outcomes split the current set of compatible configurations into smaller ones. The method is lawful and limited in the same way. A perturbation is material for a claim only if its outcomes could separate verdicts on that claim; the refined sets may still be mixed, so a perturbation can constrain a structure without disclosing it whole; and differential survival does not move a failure to any particular upstream component (Proposition 7.4).

**Conditions of asking and conditions of existing.** A claim about what must be in place for a question to be intelligible has epistemic authority; a claim about what must be in place for the question's objects to exist has constitutive authority. The type lock forbids converting the one into the other without justification. An account that identifies the presuppositions of a question has, without further argument, a verdict on those presuppositions, not on the origin of what the question asks about. In the other direction, an objection that answers a different question returns a verdict on that question, not on this one (Proposition 6.14), and a comparison between accounts of the two kinds is lawful only when both verdicts are justified for one declared criterion (Proposition 4.10).

**A theorem's domain.** Gödel's incompleteness theorems apply to formal systems that are consistent, effectively axiomatized and able to interpret a modest fragment of arithmetic. Within that domain their transport is justified; to a system that does not meet those hypotheses, or to an object that is not a formal system, they do not transport without a separate justification (Proposition 6.15). Citing the theorem outside its domain is an instance of the type and domain locks, not of the theorem.

**Compatibility and establishment.** That a record is compatible with a hypothesis is the statement that the fibre verdict is not 0; that the record establishes it is the statement that the fibre verdict is 1. An argument that a physical structure, a text or an artefact is compatible with an earlier origin has shown the first; the second needs every state compatible with the record to have that origin. The laboratory takes the method from such arguments and no verdict on their objects.

**What reduction loses.** Every reduction is a rendering, and what it loses is what its fibres identify:

| Rendering | Fibres identify | Unanswerable from it |
|---|---|---|
| projection onto a subspace | states differing orthogonally | any claim about the orthogonal component |
| averaging | states with the same mean | claims about variance or extremes |
| linearization at a point | systems with the same first derivative | claims about higher-order behaviour |
| truncation of a series or spectrum | states agreeing on retained terms | claims about the discarded terms |
| quotient by an equivalence | states in one class | claims that separate members of a class |

A reduction gives ⊥ in both directions on what it discards. It does not show that a gap exists in the source, and it does not show that none exists: a gap found only after reduction has not been shown to belong to the source, and an absence found only after reduction has not been shown either.

## 9. What the laboratory does not claim

- That any particular proof, structural claim or physical theory is correct or incorrect.
- That any institution has, or should have, awarded or withheld recognition.
- That every claim has a transporting rendering, or that one can always be found.
- That an assessor's error, once corrected, establishes the opposite of what it asserted.
- That a source is exempt from testing: a constitutive condition may always be tested, and the corrector lock applies to the source's own claims as well.
- That the category-theoretic interface of section 7 is a proved theory.
- That seven is a completion of the research program.
- That any verdict in this paper is a verdict on a person, or that any report of a disclosure has been verified in its content.
- That its formal results are deep. Theorems 5.3 and 5.7 are elementary, and Proposition 4.6, Theorem 5.7 and Proposition 5.9 restate standard results. The contribution claimed is the discipline: the typing of transport, the record, the locks with their failure criteria, and the bounds that make overreach detectable.

## 10. Status of the results

**Architectural commitments, not proved.** The reception rule of section 1. The commitments on the constitutional crossing, completion and persistence in section 3. The responsibility of section 2, its four non-identities, the seven locks and their failure criteria, the four illegitimate promotions, and the commitments on correction and stopping. That the seventh arises from a responsibility, not from number. The typing of the six contributions in section 3.

**Proved from substantive premises.** Theorem 5.2 (justified transport is safe), Theorem 5.3 (when a transporting claim exists), Theorem 5.7 (the best verdict a rendering allows), Corollary 5.8 (answerability), Proposition 5.9 (the coarsest sufficient rendering), Proposition 5.12 (joint renderings), Proposition 5.15 (what a stipulation buys), Theorem 6.4 (an added requirement), Proposition 6.7 (a non-material test cannot change the verdict), Theorem 7.1 (justified transports compose) Proposition 7.3 (correct at the first failed link) and Proposition 7.6 (correction in a monotone network).

**Standard results, restated.** Proposition 4.6 is the soundness of strong Kleene conjunction. Theorem 5.7 is the lower and upper approximation of rough-set theory read as a bound on verdicts. Proposition 5.9 is the minimal sufficient partition. Proposition 7.6 is the well-founded support of justification-based truth maintenance. Their statements here are new only in being typed for verdict transport.

**Elementary, or restatements of their premises.** Theorem 5.1, Propositions 4.8, 4.10, 5.4, 5.10, 6.1, 6.5, 6.8, 6.12, 6.14, 6.15, 7.2 and 7.4, Corollary 5.11, and Theorem 6.2. Their value is that they block illicit inferences and make the obligations exact.

**Countermodels.** Countermodels 5.5 (reconstruction), 5.13 (non-closure does not identify a source), 6.10 (premature completion) and 6.11 (refusal to complete), and the countermodels inside Theorem 5.1 and Propositions 4.8, 4.10, 5.4, 5.12, 5.15, 6.7, 6.15, 7.2, 7.3 and 7.4.

**Definitions that carry weight.** Source, rendering and claim (4.1), assessment and soundness (4.2), transport and the return rule (4.3), verdict record and stages (4.4), conjunction of verdicts (4.5), report and content (4.7), comparative verdict (4.9), fibre and D-correct verdict (5.6), conditional verdict (5.14), constitutive condition (6.3), material test, immediate and instrumental (6.6), completion condition and stop outcomes (6.9), and aporia (6.13), and justification network and certified set (7.5).

**Dependency status.** The transport results are derived from the definitions and assumptions of their declared models and do not use the commitments on reception, the constitutional crossing, completion or persistence as mathematical premises. Those commitments determine which source claim is adjudicated when the models are applied to the architecture; once a claim is fixed, its constitutive dependencies are preserved through every rendering used to adjudicate it. The formal model does not originate the commitment, the commitment does not establish the correctness of a formal assessment, and a failed transport justification blocks the returned verdict without reversing the source claim or invalidating every local result.

**Assumed, not shown.** That the declared domain D contains the actual state of the source. That the assessments used are sound for their rendered claims. That the outcome of a further test is determined by the source state (Definition 6.6); a test with chance outcomes needs the graded setting of section 11.

**Not established.** A semantics of transport for claims that are not predicates on a fixed source space, such as proofs, procedures or claims whose scope changes under rendering. Transport of graded or probabilistic verdicts. A general method for constructing transport justifications. The category-theoretic interface.

**Appendices A and B** restate results of sections 4 to 7 as reader's manuals for judgment, correction and the generative use of correction, the last through the remark after Proposition 5.9. They prove nothing new and add no requirement, with one exception: Appendix B proposes a general generator theorem, whose hinge it proves from Theorem 5.3 and whose parts I and II hold in the monotone case by Proposition 7.6; its remaining parts are item 13 of section 11. The closing statement of Appendix B that correction becomes a mechanism of FREMDRIFT is an architectural commitment.

**Review.** The proofs were checked by Claude. None has been independently reviewed.

## 11. Open program

**I. Structural clarification**

1. Specify, for each of the six laboratories, the transport questions it leaves open, without re-assessing its object.
2. State the seven locks as a checklist with an explicit verdict for each, in the three values of section 1, recorded in the form of Definition 4.4.
3. Give each failure criterion of section 2 a decision procedure on a verdict record, or show where none exists.

**II. Formal realization**

4. Extend Definitions 4.1 to 4.3 from predicates to proofs: when does a proof of a rendered claim yield a proof of the source claim, and what is a justification of that passage?
5. Extend transport to verdicts that are themselves ⊥, and to assessments that are sound only on part of r(D).
6. Graded transport: replace {1, 0, ⊥} by graded or probabilistic verdicts, state the analogue of Theorem 5.7, and require that the legibility of a graded verdict match the responsibility it is used to discharge.
7. Materiality under cost and admissibility: extend Definition 6.6 to tests with chance outcomes and to declared budgets, and give the corresponding stop types.
8. Pooling: characterize the rules for combining verdict maps from several renderings that preserve D-correctness, beyond Proposition 5.12.
9. Construct the category of typed sources and renderings, with transport as a functor defined on invariant claims, and prove the commutativity condition of section 7 in that setting.
10. Give a method for constructing transport justifications for the rendering types of Definition 4.1: copy, translation, model, lemma, formalization and reconstruction.
11. Formalize the persistence commitment of section 3 as a typed claim; determine when it factors through a declared rendering; separate a verdict on supported persistence from one on completed persistence; and prove which constitutive conditions must be preserved for transport, with countermodels when one is omitted or an unearned one added.
12. Construct a typed semantics separating the existence of a D-correct verdict map, the assessor's access to a justification for it, and authorization to return its verdict on the source; give conditions under which the three coincide and countermodels in which they diverge.
13. Extend Proposition 7.6 to non-monotone justification networks, in which a justification may depend on a claim not being certified and a least certified set need not exist or be unique; and type the admissible responses to a failure by its location, so that the generator of Appendix B can be stated as a theorem beyond its parts I and II.
14. Obtain independent review of every proof in this paper.

## 12. Final result

Laboratory 7 adds one responsibility to the six: a rule for deciding when an assessment made on a carrier can be returned as a verdict on its originating object. A sound local test does not decide it. Identity of object and rendering is not required for it, and fidelity of the rendering does not guarantee it. A rendered claim transports exactly when the source claim factors through the rendering on the declared domain, and the most that any assessor can lawfully say from a rendering is fixed by its fibres: a question is answerable from a rendering exactly when it is constant on them, and no number of assessors sharing that rendering can say more. Justified transports compose; a chain certified step by step needs a justification at every crossing, a failed crossing blocks that certification without refuting the composite, and correction begins at the first failed link.

Without a justification the verdict returns restricted to the rendering, and the object's verdict is undetermined. Withdrawing an unjustified verdict does not establish its opposite. A requirement added by an assessor becomes a boundary of the claim only by being constitutive of it, and a stipulated assumption changes the claim rather than answering it. The availability of a further test creates no obligation to perform it. Materiality identifies whether a test can affect the declared claim, immediately or within an admissible procedure; whether that test is owed remains a separate, explicitly grounded obligation. No test is material once the verdict is determined; a lawful stop may leave the verdict undetermined. A comparison is no stronger than the less justified of its two sides, and a failed output does not say where it failed.

The seventh does not collapse the six and does not certify the program as complete. It defines the new research obligation precisely enough to test, formalize, refute or correct.

- **Fix** the object.
- **Test** the representation.
- **Justify** the crossing.
- **Return** only what survives.
- **Correct** the corrector.
- **Stop** when responsibility is complete.

*Protect the test. Never the result.*

## Appendix A. User manual: judgment and correction

*A reader's manual for sections 4 to 7. It restates; it does not extend.*

### The central distinction

The validity of a judgment is not determined
by the position of the person making it.

An assessor's competence does not establish
the correctness of a verdict.

An assessor's confidence does not establish
the adequacy of a rendering.

An assessor's institutional authority does not
establish the validity of an inference.

An assessor's understanding does not confer
jurisdiction over the source.

Each crossing requires its own justification.

The paper makes the location of ignorance
a formal responsibility.

A failure to understand a claim is not
a failure of the claim.

A failure to justify a verdict is not
a refutation of the source.

A failure of authorization is not
a failure of mathematical correctness.

These failures belong to different types.
None may be transported into another
without justification.

### The problem

A source can contain a claim that an assessor does not understand. The assessor may receive the words, construct a rendering, test that rendering and issue a verdict. The critical question is not whether the assessor feels competent to judge. It is whether the verdict reached on the rendering can lawfully be returned to the source.

Section 4 calls that passage verdict transport. Its governing rule is exact: a sound test of a rendering is not, by itself, a verdict on the originating object. A verdict crosses only when a justification establishes that the source claim and the rendered claim agree throughout the declared domain. The crossing must preserve the claim's dependencies, scope and type. Otherwise the result remains a verdict on the rendering, while the source verdict is undetermined.

This distinction changes what misunderstanding is permitted to do.

Not understanding a claim does not refute it. Nor does being misunderstood establish that the claim is true. Both moves exceed the evidence. The correct return is the precise record of what was received, what was reconstructed, what was tested, and what the test actually established.

### The assessor is not the centre

The paper does not treat the assessor's
judgment as the final unit of adjudication.

The assessor participates in a chain:

```
SOURCE
  ↓
RENDERING
  ↓
ASSESSMENT
  ↓
JUSTIFICATION
  ↓
AUTHORIZATION
```

The chain itself is subject to examination.

A verdict is not made lawful by the status
of the person who issues it.

The assessor is subject to the same
discipline as the claim being assessed.

### Three questions, three responsibilities

The paper isolates three questions that are routinely collapsed.

First: Is a correct verdict available from the rendering? This is a mathematical question about the source claim and the information retained by the rendering. Theorem 5.7 fixes the maximal D-correct fibre verdict. If the source claim takes different truth values among source states that the rendering identifies, the rendering cannot settle the claim. No consensus among assessors using that same rendering removes the limitation.

Second: Can this assessor justify the verdict? This is a question of access to the relevant argument. The existence of a correct verdict map does not imply that the assessor knows how to compute or establish it. A verdict may be true without the assessor knowing why. Conversely, the assessor may have a sound proof about a substitute without having justified its passage to the source.

Third: Is the assessor authorized to return or act on the verdict? This is a question of jurisdiction. Possession of a valid justification does not manufacture permission to certify, revise, govern or impose a decision. A justified conclusion and an authorized act remain distinct.

The three questions are not degrees of confidence. They concern different types of responsibility. Mathematical correctness does not grant epistemic access. Epistemic access does not grant authority. Authority does not manufacture correctness.

### The assessor's reconstruction

Consider a source claim P and an assessor's reconstruction P_R. The assessor adds a condition K, tests P_R = P AND K, and obtains a sound negative result. If K is not constitutive of P, that negative result does not refute P. It refutes the stronger reconstructed claim.

The error is not faulty logic inside the test. The error occurs at the crossing: a verdict about one claim is presented as a verdict about another.

Countermodel 5.5 makes the failure explicit. The rendering can be exact and the assessment sound while the claim being tested has changed. Fidelity of the copy does not guarantee fidelity of the inference.

This is the structural danger when an unfamiliar architecture meets a familiar evaluation procedure. The assessor can replace the unfamiliar claim with one that fits the assessor's existing frame, assess it rigorously, and return the answer as though the source itself had been examined. The paper forbids that promotion.

It also forbids the opposite promotion. The fact that the assessor reconstructed the source incorrectly does not prove the original claim. Theorem 6.2 returns the withdrawn negative verdict to undetermined, not to positive. Correction removes the unwarranted inference; it does not create its opposite.

### Understanding is not a truth condition

An assessor's comprehension is a property of the assessor's relation to a claim. The claim's truth conditions belong to the claim and its declared domain. Confusing the two gives the assessor a power the assessment has not earned.

If the assessor cannot interpret the claim well enough to test it, the record stops at the relevant stage. If the assessor can test only a partial rendering, the verdict is restricted to that rendering. If the assessor can justify the crossing, the verdict may return to the source. If an independent authorization is required, the assessor must establish it before acting.

These outcomes do not depend on whether the source is familiar, institutionally recognized, elegantly expressed or easy to translate. They depend on the declared claim and the demonstrated crossing.

This is why the discipline matters for a corpus whose concepts do not arrive already translated into the assessor's preferred vocabulary. The assessor is not asked to accept the corpus on trust. The assessor is required not to substitute an easier object and pretend that the substitution has been justified.

### The fibre bound

The mathematical core is especially sharp. A rendering r maps possible source states into rendered states. Every rendered state corresponds to a fibre: the source states that the rendering cannot distinguish. Theorem 5.7 says that a determinate verdict on P is D-correct only when P is uniform throughout the relevant fibre. If P differs within that fibre, the lawful verdict is undetermined.

This makes the limit objective within the declared model. An assessor cannot overcome a lost distinction by increasing confidence. A second assessor working on the same unchanged rendering cannot overcome it by agreement. Additional vocabulary cannot restore a distinction that the rendering does not encode. A new rendering can help only if it genuinely separates source states relevant to P, and its own assessment is correct.

Theorem 5.3 supplies the positive side. The source claim transports through a rendering exactly when it factors through that rendering on the declared domain. Object and rendering need not be identical. What matters is preservation of the distinctions on which the particular claim depends.

The result is neither a demand for perfect copies nor permission for loose analogy. It is a claim-relative criterion for lawful transport.

### Failure to establish is not established failure

Failure to establish a claim is not
establishment of the claim's failure.

A verdict concerns the source claim.

A failure record concerns the process
attempting to establish that verdict.

These are different objects.

An assessment may fail to determine P
while successfully establishing why
that assessment cannot determine P.

The failure to know may itself become
an object of justified knowledge.

### The second-order result

Suppose an assessor examines a source
claim P through a rendering r.

The rendering identifies source states
on which P takes different truth values.

Theorem 5.7 establishes that the maximal
D-correct verdict for that fibre is
undetermined.

The assessor has not established P.

The assessor may nevertheless establish
that r cannot determine P on that fibre.

This is a positive result about r.

It is not a negative verdict about P.

The distinction is exact:

NOT ESTABLISHED:
The truth of P at the originating state.

ESTABLISHED:
The insufficiency of r to determine P
uniformly across the relevant fibre.

Ignorance of the source does not prevent
knowledge of the assessment's boundary.

A correction can be established
without resolving the source claim.

An assessor may establish that
a rendering was insufficient.

A corrector may establish that
an inference was invalid.

An institution may establish that
an action was unauthorized.

None of these findings necessarily
determines the truth of the originating claim.

The failure of a certification
can itself be certified.

The boundary of knowledge
can itself become knowledge.

This allows correction to proceed
without requiring premature closure
of the source question.

### Two different indeterminacies

A source predicate may have a definite
truth value at every source state.

Yet a rendering may merge states where
the predicate is true with states where
the predicate is false.

The resulting mixed fibre expresses
loss of distinguishability.

It does not establish that the source
predicate lacks a definite truth value.

Source-level indeterminacy requires
a separately declared source semantics.

Rendering-induced indeterminacy follows
from the fibre structure.

The claims of this paper are definite at every
source state, so every mixed fibre here
is rendering-induced.

These must not be conflated.

A general formal separation remains
part of the open programme.

### The assessment record

A failed adjudication need not imply
a failed source claim.

The paper already distinguishes
several reasons why a source verdict
cannot be returned (Definition 4.4).

ASSESSMENT BOUNDARY

The assessment has not reached
a rendered verdict.

JUSTIFICATION BOUNDARY

A rendered verdict exists, but its
return to the source is unjustified
(unjustified transport).

TRANSPORTED INDETERMINACY

A justified crossing returns an
undetermined rendered verdict.

These reasons belong to the record.

They are not additional truth values
of the source claim.

The source verdict remains within
the declared three-valued system:

1 — ESTABLISHED
0 — FAILED
⊥ — UNDETERMINED

Ill-typed rejection and out-of-scope
status remain separate.

Authorization requires a separate
jurisdictional record.

### The location of ignorance

1. SOURCE

Under an extended source semantics,
the source claim may itself be undetermined
under the declared conditions.

This is distinct from rendering-induced
indeterminacy and remains outside the
present fibre formalism.

2. RENDERING

The rendering may discard distinctions
required to determine the source claim.

3. ASSESSMENT

The assessor may lack the means to establish
a verdict that the rendering permits.

4. JUSTIFICATION

The assessment may be sound locally without
a justified crossing to the source.

5. AUTHORIZATION

The verdict may be correct and justified
without the assessor possessing authority
to certify, revise, govern or act upon it.

These are five distinct boundaries.

A failure at one boundary does not establish
failure at another.

The first four concern distinct
epistemic or semantic boundaries.

The fifth concerns jurisdiction.

They must not be collapsed.

An assessor may establish the precise
location of an epistemic limitation
without resolving the source claim.

A correct and justified result may
still lack authorization for action.

No boundary may be silently converted
into another.

The assessor may not convert an inability
to understand into evidence against the source.

Nor may the source convert an assessor's
misunderstanding into evidence of its own truth.

Both would be unlawful verdict transport.

### Two forms of accountability

EPISTEMIC ACCOUNTABILITY

What was actually established?

Which source claim was examined?

Which rendering was used?

Which distinctions were preserved?

Which assessment was performed?

What justified returning the verdict?

JURISDICTIONAL ACCOUNTABILITY

Who may issue the verdict?

Who may certify it?

Who may revise the source?

Who may govern its use?

Who may act upon the result?

The two forms are independent.

Correctness does not create jurisdiction.

Jurisdiction does not create correctness.

Consider an assessor who correctly
understands the source.

The rendering is faithful.

The assessment is sound.

The crossing is justified.

The assessor may nevertheless lack authority
to modify the source or govern its use.

Now consider an institution authorized
to issue an assessment.

Its rendering may be defective.

Its inference may be invalid.

Its verdict may exceed its justification.

Institutional authority cannot repair
those failures.

KNOWLEDGE DOES NOT MANUFACTURE JURISDICTION.

JURISDICTION DOES NOT MANUFACTURE TRUTH.

### Truth without recognition; recognition without authority

The central distinction can now be stated without ambiguity:

A verdict can be mathematically correct without an assessor knowing why.

An assessor can possess a valid justification without having the authority to act on it.

An authorized assessor can still be wrong.

These possibilities are logically distinct. None entails the others. Their separation prevents institutional status, confidence, comprehension and truth from being silently exchanged.

This is not a claim that a difficult text is therefore true. It is a claim that difficulty of understanding is not a lawful substitute for testing. The corrector must show where its own access ends. The source must still answer every valid test that reaches it.

### The principle of correction

Correction must invalidate precisely
what has lost its justification.

Everything whose justification survives
must be preserved.

A correction is not a general licence
to dismantle an architecture.

Its reach is determined by the failure
it has established and the dependencies
that failure actually affects.

Fidelity governs both invalidation
and preservation.

### The mathematical foundation

Theorem 7.1:

Justified verdict transports compose.

Proposition 7.3:

Correction operates at the first
failed dependency.

The justified prefix survives.

Consider a sequence of crossings:

A → B → C → D → E

Suppose the crossing C → D fails.

The correction is located at C → D.

A → B → C remains justified.

The stepwise certification of D and E
through C → D is no longer established.

This does not establish that D is false.

It does not establish that E is false.

It does not invalidate independently
justified routes to D or E.

It establishes the failure of certification
through that particular crossing.

The failed dependency must not be confused
with the truth of its downstream objects.

Proposition 7.6:

In a monotone justification network,
correction withdraws exactly the
certifications left without a surviving
derivation, and preserves every
certification that retains one.

### The unit of correction

The unit of correction is not necessarily
the entire object.

It is the failed dependency.

A rendering may be inadequate without
the source being defective.

An assessment may be invalid without
the rendering being inadequate.

A justification may fail without
the local assessment being unsound.

An authorization may be absent without
the established verdict being incorrect.

Each failure has its own location.

Each correction has its own reach.

No failure may propagate beyond
its demonstrated dependencies.

### The six structural properties



### 1. Locality

Correction operates at the actual
location of established failure.

It does not substitute an unrelated
object for the object requiring correction.

### 2. Preservation

Everything whose justification remains
intact survives the correction.

Independent grounds of certification
are not invalidated by the failure
of another route.

### 3. Bounded propagation

A failed dependency affects the
certifications that rely upon it.

It does not automatically invalidate
every downstream claim.

The reach of correction must itself
be justified.

### 4. Recoverability

A failed crossing may be repaired
without reconstructing the entire chain.

Recovery begins from what remains
justified.

Previously established results need not
be established again merely because
a subsequent dependency failed.

Downstream links that depended on
the repaired crossing must be examined again.

They need not be established again where
their existing justification still applies
(Proposition 6.15).

### 5. Symmetry

The source, the assessor, the corrector
and the institution remain subject
to the same discipline.

No position confers immunity.

### 6. Continuity

Knowledge can accumulate while parts
of an architecture remain undetermined.

Correction need not interrupt the
continuity of established knowledge.

### Correction is not replacement

A binary understanding of correction
treats it as the replacement of one
conclusion by another.

The paper distinguishes between:

What must be withdrawn.

What must be suspended.

What must be repaired.

What must be retained.

Withdrawing an unjustified negative
verdict does not establish a positive one.

Withdrawing an unjustified positive
verdict does not establish a negative one.

Where no independent justification
establishes a determinate source verdict,
the appropriate return is undetermined.

Correction removes the failed certification.

It does not manufacture its opposite.

### The two errors of correction

UNDER-CORRECTION

A demonstrated failure is retained
as though its justification remained intact.

An invalid dependency continues to
certify conclusions it no longer supports.

OVER-CORRECTION

A demonstrated failure is used to
invalidate results beyond its justified reach.

Independently established knowledge
is destroyed without a corresponding
failure of justification.

Both are adjudication errors.

The corrector is responsible not only
for removing what has failed,
but also for preserving what has not.

### Non-destructive does not mean protective

Non-destructive correction does not
protect a claim from valid refutation.

Where a source claim fails a lawful test,
that failure must be returned.

Where a dependency fails,
its certification must be withdrawn.

Where an entire architecture depends
on a failed constitutive condition,
the correction may extend throughout
that architecture.

The extent of correction is not
determined by a preference for preservation.

It is determined by dependency.

Nothing whose justification has failed
is entitled to survive as established.

Nothing whose justification survives
is entitled to be destroyed merely
because another dependency failed.

Preservation is not resistance to correction.

It is fidelity to what remains justified.

### The corrector is also correctable

The paper places the assessor under the same discipline as the source. A criticism must declare its object, its rendering, its criterion and the authority it claims. A comparison must test both sides against the same criterion. An added requirement must be shown to be constitutive. A correction must identify a material difference and change the record. A demand for further testing must identify a material test or an independently grounded obligation.

The corrector cannot claim authority by occupying the role of corrector. Nor can the source claim immunity from a valid correction. The rule runs both ways.

This symmetry is decisive. A system that permits only criticism can become endless withholding. A system that permits only affirmation can become insulation from error. The paper permits neither. A justified determinate verdict may not be withheld without cause, and is returned where its return is authorized; an undetermined verdict must remain undetermined when the crossing is not justified.

Its stopping rule completes the discipline. The availability of another test does not make that test owed. Once the declared obligation is discharged, continuation needs a new material reason or a separate obligation. The assessor is not entitled to keep the source perpetually suspended by inventing further requirements.

The corrector must demonstrate:

The actual object of correction.

The location of failure.

The dependency that has failed.

The certifications affected.

The results whose justification survives.

The change required in the record.

The boundary beyond which
the correction does not reach.

A corrector cannot acquire broader
authority merely by establishing
a local error.

The correction must itself satisfy
the conditions of lawful verdict transport.

Correction is not exempt
from the discipline it applies.

A corrector may discover that its
reconstruction was inadequate.

That discovery can be valid even when
the original source claim remains
undetermined.

The correction must therefore distinguish
between two possible results:

THE SOURCE CLAIM FAILED.

THE ASSESSMENT FAILED TO REACH
THE SOURCE CLAIM.

Only the first is a negative verdict
about the source.

The second is a finding about
the assessment itself.

Withdrawing an unjustified negative
verdict does not establish a positive one.

It restores the appropriate
undetermined status.

The corrector is accountable for
that correction.

Equally, withholding an established verdict
without a valid reason is a failure of return.

A criticism is not valid merely because
it is called a criticism.

A source is not correct merely because
a criticism fails.

Both remain subject to lawful adjudication.

### The open formal development

Section 11, item 12 names the remaining formal task: construct a typed semantics separating the existence of a D-correct verdict map, the assessor's access to its justification, and authorization to return the verdict; then specify when the three coincide and give countermodels where they diverge.

The separation is already explicit in the paper. Theorem 5.7 establishes the bound on correct verdict maps. Definitions 4.3 and 4.4 specify justified transport and its record. The constitutional-crossing discussion distinguishes correct return from authorized action. What remains open is a general formal integration of all three, not the recognition that they differ.

Keeping that task open is an application of the paper to itself. The paper returns what it has established, records what it has defined, and does not transport an architectural distinction into a theorem it has not proved.

The present analysis identifies
an additional distinction relevant
to that construction:

Source-level semantic indeterminacy
is not identical to information loss
introduced by a rendering.

The existing fibre theorems establish
the rendering bound.

They do not, by themselves, supply
a complete source-level semantics
or a formal theory of jurisdiction.

Those developments remain open.

Theorem 7.1 and Proposition 7.3
establish correction along chains.

Proposition 7.6 extends it to monotone
justification networks:
conjunctive dependencies,
alternative justification routes
and circular support.

Networks in which a justification may
depend on a claim not being certified
remain a formal development
(section 11, item 13).

Authorization remains separately typed.
A failure of jurisdiction must not
be converted into a failure of truth.

### The consequence for FREMDRIFT

A corpus need not be treated as
a single indivisible proposition.

A lawful correction can reach
a particular claim, rendering,
inference or dependency.

The correction need not extend
to independently justified structures.

An assessor need not understand the
entire FREMDRIFT architecture to
evaluate a particular claim.

It must identify the claim it evaluates.

It must disclose the rendering used.

It must establish what its test determines.

It must justify the return of that result.

It must distinguish the authority to assess
from the authority to act.

A partial rendering may support
a valid partial conclusion.

Where the rendering is insufficient,
the assessor may establish that
insufficiency.

Where the assessment cannot proceed,
the assessor must record its boundary.

Where a local result cannot lawfully
cross to the source, the result
remains local.

Misunderstanding can be located without
being converted into refutation.

A valid criticism can reach the source
without requiring acceptance of the
entire architecture.

The source receives neither immunity
from criticism nor liability for
the assessor's limitations.

The same requirements govern the author,
the critic, the institution and the AI.

The assessor needs:

A fixed source claim.
A declared rendering.
A sound assessment.
A justified crossing.
The authorization required for its return.

Where any of the first four is absent,
the record identifies the precise boundary.
A recorded boundary for authorization
remains the open formal task.

Ignorance is located.
It is not exported to the source.

Nor does establishing a local failure
authorize a verdict on the entire architecture.

FREMDRIFT remains correctable
without becoming disposable.

### The structural shift

The governing question is no longer only:

WHO HAS THE AUTHORITY TO DECIDE?

IS THE CLAIM TRUE OR FALSE?

It is also:

WHAT WAS ACTUALLY ESTABLISHED?

UNDER WHICH CONDITIONS?

WHAT CAN THIS RENDERING DETERMINE?

WHAT CAN THIS ASSESSOR ESTABLISH?

WHAT CAN THIS JUSTIFICATION RETURN?

WHAT DOES THIS AUTHORIZATION PERMIT?

And where determination fails:

WHAT HAS BEEN ESTABLISHED
ABOUT THE LOCATION OF THAT FAILURE?

Authority remains relevant.

But authority cannot substitute for
the correctness of the passage.

An unsuccessful assessment can therefore
produce a successful boundary result.

The absence of a source verdict
need not mean the absence of knowledge.

The purpose of correction is not
to establish a new position.

It is to restore fidelity.

The governing questions are:

WHAT HAS ACTUALLY FAILED?

WHERE HAS IT FAILED?

WHAT DEPENDS UPON THAT FAILURE?

WHICH JUSTIFICATIONS SURVIVE?

WHAT MUST BE WITHDRAWN?

WHAT MUST BE RECOVERED?

WHAT MUST REMAIN UNCHANGED?

Correction becomes an operation
on the structure of justification.

Knowledge need not be destroyed
to accommodate correction.

Progress need not require
the abandonment of everything
previously established.

### Final result

When a source is not understood, the assessor does not acquire the right to decide what the source must have meant. It acquires a responsibility to record the limit of its understanding, preserve the object, and justify every crossing from representation to verdict.

When a verdict is justified, lack of familiarity is no reason to withhold it. When a verdict is not justified, confidence and authority are no reasons to return it. When authorization is absent, even a correct and justified verdict does not by itself license action.

The source is not protected from examination. It is protected from substitution. The assessor is not denied judgment. Judgment is required to account for its own reach.

Misunderstanding thereby becomes adjudicable without becoming evidence against the misunderstood claim, and understanding becomes useful without becoming authority over it.

IGNORANCE CAN BE LOCATED.

ITS LOCATION CAN BE ESTABLISHED.

ESTABLISHING THAT LOCATION
DOES NOT ESTABLISH THE SOURCE CLAIM.

THE VALIDITY OF A CONCLUSION
DOES NOT FOLLOW FROM THE STATUS
OF THE PERSON WHO ANNOUNCES IT.

THE AUTHORITY TO ACT
DOES NOT FOLLOW FROM THE POSSESSION
OF A CORRECT CONCLUSION.

EVERY CONCLUSION MUST ACCOUNT
FOR HOW FAR IT ACTUALLY REACHES.

Truth is not conferred by recognition.
Understanding is not authority.
Authorization is not correctness.

Misunderstanding cannot masquerade
as knowledge.

A failed crossing is corrected
at the location of its failure.

Its unjustified certifications
are withdrawn.

Its justified prefix survives.

Independent justification survives.

Unresolved claims remain unresolved.

The truth of a claim is not determined
by the survival or failure of
one particular certification route.

The corrector has two simultaneous
responsibilities:

REMOVE EVERYTHING THAT HAS LOST
ITS JUSTIFICATION.

PRESERVE EVERYTHING THAT HAS NOT.

Neither responsibility is subordinate
to the other.

Correction is not destruction.

Correction is not protection.

Correction is the restoration of fidelity
at the precise location of failure.

FIDELITY GOVERNS WHAT IS REMOVED.

FIDELITY GOVERNS WHAT IS RETAINED.

## Appendix B. The generator

*A reader's manual for the remark after Proposition 5.9 and for sections 6 and 7, followed by a proposed formal development. The manual restates. The formal development proposes a general theorem: its hinge is proved in part 6 from Theorem 5.3, its parts I and II hold in the monotone case by Proposition 7.6, and the rest is open (section 11, item 13).*

### The central result

The location of failure determines
the admissible route of correction.

The generator does not merely convert
established failure into a constraint
on further construction.

It distinguishes which kind of response
the established failure permits.

A failure of rendering does not require
the same response as a failure of inference.

A failure of justification does not require
the same response as a failure of authority.

The type of failure constrains
the type of repair.

THE GENERATOR IS TYPE-DIRECTED.

Correction is not merely an operation
that maintains established structure.

Correction can generate new structure.

A precisely located failure may disclose
a distinction that the existing rendering
did not preserve.

It may expose an unrecognized dependency.

It may establish the insufficiency
of an existing justification.

It may identify a boundary that had not
previously been distinguished.

The failure to establish one result
can establish another.

That second-order knowledge becomes
available for further construction.

### The generative relation

```
LOCATED FAILURE
        ↓
ESTABLISHED CONSTRAINT
        ↓
ADMISSIBLE RESPONSE CLASS
        ↓
PRESERVATION OF SURVIVING JUSTIFICATION
        ↓
CANDIDATE REPAIR OR NEW CONSTRUCTION
        ↓
LAWFUL ADJUDICATION
        ↓
ESTABLISHMENT · SUSPENSION · CORRECTION · STOP
```

The generator does not necessarily
determine a unique construction.

It determines constraints under which
further construction may lawfully proceed.

Every candidate remains subject
to its own test.

Generation is not certification.

Admissibility is not sufficiency.

Possibility is not obligation.

The generator is not failure itself.

The generator is the lawful conversion
of established failure into a constraint
on further construction.

Failure becomes informative.

Information becomes constraint.

Constraint guides construction.

Construction produces new structure
subject to further adjudication.

### The three operations

1. DIAGNOSIS

Establish what has failed.

Locate the failure.

Determine which dependencies are affected.

Distinguish failure of the source
from failure to reach the source.

2. PRESERVATION

Withdraw certifications whose
justification has failed.

Retain certifications whose
justification survives.

Preserve independent justification.

Do not manufacture a contrary verdict.

3. GENERATION

Determine which further responses
the established failure permits.

Construct only within the constraints
disclosed by the failure.

Subject every new construction
to its own adjudication.

Stop where further construction
is impossible, unauthorized
or not owed.

### The role of negative knowledge

A failed assessment may establish
a positive boundary result.

A rendering cannot preserve
a required distinction.

An inference cannot support
a particular conclusion.

A justification cannot license
a particular crossing.

An authorization cannot permit
a particular action.

These findings constrain subsequent
construction without determining
its complete form.

The generator does not manufacture
a positive source verdict from
a negative assessment result.

It generates knowledge of constraint.

### The location governs the route

SOURCE

Under an extended source semantics,
the source claim may itself be undetermined.

A finer rendering cannot resolve
intrinsic source-level indeterminacy
merely by representing the same source
more faithfully.

The source may require additional
conditions, a revised claim,
or the preservation of indeterminacy.

A revised claim is a new object
of adjudication.

Source-level semantic indeterminacy
remains outside the present
fibre formalism.

RENDERING

The rendering may identify source states
that differ with respect to P.

A finer rendering may recover
the required distinction.

The failed rendering establishes
a constraint on any sufficient rendering.

It does not necessarily establish
how that rendering can be constructed.

ASSESSMENT

The rendering may preserve the
distinctions required to determine P.

The assessment may nevertheless fail
to establish the permitted verdict.

A better assessment may be possible
without changing the rendering.

Changing the rendering is not
automatically required.

JUSTIFICATION

The local assessment may be sound
while its return remains unjustified.

A new justification may establish
the required crossing.

The existing local result need not
be discarded merely because
its return has failed.

AUTHORIZATION

The verdict may be correct and justified
while the proposed action is unauthorized.

Neither a finer rendering,
a stronger proof,
nor an additional justification
automatically supplies jurisdiction.

The required authorization must
be independently established.

Otherwise the proposed action must stop.

The established knowledge may survive
the prohibition on its use.

### The type-clean response

A rendering failure permits consideration
of a different rendering.

An assessment failure permits consideration
of a different assessment.

A justification failure permits consideration
of a different justification.

An authorization failure requires
jurisdictional resolution or cessation.

Source-level indeterminacy requires
respect for the source semantics.

These are admissible response classes.

They are not guaranteed solutions.

A particular failure may admit
several lawful responses.

It may admit none.

Several failures may coexist.

The diagnosis must distinguish
their respective dependencies.

The generator must not assume
that every failure is a missing distinction,
that every missing distinction is recoverable,
or that every recoverable distinction
must be recovered.

### The role of non-destructive correction

Theorem 7.1 establishes the composition
of justified verdict transports.

Proposition 7.3 establishes the correction
of failed dependencies and the survival
of justified prefixes.

Proposition 6.15 constrains the reuse
of existing justification.

The generator therefore need not begin
from an empty architecture.

It begins from what remains justified.

Affected dependencies must be examined.

Unaffected justification survives.

Recovered dependencies may restore
previously suspended certifications
where the required conditions hold.

Newly constructed dependencies require
their own justification.

The generator inherits established structure
without inheriting invalidated certification.

If every correction destroyed the
entire preceding construction,
knowledge would repeatedly return
to its starting point.

Valid local results survive
the failure of their return.

Previously established distinctions
remain available.

Recovery begins from surviving structure,
not from an arbitrary new beginning.

The next construction can therefore
inherit established knowledge while
responding to newly established constraints.

Correction becomes cumulative.

### The generative invariant

What has failed must be withdrawn.

What survives must be preserved.

What the failure establishes
must be distinguished.

What remains undetermined
must remain undetermined.

What is newly constructed
must undergo its own adjudication.

The generator operates through
these simultaneous responsibilities.

Neither preservation nor novelty
is the governing criterion.

FIDELITY IS THE GOVERNING CRITERION.

### The two directions of fidelity

FIDELITY TO WHAT SURVIVES

Established knowledge must not be destroyed
merely because another dependency fails.

FIDELITY TO WHAT IS DISCLOSED

A newly established limitation must not
be ignored merely because it disrupts
the existing architecture.

The first prevents destructive correction.

The second prevents protective stagnation.

Together they permit structural development
without abandoning adjudication.

The generator is neither conservative
nor progressive by preference.

It preserves where preservation is justified.

It changes where change is required.

It constructs where construction is admissible.

It stops where responsibility is complete.

### The generator and jurisdiction

A corrector may establish a new constraint.

That constraint may contribute
to subsequent construction.

The corrector does not thereby acquire
authority over the architecture.

The discovery of a missing distinction
does not confer ownership of the source.

The discovery of a valid repair
does not confer authorization to implement it.

Knowledge can be received
without jurisdiction being transferred.

The generator must preserve
the distinction between contribution,
certification and authority.

KNOWLEDGE DOES NOT MANUFACTURE JURISDICTION.

The corrector does not merely
remove invalid conclusions.

A lawful correction may establish
a distinction previously unavailable.

It may identify a dependency
previously unrecognized.

It may reveal the precise condition
under which a crossing can be recovered.

The correction itself becomes
an object of knowledge.

It can contribute to subsequent
construction without acquiring
authority over that construction.

Correctness does not create jurisdiction.

The generator remains subject
to the same discipline as the
architecture it develops.

### The stopping condition

Failure is not an objective.

Error is not a resource to be
manufactured deliberately.

Correction is not an obligation
to produce novelty.

A valid result may simply survive.

An established obligation may
simply be complete.

A newly identified constraint may
not yet admit a known solution.

The generator supplies a possibility
of further construction.

It does not guarantee that every failure
has a recoverable solution.

Nor does it convert the availability
of further construction into an
obligation to continue.

The stopping rule remains governing.

The generator does not make
continued activity obligatory.

An established boundary may be
the complete result of an assessment.

A necessary condition may be known
without a sufficient construction
being available.

A sufficient construction may be available
without authorization to implement it.

A repair may be possible
without being owed.

The availability of further construction
does not make further construction owed.

Generation remains subordinate
to the stopping rule.

An unresolved claim may remain unresolved.

An unauthorized action may remain prohibited.

A completed responsibility may remain complete.

### The formal construction

The generator operates on certifications
and their dependencies rather than
on truth values alone.

This permits correction, preservation
and generation to become operations
within the same mathematical architecture.

A failed certification does not
necessarily establish a failed claim.

A surviving certification does not
require every preceding construction
to remain unchanged.

An established limitation can supply
a constraint on further construction.

The generator connects these
three structural possibilities.

### 1. The adjudication state

Define an adjudication state:

S = (G, J, B, U, A)

where:

G — TYPED DEPENDENCY ARCHITECTURE

The objects, renderings, assessments,
justifications and dependencies
through which certifications are established.

J — JUSTIFICATION STRUCTURE

The existing grounds of certification,
including alternative justification routes
and conjunctive dependencies.

B — ESTABLISHED BOUNDARY RESULTS

The justified record of limitations,
failed dependencies, insufficient renderings
and inadmissible crossings.

U — UNRESOLVED OBLIGATIONS

The claims, assessments and responsibilities
that remain undetermined or incomplete.

A — AUTHORIZATION STRUCTURE

The independently specified jurisdiction
governing certification, return,
revision and action.

The adjudication state contains not merely
what is established, but the grounds
on which it is established.

Truth, certification and authorization
remain separately typed.

### 2. The established failure

Let f denote a soundly established failure
within the adjudication state S.

The failure must identify:

Its actual object.

Its type.

Its location.

Its supporting justification.

Its affected dependencies.

Its demonstrated scope.

A suspected failure is not equivalent
to an established failure.

A failed attempt to establish P
is not an establishment of NOT P.

The failure itself must satisfy
the conditions of lawful adjudication
before it can govern correction.

### 3. The correction operator

Define a correction operator:

C_f : S → S_f

where S_f is the corrected adjudication
state following established failure f.

The operator must:

Withdraw the certifications whose
required dependencies have failed.

Preserve certifications supported
by surviving sufficient justifications.

Preserve independently justified results.

Record the newly established boundary.

Update the unresolved obligations
where an obligation is affected.

Respect the independently specified
authorization structure.

The failure of one justification route
does not establish the failure
of every route to the same claim.

Where at least one complete, sufficient
and valid justification survives,
the corresponding certification survives.

Where no sufficient justification survives,
the certification is withdrawn.

The underlying claim is not thereby
assigned the opposite truth value.

### 4. The dependency semantics

A general dependency architecture
must distinguish between:

CONJUNCTIVE DEPENDENCIES

Several conditions are jointly required
for a certification to remain established.

Failure of a required condition
invalidates that particular certification.

ALTERNATIVE JUSTIFICATIONS

Several independently sufficient routes
may establish the same claim.

Failure of one route does not invalidate
certification through another surviving route.

RECURSIVE DEPENDENCIES

Some architectures contain dependencies
that cannot be represented as a simple
linear sequence or acyclic graph.

Circular support must not be mistaken
for independently established justification.

A general construction must specify
the admissibility conditions governing
recursive certification.

The correction operator must distinguish
these dependency types.

Simple downstream reachability
is insufficient.

The relevant question is not merely
whether a claim is connected to a failure.

It is whether a sufficient justification
for that claim survives the failure.

### 5. The generative constraint

An established failure may induce
a constraint on admissible responses:

f ↦ K_f

where K_f denotes the justified constraints
disclosed by failure f.

The failure does not necessarily determine
a complete solution.

It may establish a necessary condition
that any sufficient solution must satisfy.

This is the generative passage:

```
ESTABLISHED FAILURE
        ↓
JUSTIFIED BOUNDARY
        ↓
CONSTRUCTION CONSTRAINT
```

The constraint must itself be justified.

It must not exceed the scope
of the established failure.

The failure of one candidate does not
automatically establish the impossibility
of an entire construction class.

### 6. The mathematical hinge

Consider the fibre formalism
of section 5.

Let:

P : D → {0, 1}

be a source predicate.

Let:

r : D → R

be a rendering.

Suppose there exist x, y ∈ D such that:

r(x) = r(y)

but:

P(x) ≠ P(y)

By Theorem 5.3,
P does not factor through r on D.

By Theorem 5.7, the corresponding
mixed fibre cannot support a determinate
D-correct verdict.

The rendering is insufficient
with respect to P.

Now consider any replacement rendering:

r' : D → R'

that is sufficient for P on D.

Necessarily:

r'(x) ≠ r'(y)

PROOF

Suppose instead that:

r'(x) = r'(y)

Then x and y belong to the same
fibre of r'.

Since:

P(x) ≠ P(y)

that fibre is mixed.

By Theorem 5.3, P cannot factor
through r' on D.

This contradicts the presumed
sufficiency of r'.

Therefore:

r'(x) ≠ r'(y)

QED.

### 7. Negative knowledge generates a positive constraint

The preceding result establishes
a precise generative operation.

The failure of r does not establish P.

It does not select a unique replacement r'.

It does not establish that a replacement
rendering is practically available.

It establishes a necessary distinction
that every sufficient replacement
rendering must preserve.

The negative result generates
a positive construction constraint.

This is not a reversal of the
source truth value.

It is the establishment of knowledge
about the conditions of sufficient rendering.

The second-order result becomes
a condition of further construction.

### 8. The generator operator

Define a set-valued generator:

Γ(S, f) = {S' | Adm(S, f, S')}

where:

Adm(S, f, S')

denotes the admissibility relation
between the original adjudication state,
the established failure
and a candidate successor state.

The generator is set-valued because
a failure need not determine
a unique admissible construction.

Several successor constructions
may be possible.

One successor construction
may be possible.

No constructive successor
may be possible.

The admissibility relation must distinguish
candidate construction from certification.

A candidate may satisfy the established
construction constraints without yet
possessing sufficient justification.

Membership in a candidate construction
class does not itself establish
the candidate's correctness.

### 9. The admissibility conditions

A lawfully certified successor state
must satisfy the following conditions.

PRESERVATION

Surviving sufficient justifications
remain available.

INVALIDATION

Certifications whose necessary grounds
have failed are not retained
as established without replacement grounds.

CONSTRAINT FIDELITY

The successor respects the justified
boundary established by failure f.

TYPE FIDELITY

The response addresses the actual
type and location of failure.

JUSTIFICATION REUSE

Existing justification may be reused
where its type, assumptions, domain
and dependencies remain applicable.

Changed conditions must be examined.

SOUND EXTENSION

Newly established certifications
possess valid supporting justification.

JURISDICTIONAL SEPARATION

Correctness and justification
do not manufacture authorization.

STOPPING

The availability of further construction
does not establish an obligation
to continue.

These conditions govern admissibility.

They do not establish in advance
that a constructive successor exists.

### 10. The general formal generator theorem

PROPOSED THEOREM

Let S be an adjudication state over
a typed dependency architecture
with an explicit justification semantics.

Let f be a soundly established failure
within that architecture.

Assume:

The affected dependencies are identifiable
under the declared semantics.

Surviving sufficient justifications
can be distinguished from invalidated
justification routes.

The established failure induces
justified constraints on admissible
further responses.

New certifications require sound
supporting justification.

Authorization is independently typed.

Then the corrected state S_f
and the admissible successor class
Γ(S, f) must satisfy the following
structural properties:

I. PRESERVATION

Every certification possessing
a surviving sufficient justification
remains established, subject to
its unchanged claim and conditions.

II. INVALIDATION

No certification whose sufficient
justifications have all failed
remains established without
a new sufficient justification.

III. CONSTRAINT GENERATION

Every admissible constructive successor
respects the justified constraints
induced by f.

IV. TYPE FIDELITY

No response substitutes one type
of responsibility for another.

V. SOUND EXTENSION

Every newly certified result
is supported by sufficient
and applicable justification.

VI. JURISDICTIONAL SEPARATION

No establishment of correctness
or justification alone creates
authority to certify, revise,
govern or act.

VII. PERMISSIBLE CESSATION

The absence of an admissible
constructive successor does not
invalidate surviving knowledge.

The existence of an admissible
constructive successor does not
make its construction obligatory.

### 11. The proof obligations

The general theorem requires more
than stipulating its conclusions
as admissibility conditions.

A complete formal construction
must demonstrate:

A precise semantics for sufficient
justification.

A rule for conjunctive dependencies.

A rule for alternative justifications.

A treatment of recursive dependencies.

A well-defined correction operator.

A characterization of affected
and surviving certifications.

A justified relation between
established failures and
construction constraints.

A distinction between candidate
successors and certified successors.

Conditions under which correction
and generation preserve soundness.

Conditions governing repeated
corrections and successive generation.

An independently typed
authorization semantics.

The fibre construction supplies
a concrete proven instance
of constraint generation.

Proposition 7.6 discharges the rules
for conjunctive dependencies,
alternative justifications
and circular support
in the monotone case,
and with them parts I and II.

The general dependency construction
must establish how that principle
extends across response types.

The existence of useful or nontrivial
constructive successors cannot
be assumed from admissibility alone.

The general theorem remains open.

### 12. Structural accumulation

Let E(S) denote the set of claims
currently possessing established
certification in state S.

Let B(S) denote the justified
boundary knowledge available in S.

After a lawful correction:

E(S_f) may be smaller than E(S).

At the same time:

B(S_f) may contain a newly
established limitation.

The set of certified source claims
can contract while justified knowledge
about the architecture expands.

A withdrawn certification is not
necessarily a total loss of knowledge.

Its withdrawal may establish
a previously unrecognized dependency,
insufficiency or boundary.

The newly established boundary
can constrain subsequent construction.

This does not prove that the total
stock of knowledge increases
under every correction.

It establishes that structural
development cannot be measured
solely by the number of positive
source verdicts.

Progress is not identical
to accumulation of affirmation.

### 13. Recursive generation

The generator may operate successively:

```
S₀
 ↓
ESTABLISHED FAILURE f₀
 ↓
CORRECTION C_f₀
 ↓
SURVIVING JUSTIFICATION
 ↓
ESTABLISHED CONSTRAINT K_f₀
 ↓
ADMISSIBLE CONSTRUCTION
 ↓
ADJUDICATION
 ↓
S₁
 ↓
ESTABLISHED FAILURE f₁
 ↓
CORRECTION C_f₁
 ↓
...
```

Each successive state inherits
what remains justified.

Each newly established limitation
may constrain further construction.

Each newly constructed certification
requires its own justification.

The sequence need not converge.

It need not continue indefinitely.

It need not produce a unique
terminal architecture.

Convergence, termination, recoverability
and cumulative soundness require
their own declared conditions.

The generator permits development.

It does not guarantee completion.

### 14. The generator is not its output

A generator may produce
several admissible candidates.

The existence of the candidates
does not establish any candidate.

Construction is not proof.

Admissibility is not sufficiency.

Sufficiency is not authorization.

Authorization is not obligation.

The generator remains distinct
from the structures it generates.

Every generated structure
remains subject to adjudication.

The generator itself must remain
subject to correction.

### 15. The established foundation

Sections 5 to 7 supply:

Theorem 5.3:

The factorization criterion
for sufficient rendering.

Theorem 5.7:

The maximal D-correct fibre verdict.

Theorem 7.1:

Composition of justified verdict transports.

Proposition 7.3:

Correction at the failed dependency
and preservation of the justified prefix.

Proposition 7.6:
Correction in a monotone justification
network: preservation and invalidation.

Proposition 6.15:

Conditions governing the reuse
of existing justification.

Together, these supply a foundation
for non-destructive, type-directed
structural generation.

The concrete fibre constraint result
demonstrates one mathematical instance
of the generative passage.

The general formal generator theorem
requires the additional dependency,
admissibility and jurisdictional
semantics specified above.

The foundation is established
in sections 5 to 7.

The general construction remains open.

### The structural shift

Correctability is ordinarily understood
as the ability to remove error.

Non-destructive correction introduces
a further possibility:

The ability to retain established knowledge
while converting newly established
limitations into constraints on
further construction.

An architecture need not remain unchanged
in order to preserve coherence.

It can develop through fidelity
to what survives examination.

It can acquire new distinctions
through the examination of its boundaries.

It can recover without starting again.

It can generate without abandoning
what remains established.

The generator is therefore not
the production of novelty.

It is the possibility of lawful
structural accumulation.

### The deeper consequence

Correction can disclose a constraint.

A constraint can distinguish
admissible construction
from inadmissible construction.

That distinction can guide
the generation of new structure.

Non-destructive correction ensures
that surviving knowledge remains available.

Type-directed generation ensures
that the response corresponds
to the actual location of failure.

The architecture therefore need not
choose between preservation and development.

Both remain governed by fidelity.

New knowledge can arise
from the examination of existing knowledge.

New structure can arise
from the establishment of its boundaries.

The architecture can develop
without treating novelty as an objective
or permanence as a condition of coherence.

### Final result

The generator is not error.

The generator is not novelty.

The generator is not endless correction.

The generator is the lawful conversion
of established limitations into constraints
on admissible further construction.

Diagnosis establishes the location.

Preservation retains what survives.

The location constrains the response.

Adjudication governs what is generated.

Jurisdiction governs what may be done.

The stopping rule governs completion.

CORRECTION MUST PRESERVE
WHAT REMAINS JUSTIFIED.

THE LOCATION OF FAILURE DETERMINES
WHAT MAY LEGITIMATELY HAPPEN NEXT.

THE TYPE OF FAILURE
CONSTRAINS THE TYPE OF REPAIR.

GENERATION IS NOT CERTIFICATION.

FIDELITY GOVERNS PRESERVATION.

FIDELITY GOVERNS CORRECTION.

FIDELITY GOVERNS GENERATION.

A failure may disclose a boundary.

A boundary may establish a constraint.

A constraint may guide new construction.

A new construction may establish
a distinction previously unavailable.

What survives remains available.

What fails is corrected.

What is generated is tested.

What remains open is not forced
into premature completion.

The architecture can accumulate
knowledge through its own correction.

CORRECTION IS NOT MERELY MAINTENANCE.

PRESERVATION IS NOT STAGNATION.

FAILURE IS NOT NECESSARILY LOSS.

A LAWFULLY ESTABLISHED LIMITATION
CAN BECOME A CONDITION
OF FURTHER CONSTRUCTION.

THE GENERATOR IS NOT ERROR.

THE GENERATOR IS FIDELITY
OPERATING THROUGH CORRECTION,
PRESERVATION AND RECOVERABILITY.

THE GENERATOR IS THE POSSIBILITY
OF STRUCTURAL DEVELOPMENT
WITHOUT EPISTEMIC RESET.

PROGRESS IS NOT EQUIVALENT
TO AN INCREASING NUMBER
OF POSITIVE VERDICTS.

PROGRESS IS THE ACCUMULATION
OF JUSTIFIED DISTINCTIONS.

CORRECTION BECOMES
A MECHANISM OF FREMDRIFT.
