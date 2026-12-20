# DC Contract · Part III · Decomposition criteria and stopping

Dec 17, 2026 · Chief

**A cut is allowed only where it makes the whole easier: the children plus their interfaces plus the merge must cost less than the parent, and together they must rebuild exactly the parent’s goal.** Splitting stops at an atom. Rules DC-20 to DC-34. Part of the Decomposition Contract v1.0.

## III.1 What a decomposition is

A decomposition of a problem P is a four-part object. None of the four parts is optional, and all four are written before any child starts work (DC-20).

```math
D(P) = \big(\{P_1, \dots, P_n\},\ I,\ E,\ \oplus\big)
```

| Part | Meaning |
| --- | --- |
| P1 to Pn | The child problems, each with its own card (I.1) |
| I | The interfaces: for each seam, what crosses it and the interface contract (Part IV) |
| E | The dependency edges: Pj depends on Pi when Pj needs an output of Pi (Part V) |
| ⊕ | The merge operator that builds the parent result from the verified child results (Part VII) |

There are two kinds of decomposition node:

- An **AND node** needs every child. Its soundness obligation is that the child goals, together with the merge, imply the parent goal.
- An **OR node** holds alternative approaches to the same goal. One verified alternative is enough. Alternatives are ordered, and each has its own budget and kill criterion (DC-32).

```math
\text{AND:}\quad \Big(\bigwedge_{i=1}^{n} G_i\Big) \wedge \mathrm{Merge}_{\oplus} \;\models\; G
\qquad\qquad
\text{OR:}\quad \exists\, i:\ G_i \models G
```

Every child inherits the parent’s constraints restricted to its own scope, and adds the constraints of the interfaces it touches. A child can never relax a parent constraint.

## III.2 The axes of a cut

Every split cuts along one named axis (DC-21). Naming the axis forces the agent to check that the axis fits the problem, and it tells a reviewer what kind of interface to expect.

| Axis | Cut the problem into | Fits when | Typical interface | Main risk |
| --- | --- | --- | --- | --- |
| Goal | Sub-goals or milestones whose conjunction is the goal | The goal is a conjunction of separately checkable conditions | Shared final state | Hidden coupling between sub-goals |
| Stage | Steps of a pipeline: gather, transform, produce | Work flows one way through distinct phases | The artifact handed from stage to stage | A late stage reveals an early stage was wrong |
| Partition | Disjoint parts of the data or domain: files, regions, records, cases | The same work applies to many independent pieces | None between parts; a combine step at the end | Partition not total or not disjoint (DC-33) |
| Component | Parts of a system that own separate state | The result is a system with clear owners per part | The component contracts | Splitting by today’s components when the goal cuts across them |
| Constraint | One constraint at a time: correct first, then fast, then small | Constraints can be satisfied in order without undoing earlier ones | The verified result of the previous constraint | A later constraint forces a rewrite of an earlier step |
| Uncertainty | The unknown part (a spike) and the known part | One unknown decides the approach for the rest | The answer to the unknown | Building the known part before the spike lands |
| Abstraction | Design, then realization | The shape of the solution must be fixed before the details | The design document or interface contracts | Design that cannot be realized inside the constraints |
| Case | Exhaustive cases of the input or situation | Behavior differs sharply by case | The case predicate | Missing case; overlapping cases |

## III.3 The seam test

A seam is good when what crosses it is small compared with what it separates. The test has three parts, all required.

1. **Narrow interface.** The number of items that cross the seam (data fields, artifacts, assumptions, timing promises) is smaller than the number of decisions inside either side.
2. **Independent verification.** Each side can be checked against its own acceptance test without running the other side.
3. **Net saving.** The estimated cost of the children, their interfaces and the merge is lower than the estimated cost of solving the parent directly. The formula and its estimator are in MA.2.

```math
\mathrm{Gain}(D) = \widehat{\mathrm{cost}}(P) - \Big(\sum_{i} \widehat{\mathrm{cost}}(P_i) + \widehat{\mathrm{cost}}(I) + \widehat{\mathrm{cost}}(\oplus)\Big) > 0
```

The estimates are rough and that is acceptable. What matters is that the agent writes them, because a written estimate can be compared with the real spend later and improves the next estimate (DT-14).

## III.4 The coverage test

A decomposition must rebuild exactly the parent: not less, not more. Four checks, all decidable from the record:

| Check | Question | Fails when |
| --- | --- | --- |
| Complete | Do the child goals plus the merge imply the parent goal? | Some part of the parent goal is owned by no child and not checked by the merge |
| Exclusive | Does every output have exactly one producing child? | Two children write the same artifact or the same field |
| Constraints assigned | Is every parent constraint assigned to a child or to the merge check? | A constraint is owned by nobody |
| No creep | Is every child goal needed for the parent goal? | A child does work the parent goal does not require |

Work that fails the no-creep check is not done. It goes into the record’s parking lot and is named to the requester in the result, where they can turn it into a new problem.

