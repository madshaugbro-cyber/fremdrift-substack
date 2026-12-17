# FREMDRIFT — The Will of the Future

## The Mathematics of Available and Actual Continuation

Relations · necessity · selection · agency · non-compulsory passage

Mathematical investigation · R1 · 23 November 2026 · companion to
Laboratory 4

Structural · non-ontological · type-clean · correctable · open

## Typing

Source: the essay The Will of the Future (10 November 2026) and Laboratory
4, The Architecture of Rose, whose responsibilities of Passage (Victoria
Second) and Necessity (Kayla Second) this investigation renders. The
framework is master; the continuation structures below are a known
rendering (relations on a set of states). Results already proved in
Laboratory 4 are cited, not re-credited. The new content is the
agent-indexed problem of §9.

Claim types as in Laboratories 0 to 9: architectural commitment,
definition, assumption, proposition (proved in full), countermodel, open
problem, research obligation.

## 0. Governing question

Can a structured field determine which continuations are available without
determining which continuation is actualized?

The investigation distinguishes five responsibilities:

1. Availability: which continuations are permitted by a specified relation.
2. Necessity: which continuations are compulsory under specified
assumptions.
3. Selection: which available continuation is chosen by an additional rule.
4. Actualization: which continuation occurs.
5. Agency: whether an actualization can be attributed to an agent under an
independently specified criterion.

No identification between these responsibilities is permitted without a
bridge. The investigation does not define free will as randomness,
self-origination or absence of constraints. Its purpose is to establish the
mathematical structure of non-compulsory continuation, then identify what
additional structure would be required to represent agency.

Correspondence with Laboratory 4: availability, admissibility and
obligation are distinct predicates (Laboratory 4, Theorem 4.3); the access
chain from Available to Executed has no link that entails the next (Theorem
4.6); a push makes a coordinate available and is not a command (Definition
4.14 and the remark after Proposition 4.16).

## 1. The continuation field

*Definition 1.1 (continuation structure).* A continuation structure is a
pair 𝓕 = (X, R), where X is a set of states and R ⊆ X × X is an
availability relation. For x ∈ X,

F(x) = {y ∈ X : x R y}

is the set of continuations available from x. A state is open if F(x) ≠ ∅,
branching if F(x) has at least two distinct elements, locally single-valued
if F(x) has exactly one element, and terminal if F(x) = ∅. These are
properties of the specified relation, not metaphysical properties of the
world.

## 2. Availability is not actualization

*Definition 2.1 (actual continuation).* An actual continuation is a partial
function α : X ⇀ X such that α(x) ∈ F(x) whenever α(x) is defined.
Actualization respects availability. The function α is additional data and
is not in general recoverable from R.

**Proposition 2.2 (underdetermination by availability).** If F(x) contains
distinct elements a and b, there are two actual continuations, each defined
at x and compatible with the same availability relation, with α₁(x) = a and
α₂(x) = b.

*Proof.* Define α₁ and α₂ on the domain {x} by α₁(x) = a and α₂(x) = b.
Since a, b ∈ F(x), both satisfy Definition 2.1. They share the continuation
structure and disagree at x. ∎

A branching availability relation does not determine an actual
continuation. This is a theorem about the data supplied; it does not
establish that physical causation is indeterministic.

## 3. When does structure force continuation?

**Theorem 3.1 (unique compatible continuation).** For a state x, every
compatible actual continuation defined at x has the same value if and only
if |F(x)| ≤ 1. If F(x) = ∅, no compatible actual continuation is defined at
x. If F(x) = {y}, every compatible actual continuation defined at x has
value y. If |F(x)| ≥ 2, compatible actual continuations with different
values exist.

*Proof.* If F(x) is empty, there are no compatible values. If it is a
singleton, compatibility forces its member. If it contains distinct a and
b, Proposition 2.2 gives two compatible actual continuations with different
values. The cases are exhaustive. ∎

Uniqueness of a permitted successor does not imply that a transition
occurs; it implies only that any transition satisfying the relation uses
that successor. Unique availability ≠ compulsory occurrence. Compulsory
occurrence needs an additional progress condition.

## 4. The necessity of passage

*Definition 4.1 (progress condition).* A progress condition at x requires
the actual continuation to be defined at x.

**Proposition 4.2 (forced passage).** If F(x) = {y} and progress is
required at x, every compatible actual continuation satisfies α(x) = y.