## III.5 The atomicity test

A node is an atom, and is solved directly, when all five conditions hold:

1. **One owner, one sitting.** One agent can solve it inside one working context and inside `dc.atom_budget`.
2. **One test.** Its goal is checked by one acceptance test suite that the agent can run or read.
3. **No deciding unknown.** No open unknown would change the approach.
4. **No good seam.** No candidate split passes the seam test of III.3.
5. **Small interface.** Its outputs cross at most `dc.atom_max_interface_items` items.

Conditions 1 to 3 say the node is small enough. Condition 4 says splitting would not help. When 1 to 3 fail and 4 also fails, the node is hard and indivisible: DE-05 applies, and the usual remedy is an experiment that turns the deciding unknown into a fact.

## III.6 Shape bounds

| Parameter | Meaning | Default (example) | Why |
| --- | --- | --- | --- |
| `dc.min_children` | Fewest children in a split | 2 | A split into one child is a rename, not a decomposition |
| `dc.max_children` | Most children in one split | 7 | Beyond this the merge and the coverage check become the hard problem; add a level instead |
| `dc.max_depth` | Deepest level from root to atom | 5 | Deeper trees usually mean the root goal is too broad; reduce it again (Part II) |
| `dc.atom_budget` | Largest budget of an atom | 1 working context | Larger atoms fail without a witness |
| `dc.atom_max_interface_items` | Largest atom output surface | 10 items | Wider outputs hide a second problem |

All defaults are examples. The real values live in the parameter registry with their sources (Harmonization H-06; Y.9).

## III.7 Granularity

The right size of an atom depends on the solver, not only on the problem. Two failure modes bound it:

- **Too coarse.** The atom overflows one context, the solver loses track of constraints, and the result comes back without a usable witness.
- **Too fine.** The tree has so many atoms that interfaces and merges cost more than the work (atom dust, DA-02). Each extra seam adds a place where meaning can be lost.

The agent calibrates from its record: atoms that failed for size get a smaller budget next time; atoms that each took a tiny fraction of the budget get merged next time (DT-14).

## III.8 Diagrams and critical equations

**Split or stop.** The decision an agent makes at every node, in order.

```mermaid
flowchart TD
  N[Node with a written card] --> T{Trivial?<br/>dc.trivial_max_steps}
  T -- yes --> SV[Solve directly]
  T -- no --> AT{Atomic?<br/>all five conditions of III.5}
  AT -- yes --> SV
  AT -- no --> SE{A seam with Gain > 0?<br/>III.3}
  SE -- yes --> CV{Coverage test passes?<br/>III.4}
  CV -- yes --> SP[Split: children, interfaces,<br/>dependency edges, merge operator]
  CV -- no --> SE
  SE -- no --> DP{Depth below dc.max_depth?}
  DP -- yes --> WH[Solve the node whole,<br/>record why no seam]
  DP -- no --> ES[Escalate: indivisible<br/>hard problem, DE-05]
  SP --> N
```

**AND and OR nodes.** An AND node needs every child; an OR node needs one alternative.

```mermaid
flowchart TD
  R["Goal G (AND)"] --> A1[G1: data model]
  R --> A2["G2: transport (OR)"]
  R --> A3[G3: report]
  A2 --> O1[queue]
  A2 --> O2[polling]
```

**E1 Why splitting pays at all.** For a search over s binary choices, solving whole costs 2^s. If the choices fall into n independent groups, solving the groups separately costs n · 2^(s/n). With s = 40 and n = 4, that is about 10¹² against about 4,000.

```math
c_{\mathrm{whole}}(s) = 2^{s} \qquad\text{vs}\qquad c_{\mathrm{split}}(s, n) = n\, 2^{s/n} + c_{I} + c_{\oplus}
```

The gain exists only while the groups really are independent; every coupling between groups adds back cost through the interface term c\_I.

**E2 Coverage, formally (III.4).** With child goals Gᵢ, interface obligations I, merge ⊕ and constraint set C:

```math
\text{AND: } \Big(\bigwedge_{i} G_i\Big) \wedge I \;\models\; G, \qquad \text{OR: } \bigvee_{i} G_i \;\models\; G
```

```math
\mathrm{Out}_i \cap \mathrm{Out}_j = \varnothing \ (i \ne j), \qquad C = \bigcup_i C_i \;\cup\; C_{\oplus}, \qquad \mathrm{scope}\Big(\bigcup_i G_i\Big) \subseteq \mathrm{scope}(G)
```

The four lines say: complete, exclusive, every constraint assigned (to a child or to the merge), no scope creep.

**E3 Success probability of a split.** With pᵢ the probability that child i is solved and verified, and p⊕ that the merge holds:

```math
P_{\mathrm{AND}} = p_{\oplus} \prod_{i=1}^{n} p_i, \qquad P_{\mathrm{OR}} = 1 - \prod_{i=1}^{n} (1 - p_i)
```