*Proof.* Progress requires α(x) to exist, compatibility requires α(x) ∈
F(x), and F(x) = {y}. ∎

**Proposition 4.3 (required but not executable).** If F(x) = ∅ and progress
is required at x, no compatible actual continuation satisfies the
requirement.

*Proof.* Progress requires α(x) to be defined, and compatibility requires
α(x) ∈ F(x) = ∅. ∎

Forced passage has two independent requirements, a unique admissible
successor and a requirement that passage occur; neither substitutes for the
other. Proposition 4.2 renders Laboratory 4, Definition 5.24: with an
outstanding obligation and every lawful route beginning with the same
action, that action is individually necessary. The progress condition
renders the outstanding obligation O(x) ≠ ∅, and F(x) the declared lawful
routes. Proposition 4.3 renders Laboratory 4, Proposition 5.68: an
outstanding obligation with no lawful route requires further action but
makes no action necessary. Without a progress condition, Laboratory 4,
Theorem 5.25 (i) applies: however many continuations are available, none is
required.

## 5. History does not determine continuation merely by being history

A history is a finite sequence h = (x₀, x₁, …, x_n) with x_i R x_{i+1} for
each i < n; its terminal state is x_n. Its available extensions are

Ext(h) = {(x₀, …, x_n, y) : y ∈ F(x_n)}.

**Proposition 5.1 (shared history, divergent extension).** If F(x_n)
contains two distinct elements, the same history admits two distinct
one-step extensions.

*Proof.* For distinct a, b ∈ F(x_n), (h, a) and (h, b) are valid and
distinct extensions. ∎

The complete record of the declared finite history does not determine its
extension wherever the relation branches. Boundary: this does not refute
determinism. A deterministic law could include further state variables or a
selection rule not represented in (X, R). The proposition establishes
underdetermination relative to the declared structure, not relative to
every possible causal description. Compare Laboratory 4, Theorem 4.5: time
order is not dependency order.

## 6. Selection is additional structure

*Definition 6.1 (selection rule).* A selection rule is a partial function s
: X ⇀ X with s(x) ∈ F(x) wherever defined. Selection rules can be
deterministic, or represented probabilistically by distributions supported
on F(x). Neither is, by definition, agency.

**Proposition 6.2 (determinization by enrichment).** If a selection rule s
is defined at x, the enriched structure (X, R, s) determines the selected
continuation at x.

*Proof.* The selected continuation is s(x), supplied as part of the
enriched structure. ∎

That availability alone does not determine actualization does not prevent a
richer structure from determining it: underdetermination by R ≠
underdetermination by every enrichment. Compare Laboratory 4, Proposition
5.20: fixed data and a finite bound do not determine a unique decision
among retain, correct, release and stop.

## 7. Non-compulsory continuation

*Definition 7.1 (non-compulsory alternative).* At x, an available
continuation a ∈ F(x) is non-compulsory relative to R if some compatible
actual continuation defined at x does not select a.

**Proposition 7.2.** An available continuation a is non-compulsory relative
to R if and only if F(x) ∖ {a} ≠ ∅.

*Proof.* If b ≠ a is available, the actual continuation selecting b
witnesses non-compulsion. Conversely, a compatible actual continuation
defined at x that does not select a selects an element of F(x) ∖ {a}. ∎

This renders the statement that a path can be available without being
taken. It concerns structural possibility, and does not yet assert that a
particular agent has the power to take either path.

## 8. Agency is not equivalent to branching

Model A (deterministic selection): F(x) = {a, b}, s(x) = a. The relation
branches; the enriched model selects a.

Model B (random selection): F(x) = {a, b} with a probability distribution
giving positive probability to each successor. The model branches and
selection is stochastic.

Model C (agent-indexed selection): a set G of agents and a relation E ⊆ G ×
X × X, where (g, x, y) ∈ E records that continuation y is attributed to
agent g at x, subject to (g, x, y) ∈ E ⇒ x R y. This is an
agency-attribution structure. Introducing G or E does not establish
substantive agency; that needs independent criteria.

The three models show branching ⇏ agency and randomness ⇏ agency.

## 9. The agency reconstruction problem

The next question is whether agency can be characterized relationally
without requiring the agent to originate the field of possibilities. Let an
agent g be embedded in (X, R). The agent need not be the author of X or R.
We seek an additional structure 𝒜_g describing the agent's relation to
available continuations. A satisfactory formulation must distinguish:

1. Access to an alternative.
2. Capacity to realize an alternative.
3. Attribution of a realized continuation.
4. Dependence on prior conditions.
5. Determination by a complete selection rule.

These are not automatically equivalent.

Research obligation 9.A. Construct a nontrivial notion of agent-indexed
continuation satisfying explicit axioms. Determine whether its agency
properties are preserved under suitable morphisms. Identify examples and
countermodels.

No theorem of free will is claimed.

## 10. Relation to the Negative Simplex and Laboratory 9

Let C ⊆ X be a candidate class and A ⊆ X an admissible domain. Certified
exclusion establishes that certain candidate continuations cannot satisfy
specified necessary conditions. After exclusion, the surviving continuation
field may contain no continuation, exactly one, or several. These are
distinct outcomes.

**Proposition 10.1 (exclusion does not select).** Suppose exclusion reduces
F(x) to a nonempty subset F_adm(x). Knowledge of F_adm(x) alone does not
determine whether passage occurs, and if F_adm(x) has at least two members
it does not determine which successor is selected.

*Proof.* The admissible set specifies possible values and contains no
progress requirement. For a branching admissible set, Proposition 2.2 gives
distinct compatible actual continuations. ∎

The Negative Simplex governs exclusion. It does not acquire responsibility
for actualization.

## 11. Relation to Laboratory 10

Laboratory 10 asks when an object can be characterized through its
relations. This investigation asks when an agent can be characterized
through its relations to possible and actual continuations. The questions
are connected and not identical. Relational determination of an agent's
identity does not determine every continuation attributed to the agent, and
determination of a continuation does not give a complete relational
characterization of the agent: identity ≠ trajectory. The two need separate
bridges.

## 12. Countermodels

Countermodel A (branching without agency). A nondeterministic transition
graph has several successors and no agents.

Countermodel B (unique availability without occurrence). A state has one
permitted successor and the actual continuation is undefined there.

Countermodel C (history with a hidden selector). Two extensions are
compatible with the recorded history, and an additional deterministic
selector fixes one. Incomplete reconstruction does not establish causal
indeterminism.

Countermodel D (randomness without authorship). A stochastic transition
chooses between available successors.

Countermodel E (attribution without capacity). An attribution relation
assigns a transition to an agent that has no represented control over it.
Attribution does not establish the capacity to do otherwise.

## 13. Governing invariants

WF.1 Availability is not actualization.

WF.2 Unique availability is not compulsory occurrence.

WF.3 Branching is not agency.

WF.4 Randomness is not agency.

WF.5 Incomplete history is not causal indeterminism.

WF.6 Selection is additional structure.

WF.7 Exclusion does not select.

WF.8 Identity does not determine trajectory without further assumptions.

WF.9 Not being the first author does not logically eliminate agency.

WF.10 A mathematical representation of agency is not, by itself, proof of
metaphysical free will.

## 14. Status

Proved, elementary deductions from the stated definitions: Propositions
2.2, 4.2, 4.3, 5.1, 6.2, 7.2 and 10.1; Theorem 3.1.

Renderings of results proved in Laboratory 4, cited: Proposition 4.2
(Definition 5.24); Proposition 4.3 (Proposition 5.68); §0 and §7 (Theorems
4.3 and 4.6); §6 (Proposition 5.20); §5 (Theorem 4.5).

Constructed: continuation structures, actual continuations, selection
rules, an agent-indexed attribution relation.

Countermodels: A to E.

Open: a nontrivial relational characterization of agency, including
capacity, attribution and lawful transport (§9). This is the
investigation's own contribution to Laboratory 4's open program.

Not claimed: a proof or disproof of metaphysical free will.

Review. The proofs were checked by Claude. None has been independently
reviewed.

## 15. Terminal question

Under what additional mathematical conditions can an agent's relation to
available continuations constitute genuine selection capacity rather than
merely a record of which continuation occurred?

It is not answered by branching, by randomness, or by determinism or its
negation alone. It requires a mathematical account of the relation between
an agent, a structured field of possibilities, and the actualization of one
continuation.

## Final principle

No first author required.

No fixed destiny required.

An available path is not a compulsory path.

An actual path is not the entire field of possibility.

And the field of possibility does not, by itself, select its future.

End — The Will of the Future · Mathematical investigation · R1