Ten AND children at 0.95 each succeed together only about 60% of the time. This is why each child is verified before merge and why wide AND nodes are bounded by `dc.max_children`.

**E4 The best width of a split (III.7).** Let a node of size s cost α s^β to solve whole, with β > 1, and let each child add interface and merge cost κ. With n equal children:

```math
C(n) = \kappa\, n + \alpha\, n \Big(\frac{s}{n}\Big)^{\beta} = \kappa\, n + \alpha\, s^{\beta}\, n^{1-\beta}, \qquad n^{*} = \Big(\frac{\alpha (\beta - 1)\, s^{\beta}}{\kappa}\Big)^{1/\beta}
```

Below n\* the parts are still too hard; above it the interfaces cost more than they save. Atom dust (DA-02) is n far above n\*.

**E5 Seam quality (III.3).** Treat the elements of a problem as a weighted graph whose weights w are coupling strengths. A good seam cuts little weight relative to what it keeps together (normalised cut):

```math
\mathrm{Ncut}(A, B) = \frac{\mathrm{cut}(A,B)}{\mathrm{assoc}(A, V)} + \frac{\mathrm{cut}(A,B)}{\mathrm{assoc}(B, V)}, \qquad \mathrm{cut}(A,B) = \sum_{a \in A,\, b \in B} w_{ab}
```

Among candidate seams with Gain > 0, the agent prefers the lowest Ncut and the smallest interface.

**E6 Atomicity as a conjunction (III.5).** A node is atomic only when all five conditions hold; two of them are numeric:

```math
\mathrm{atomic}(v) \iff \bigwedge_{k=1}^{5} A_k(v), \qquad \text{with } \hat c(v) \le \texttt{dc.atom\_budget} \ \text{and}\ |I(v)| \le \texttt{dc.atom\_max\_interface\_items}
```

**E7 Size of the tree.** With branching at most b = `dc.max_children` and depth at most d = `dc.max_depth`:

```math
|\mathrm{leaves}| \le b^{d}, \qquad |V| \le \sum_{k=0}^{d} b^{k} = \frac{b^{d+1} - 1}{b - 1}
```

With the defaults 7 and 5 the bound is 16,807 leaves. Healthy trees sit far below it; a tree approaching it is a sign that the seams are poor.

**E8 Depth needed.** If each split cuts a node’s cost by a factor of at least r > 1, a root of estimated cost ĉ(P) reaches atom size within:

```math
d \;\ge\; \Big\lceil \log_{r} \frac{\hat c(P)}{\texttt{dc.atom\_budget}} \Big\rceil
```

If this d exceeds `dc.max_depth`, the problem is too large for one tree and is re-scoped with the requester before work starts.

## III.9 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC-20 | A decomposition is written as all four parts of III.1 (child cards, interfaces, dependency edges, merge operator) before any child starts work | 2 | MUST | R |
| DC-21 | Every split names its axis from III.2. A split that mixes axes is two splits and is written as two levels | 5 | MUST | R |
| DC-22 | Every AND node carries its soundness argument: why the child goals plus the merge imply the parent goal. Every OR node states why each alternative’s goal implies the parent goal | 2 | MUST | R |
| DC-23 | No child does work the parent goal does not need. Extra work found along the way goes to the parking lot and is named to the requester, never done silently | 2 | MUST | A |
| DC-24 | Every output artifact and every output field has exactly one producing node (single writer) | 1 | MUST | R |
| DC-25 | Every parent constraint is assigned to at least one child or to the merge check. A split with an unassigned constraint is rejected | 2 | MUST | R |
| DC-26 | A split is accepted only when it passes the seam test (III.3), with the cost estimates written in the record | 4 | MUST | R |
| DC-27 | A split has between `dc.min_children` and `dc.max_children` children | 5 | MUST | R |
| DC-28 | No path from the root to an atom is longer than `dc.max_depth`. Reaching the limit sends the root back to first-principles reduction or to the requester | 4 | MUST | R |
| DC-29 | The atomicity test (III.5) runs on every node before it is split. A node that passes is solved, not split | 4 | MUST | R |
| DC-30 | A node that fails atomicity and has no passing seam is handled as DE-05: an experiment to remove the deciding unknown, a different approach, or escalation | 3 | MUST | R |
| DC-31 | Among children that are ready, those with the highest uncertainty or risk are scheduled first, unless a dependency forbids it (Part V) | 4 | MUST | R |
| DC-32 | Each alternative of an OR node has an order, a budget and a kill criterion. Abandoning an alternative at its kill criterion is normal progress, not failure | 4 | MUST | R |
| DC-33 | A partition split covers every element of the domain exactly once, and the record shows how totality and disjointness were checked | 2 | MUST | V |
| DC-34 | The agent MAY decompose lazily: it fixes the first level with its interfaces, and splits deeper nodes only when they reach the frontier. Interfaces already fixed may change only by the rules of IV.5 | 5 | MAY | R |
