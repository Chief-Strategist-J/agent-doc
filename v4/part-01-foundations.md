# DC4 Contract · Part I · Foundations: information, expertise, dissent and inference

Contract version 4.1.0 · 2026-12-18

**Every answer is the product of the information an agent holds, the inferences it draws from it, and the judgment that selects one answer among candidates. Versions 1 to 3 split, guard and search, but silently assume the facts are right, the right minds are present, inference is sound and the selector never discards the true answer; version 4 removes those four assumptions.** This part defines the epistemic card, the five wrongs, the knowledge position of a node, the epistemic loop and the error budget on which every later part of v4 builds, in Rules DC4-001 to DC4-012, and DC4-249 to DC4-252 added in 4.1.

## I.1 What v4 adds, and how the four versions load

Version 1 handles size, version 2 hardness at a point, version 3 generation and selection. Version 4 handles knowing: what must be known, who knows it, how sure anyone can be, and how a correct answer the majority rejects survives until it is tested.

| Item | v1 | v2 | v3 | v4 |
| --- | --- | --- | --- | --- |
| Rules | DC-01 to DC-165 | DC2-001 to DC2-150 | DC3-001 to DC3-210 | DC4-001 to DC4-248 |
| Invariants | DC-INV-01 to 14 | DC2-INV-01 to 16 | DC3-INV-01 to 18 | DC4-INV-01 to 18 |
| Edge cases, blind spots | DE-01 to 20 | DE2-01 to 26 | DE3-01 to 40, BS3-01 to 24 | DE4-01 to 40, BS4-01 to 24 |
| Registry | `dc.*` | `dc2.*` | `dc3.*` | `dc4.*` |

v4 also adds questions DC4Q-01 to 30, patterns DP4-01 to 14, anti-patterns DA4-01 to 14, techniques DT4-01 to 12, mathematics MA4.1 to 12 and philosophy PH4.1 to 10. Load order is `[H, S, I, MI, O, DC, DC2, DC3, DC4]`. When rules of several versions apply, all hold. When they cannot all hold, the stricter wins under H-01 and the conflict is reported as a contract defect (DC4-001).

```mermaid
flowchart TD
  DC["v1 DC: size, split, solve, merge"] --> DC2["v2 DC2: hardness at a point"]
  DC2 --> DC3["v3 DC3: generation, search, selection"]
  DC3 --> DC4["v4 DC4: information, expertise, dissent, inference"]
  DC4 --> N["Non-trivial node"]
  N --> HC["Hardness card, v2"]
  N --> SC["Search card, v3"]
  N --> EC["Epistemic card K1 to K5, v4"]
  HC --> G["v2 gates and v3 panels apply as before"]
  SC --> G
  EC --> Q{"K of v at least 1?"}
  Q -- no --> R["v1 to v3 rules only, card kept in the record"]
  Q -- yes --> L["Epistemic layer and loop, I.6"]
  L --> K1["K1 information gap: Parts II, III, IV"]
  L --> K2["K2 expertise gap: Parts VIII, IX"]
  L --> K3["K3 contested answer: Parts X, XI"]
  L --> K4["K4 inference-heavy: Parts V, VI, VII"]
  L --> K5["K5 degraded information: Parts IV, V, XVI"]
  L --> H{"K at least 3, or a v2 critical decision?"}
  H -- yes --> V["Evidence ledger checked by an independent verifier"]
  H -- no --> W["Ledger kept, record checks only"]
```

## I.2 The four hidden assumptions and the five wrongs

| Assumption in v1 to v3 | Where it hides | Wrong it causes when false | v4 response |
| --- | --- | --- | --- |
| The facts on the card are right and complete | v1 II.4 treats unknowns as already listed | Wrong information | II, III, IV |
| The assigned agents are competent | v1 IX assigns by plan shape, not competence | Wrong people | VIII, IX |
| Inference from true facts is sound | v1 L.2 names kinds of reasoning, gives no error rates | Wrong inference | V, VI, VII |
| The selector rejects only wrong answers | v3 IX guards acceptance of exploits, not rejection of a true outlier | Wrong rejection, wrong acceptance | X, XI |

| Wrong | Definition | Typical cause | Primary invariants |
| --- | --- | --- | --- |
| Wrong information | A load-bearing fact is false, stale, missing or counted twice | One source, circular reporting, stale model memory | DC4-INV-01, 02 |
| Wrong inference | True facts, false conclusion | Base-rate neglect, correlation read as cause, long chains | DC4-INV-03, 04 |
| Wrong people | Expert absent, wrong expert, expert ignored or obeyed blindly | Delegation by availability, credential over record | DC4-INV-05, 06, 17 |
| Wrong rejection | A correct answer is dismissed | Consensus prior, correlated majority, no mechanism yet | DC4-INV-07, 15 |
| Wrong acceptance | A crank claim or a confident error is accepted | Fluency, authority, sycophancy to the requester | DC4-INV-08, 16 |

Wrong rejection and wrong acceptance are the two error rates of one selector: at fixed test power, lowering one raises the other (Part X sets the threshold). Versions 1 to 3 priced only wrong acceptance, so a system built on them drifts toward consensus: every rejection of an unusual answer looks safe and its cost is never booked.

**E1 Expected loss of the five wrongs.** Avoidable loss sums each wrong's chance times its cost; the layer pays when the reduction it buys exceeds its price:

```math
L(v) = \sum_{w \in W} p_w(v)\, C_w(v), \qquad W = \{\mathrm{info}, \mathrm{inf}, \mathrm{people}, \mathrm{rej}, \mathrm{acc}\}, \qquad \text{run layer} \iff \sum_{w \in W} \big(p_w^{\mathrm{off}} - p_w^{\mathrm{on}}\big) C_w \ \ge\ \mathrm{cost}_{\mathrm{epi}}(v)
```

The agent books C_rej as carefully as C_acc; when the correct answer would be a breakthrough, C_rej dominates and the heterodox floor of Part X is cheap insurance.

## I.3 The epistemic card

Every non-trivial node carries an epistemic card beside its hardness and search cards. Each indicator is 0 or 1, decidable from the record.

| Code | Indicator | Fires when | Example |
| --- | --- | --- | --- |
| K1 | Information gap | A load-bearing requirement (Part II) is open, or held below the grade it needs (v1 X.3) | A vendor's current rate limit, unchecked this quarter |
| K2 | Expertise gap | No assigned agent has at least `dc4.expert_min_track` resolved domain claims with posterior reliability at least `dc4.expert_min_reliability` | A legal question held by coding agents |
| K3 | Contested answer | A live candidate contradicts consensus, a strong prior (below 0.1 or above 0.9), an authority or the requester's belief | The best hypothesis rejects the requester's favoured cause |
| K4 | Inference-heavy | The answer is a cause, diagnosis, attribution, forecast or intent, or its derivation has more than one inferential step | "Why did conversion fall in March?" |
| K5 | Degraded information | A load-bearing source is past its half-life, single-channel, of unknown independence, or open content that may carry injected text | Three posts quoting one press release |

**E2 The trigger.** The card's score is the count of indicators that fired; the layer is on at one, and heavy at three or on a v2-critical decision:

```math
K(v) = \sum_{k=1}^{5} K_k(v), \qquad \mathrm{epistemic}(v) \iff K(v) \ge 1, \qquad \mathrm{heavy}(v) \iff K(v) \ge 3 \ \lor\ \big(K(v) \ge 1 \land D(d) > \texttt{dc2.decision\_critical}\big)
```

A sum of flags, not a weighted score, because each indicator opens a different failure channel whose guards do nothing for the others (routing in I.1). The threshold is one because an indicator fires only when a wrong has non-negligible probability on a load-bearing claim, and one channel's guards cost far less than the loss they prevent (E1, E7).

## I.4 First principles: information, inference, judgment

An answer is right only if the information is right, the inference valid, and the selection picks what the inference supports. Write ε_I = P(a load-bearing fact is wrong), ε_N = P(the inference fails, given right facts), ε_S = P(the selection fails, given right facts and valid inference).

**E3 The error identity.** The chance of a correct answer factorises over the three legs, and by the union bound the error is at most the sum of the leg errors:

```math
P(\mathrm{correct}) = (1 - \varepsilon_I)(1 - \varepsilon_N)(1 - \varepsilon_S), \qquad P(\mathrm{wrong}) = 1 - P(\mathrm{correct}) \ \le\ \varepsilon_I + \varepsilon_N + \varepsilon_S
```

The agent holds a total error budget ε and splits it across the legs before work starts. An answer right by luck through a wrong inference is scored as an inference failure, because it will not transfer.

**E4 Optimal split of the error budget.** If halving a leg's error costs a constant k_j (each bit of reliability costs the same), the cost of leg j is k_j ln(1/ε_j); minimising total cost subject to the budget gives each leg an error share proportional to its price:

```math
\min_{\varepsilon_I, \varepsilon_N, \varepsilon_S} \sum_{j} k_j \ln\frac{1}{\varepsilon_j} \ \ \text{s.t.}\ \ \sum_j \varepsilon_j = \varepsilon \quad \Longrightarrow \quad -\frac{k_j}{\varepsilon_j} + \lambda = 0 \quad \Longrightarrow \quad \varepsilon_j^{*} = \varepsilon \, \frac{k_j}{\sum_i k_i}
```

Worked case: ε = 0.05, costly information (k_I = 3: field data, consults), cheap inference and selection (k_N = k_S = 1: a second derivation, a held-out check). Then ε_I = 0.03, ε_N = 0.01, ε_S = 0.01. Tolerate error where reliability is dearest, buy tight checks where they are cheap. A plan that spends everything on facts and then infers once, unchecked, violates this split.

## I.5 The knowledge position of a node

Every load-bearing claim keeps its knowledge position: holder (agent, person, source), type (observed, inferred, testimony or assumed, DC4-INV-12), credence (a probability, never 0 or 1, within `dc4.prior_floor`), grade (v1 X.3), source and retrieval time (DC4-INV-01), and the state of v1 X.1.

In the epistemic logic of Fagin, Halpern, Moses and Vardi (Reasoning About Knowledge, 1995), a group G has **distributed knowledge** of φ when φ follows from the pooled information of its members, even if no member knows φ alone.

**E5 Distributed knowledge.** With K_i the accessibility relation of agent i, φ is distributed knowledge of G at world w when it holds in every world that no member can rule out:

```math
(M, w) \models D_G\,\varphi \iff \forall w' : \Big( (w, w') \in \bigcap_{i \in G} \mathcal{K}_i \Big) \Rightarrow (M, w') \models \varphi
```

Two consequences follow. First, a group can hold the answer as distributed knowledge and still miss it: in the hidden-profile experiments of Stasser and Titus (1985), groups discussed mostly shared information, under-used what one member alone held, and chose worse than their pooled information supported. So every member posts its load-bearing private items to the ledger before seeing others' conclusions (DC4-INV-11), and the agent computes the union. Second, if φ is not distributed knowledge of G, no discussion, vote or re-plan inside G can produce it; only acquisition (Parts III, IV) or a new member who holds it (Part VIII) can. This is the stuck team in formal shape: neither leader nor generalists know, and their union lacks the answer. K1 and K2 detect it; Part IX unsticks it.

## I.6 The epistemic loop

Every load-bearing claim passes seven stages; a stage may send it back, none may be skipped.

```mermaid
flowchart LR
  N["Need: requirement map, Part II"] --> A["Acquire: value-gated, Parts III and IV"]
  A --> V["Vet: provenance, independence, freshness, Part IV"]
  V --> I["Infer: log-odds, causal rung, calibration, Parts V to VII"]
  I --> D["Decide: sufficiency test and v2 gate, Part III"]
  D --> F["Defend: dissent kept, severe test, Parts X and XI"]
  F --> L["Learn: score confidences, update reputations, Parts VII and VIII"]
  L --> N
  I -->|"new gap found"| N
  F -->|"severe test failed"| I
  D -->|"no progress for dc4.stuck_window rounds"| X["Consult an expert or escalate, Parts VIII and IX"]
  X --> A
```

| Stage | Artefact | Gate before the next stage |
| --- | --- | --- |
| Need | Requirement map with flip tests | Decision frame and Type III check (Part II) |
| Acquire | Source records | Value exceeds `dc4.voi_margin` times cost; action gates passed (DC4-INV-09) |
| Vet | Evidence items with dependence groups | Provenance complete; content held as data (DC4-INV-13) |
| Infer | Prior, likelihood ratios, posterior, rung | DC4-INV-03, DC4-INV-04 |
| Decide | Decision with residual uncertainty | Sufficiency test of Part III, or fragility reported |
| Defend | Dissent records, severe tests | DC4-INV-07, DC4-INV-16 |
| Learn | Scored forecasts, expert records | DC4-INV-14 |

## I.7 Chains of facts and inferences

**E6 Chain reliability.** A conclusion on k facts of reliability r_i and m steps of validity s_j is right with at most the product, and each factor group must fit its error-budget leg:

```math
P(\mathrm{chain}) = \prod_{i=1}^{k} r_i \prod_{j=1}^{m} s_j, \qquad \prod_{i=1}^{k} r_i \ \ge\ 1 - \varepsilon_I, \qquad \prod_{j=1}^{m} s_j \ \ge\ 1 - \varepsilon_N
```

Worked case: five facts at 0.95 and four steps at 0.9 give 0.774 × 0.656 = 0.51, a coin toss built from plausible links. There are two remedies. Re-grounding replaces a stretch of inference with an observation (measurement, test, primary record), resetting it to the observation's reliability; it is mandatory after `dc4.max_inference_chain` steps. Redundancy adds an independent route: two routes of reliability P give 1 − (1 − P)^2 only if their errors are independent (v1 MA.4). Two derivations by one model from the same facts are not independent.

## I.8 The price of the layer

**E7 Cost of the epistemic layer.** A fixed floor (the card); once on, a map, ledger and report, each fired channel's guards, and metered acquisition and consults under registry caps:

```math
\mathrm{cost}_{\mathrm{epi}}(v) = c_{\mathrm{card}} + \mathbb{1}[K(v) \ge 1]\big(c_{\mathrm{map}} + c_{\mathrm{ledger}} + c_{\mathrm{rep}}\big) + \sum_{k=1}^{5} K_k(v)\, c_k + c_{\mathrm{acq}} + c_{\mathrm{cons}}, \quad c_{\mathrm{acq}} \le \texttt{dc4.max\_info\_share}\cdot B_v, \quad c_{\mathrm{cons}} \le \texttt{dc4.consult\_budget\_share}\cdot B_v
```

The acquisition cap holds until a decision checkpoint (Part III), the consult cap for the node (Part VIII). Both are metered apart from solving spend, so a node can neither hide an unbounded fact search inside solving nor starve its information leg to look efficient.

## I.9 Part map

Part I sits at the front of every epistemic node. It reads the three cards, sets the escalation level and the error budget, and hands each leg of that budget to the parts that spend it.

```mermaid
flowchart LR
  subgraph IN["Flows in"]
    V2["v2 hardness card: H of v and fired H1 to H5"]
    V3["v3 search card: C of v and fired C1 to C5"]
    P2["Part II: open load-bearing requirements"]
    P8["Part VIII: domain track records"]
    P10["Parts V and X: priors, consensus, requester belief"]
    P6["Parts V and VI: claim kind and step count"]
    P4["Part IV: source age, origin group, injection flag"]
  end
  subgraph CORE["Part I mechanisms"]
    K["Epistemic card K1 to K5, E2"]
    J["Joint state and escalation level, E8"]
    CP["Coupled pairs and card conflicts, I.12"]
    B["Error budget split, E3 and E4"]
    KP["Knowledge position per claim, I.5"]
    DK["Distributed knowledge check, E5"]
    CH["Chain reliability and re-grounding, E6"]
    M["Layer cost meter, E7 and E10"]
  end
  subgraph OUT["Flows out"]
    O1["Parts II to IV: information leg"]
    O2["Parts V to VII: inference leg"]
    O3["Parts VIII to XI: people and selection legs"]
    O4["Part XIV: invariant checks"]
    O5["Part XVII: epistemic card record"]
    O6["Requester: five-wrongs report"]
  end
  P2 -->|"K1"| K
  P8 -->|"K2"| K
  P10 -->|"K3"| K
  P6 -->|"K4"| K
  P4 -->|"K5"| K
  V2 --> J
  V3 --> J
  K -->|"DC4-003"| J
  J -->|"DC4-249"| CP
  J --> B
  B -->|"DC4-005"| O1
  B --> O2
  B --> O3
  KP -->|"DC4-006"| O4
  DK -->|"DC4-007"| O3
  CH -->|"DC4-009"| O2
  M -->|"DC4-011"| O1
  J --> O5
  CP --> O6
```

## I.10 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Hardness score H(v) and fired indicators | v2 I.3, DC2-003 | Joint state, E8; coupled pairs | `epistemic_card.joint.h_fired` | A critical decision runs under the light regime and the heavy test of E2 never fires |
| Search score C(v) and fired indicators | v3 I.3, DC3-002 | Joint state, E8; coupled pairs | `epistemic_card.joint.c_fired` | Selection pressure on a contested answer is never priced |
| Open load-bearing requirements | Part II map, DC4-016 | K1 | `indicators.K1_information_gap` with requirement ids | K1 cleared with no evidence; the information leg has no budget |
| Domain records of the assigned agents | Part VIII registry | K2 | `indicators.K2_expertise_gap` with agent ids | The expertise gap stays invisible and the stuck team of I.5 is not detected |
| Consensus prior, requester belief, candidate set | Parts V and X, the requester | K3 | `indicators.K3_contested` | A correct outlier meets the selector with no heterodox floor |
| Claim kind and inferential step count | Parts V and VI | K4 | `indicators.K4_inference_heavy` | A long chain bears load without re-grounding |
| Source age, origin group, injection flag | Part IV source records | K5 | `indicators.K5_degraded` | A stale or echoed fact bears load |
| Error budget and its split | This part, E4 | Parts III, V to VII, IX to XI | `error_budget.eps_I`, `eps_N`, `eps_S` | Each part sets its own tolerance and the sum exceeds the total |
| Escalation level, pins and inherited flags | This part, I.12 | Verifier, parent card, Part XIV | `epistemic_card.level`, `pins`, `inherited` | The layer flaps on and off, or a child's open gap vanishes at hand-off |
| Five-wrongs report | This part, DC4-010 | Requester, Part XI dissent report | `report.five_wrongs` | Residual risk is never stated |

The joint record that holds the three cards is small. Its shape is fixed so that a record check can decide every rule of this part.

```mermaid
classDiagram
  class HardnessCard {
    +float H
    +list fired
    +float decision_criticality
    +float sensitivity_kappa
  }
  class SearchCard {
    +float C
    +list fired
  }
  class EpistemicCard {
    +int K1
    +int K2
    +int K3
    +int K4
    +int K5
    +int K
    +list cited_entries
  }
  class JointState {
    +int level
    +list coupled_pairs
    +list conflicts
    +list pins
    +list inherited
    +string frame_version
  }
  class ErrorBudget {
    +float eps
    +float eps_I
    +float eps_N
    +float eps_S
    +string reason
  }
  JointState --> HardnessCard
  JointState --> SearchCard
  JointState --> EpistemicCard
  JointState --> ErrorBudget
```

## I.11 Worked case end to end

**The case.** An online shop's checkout conversion fell from 3.1 percent to 2.7 percent in March, a relative drop of about 13 percent. On 1 March a new payment provider went live. The requester asks why conversion fell and whether to roll the provider back. A rollback costs a contract penalty and takes weeks to reverse, so it is a critical decision under v2.

**Step 1, intake.** v2: H1 fires, since the rollback's decision criticality exceeds `dc2.decision_critical`. v3: agents will generate candidate causes, so C5 (self-generated candidates) fires. v4: K4 = 1 (a cause is asked for) and K1 = 1 (the provider's decline logs are not in hand), so K = 2. By E2 the node is heavy because K ≥ 1 and the decision is critical. By E8 its level is 3.

**Step 2, budget.** Total error ε = 0.05. Information costs k_I = 2 (provider logs need a partner request), inference costs k_N = 2 (a cause from observational data is dear), selection costs k_S = 1. E4 gives ε_I = 0.02, ε_N = 0.02 and ε_S = 0.01. The node budget is B_v = 40 agent-hours, so acquisition is capped at 16 and consults at 8 (E7).

**Step 3, coupled pairs.** H1 with K4 fired: a causal claim drives an irreversible choice, so the claim must reach rung 2 (Part VI) or the action must be staged.

**Step 4, first rescore.** The analytics dashboard turns out to be cached with a lag of six days, past the two-day half-life set for this domain. K5 = 1 and K = 3. The level stays 3, and Part IV routes a fresh export from the server logs.

**Step 5, second rescore.** The requester believes March is always weak (seasonality). The leading candidate is a new 3-D Secure challenge step added by the provider, which contradicts that belief. K3 = 1 and K = 4. The duty of DC4-252 applies to rejections made before K3 fired: in round 3 the panel had discarded "fraud rules were tightened" as unusual. It is re-screened from the archive and kept as a lead, because no failed test was cited.

**Step 6, expertise.** No assigned agent has a payments track record of `dc4.expert_min_track` claims. K2 = 1 and K = 5. A payments expert is consulted, at a cost of 3 agent-hours within the cap.

**Step 7, clearing.** The fresh export arrives, dated that day, and the provider logs agree with the server logs through two origin groups. K5 is cleared by a rescore that cites both. It changed value once in the window, so no pin is set (E12). K = 4.

**Step 8, chain.** The claim "the challenge step caused abandonment, which caused the drop" rests on three facts of reliability 0.98, 0.97 and 0.99 and two inferential steps of validity 0.95 and 0.90. By E6 the fact product is 0.941 and the inference product is 0.855. Both fall below their legs (0.98 each). The agent re-grounds: an approved holdout turns the challenge step off for 5 percent of traffic (rung 2). The two inferential steps are replaced by one observation, and only the transport step remains, at validity 0.985. The facts are re-checked through two channels to 0.995, 0.99 and 0.995, a product of 0.980. Both legs now pass.

**Step 9, decision.** The holdout shows conversion recovers with the challenge step off. The decision is to remove the challenge step for low-risk payments, not to roll back the provider: a new action found during solving, which Part III prices. The five-wrongs report states the residual risks, including the fraud-rules lead kept open (DC4-INV-07).

```mermaid
sequenceDiagram
  participant L as Leader
  participant S as Card scorer
  participant A as Part IV acquisition
  participant P as Selection panel
  participant E as Payments expert
  participant V as Verifier
  L->>S: score node at intake
  S-->>L: H1, C5, K1, K4 fired, level 3, heavy
  L->>L: seal error budget 0.02, 0.02, 0.01
  A-->>S: dashboard lag six days
  S-->>L: K5 fires, K is 3
  L->>S: requester belief contradicts lead
  S-->>L: K3 fires, K is 4
  L->>P: re-screen round 3 rejections under level 3
  P-->>L: fraud rules kept as lead
  S-->>L: K2 fires, K is 5
  L->>E: consult brief, payments domain
  E-->>L: challenge step plausible, test suggested
  A-->>S: fresh export, two origin groups
  S-->>L: K5 cleared with cited evidence
  L->>V: ledger, holdout result, chain products
  V-->>L: legs pass, release decision
```

## I.12 Deeper mechanics: three cards on one node

Versions 2, 3 and 4 each give a node a card, and each card switches on duties. v4.0 said the cards are independent and all hold (DC4-001). That is true of their rules but not of their effects. Some indicators compound across cards, some duties pull against each other, and all three cards change while the node is being solved. This section fixes how they combine.

### I.12.1 The escalation level and coupled pairs

The three scores are built differently. v2's H(v) is a maximum of ratios (DC2-003), v3's C(v) is a maximum of ratios (v3 I.3), and v4's K(v) is a count of flags (E2). They are not added. They set one joint level that fixes which duties are on.

**E8 Escalation level.** The joint state of the three cards, from no epistemic layer to escalation to the decision owner:

```math
\ell(v) = \begin{cases} 0 & K(v) = 0 \\ 1 & K(v) \ge 1,\ \max\big(H(v), C(v)\big) < 1,\ \lnot\,\mathrm{heavy}(v) \\ 2 & K(v) \ge 1,\ \max\big(H(v), C(v)\big) \ge 1,\ \lnot\,\mathrm{heavy}(v) \\ 3 & \mathrm{heavy}(v) \land \lnot\,\mathrm{esc}(v) \\ 4 & \mathrm{heavy}(v) \land \mathrm{esc}(v) \end{cases} \qquad \mathrm{esc}(v) = \mathrm{conflict}(v) \lor \mathrm{stuck}(v) \lor \mathrm{pair}(v)
```

Here conflict means a card conflict that the order of I.12.2 did not settle, stuck means Part IX's detector fired, and pair means a coupled pair whose extra duty is not met. At level 0, v2 and v3 still apply as their own cards say. The agent reads its duties from the level, not from any single card.

Some indicator pairs compound: each alone is guarded, but together they open a failure neither guard covers.

| Coupled pair | Why they compound | Extra duty |
| --- | --- | --- |
| H1 critical decision with K4 inference-heavy | An inferred cause or forecast drives an irreversible choice | The claim reaches rung 2 (Part VI), or the action is staged so that its irreversible part waits for the test |
| H2 iterated drift with K4 | Repeated passes over an inferred conclusion raise confidence with no new evidence (v2 IV E1) | A confidence change between passes cites a new evidence id, as DC4-INV-08 demands of positions |
| H3 bottleneck with K1 | Acquisition latency sits on the critical path | Queries for the bottleneck are priced with the path's delay cost (Part III E5) and run in parallel where they are independent |
| H5 sensitivity cascade with K5 | Small input errors are amplified to the root | Input tolerance is divided by the condition number, E9 |
| C4 selection pressure with K3 | A large pool cut by a consensus-trained selector loses its outliers first | The heterodox floor (Part X) is applied inside the pool before the cut, not after |
| C5 self-generated candidates with K5 | Model-written candidates are checked against model-written sources | Candidates and their supporting sources are checked for a shared origin (DC4-INV-20) |
| C2 novelty demand with K2 | A new method is needed in a domain nobody assigned holds | The consult comes before generation, so the expert shapes the search instead of judging its output |

**E9 Tolerance under a sensitivity cascade.** With κ(v) the condition number of v2 VII E1 from inputs to the root, a flip margin m on the output requires inputs known to a margin smaller by κ:

```math
\frac{\lVert \delta y \rVert}{\lVert y \rVert} \ \le\ \kappa(v)\, \frac{\lVert \delta x \rVert}{\lVert x \rVert} \qquad \Longrightarrow \qquad \frac{\lVert \delta x \rVert}{\lVert x \rVert} \ \le\ \frac{m}{\kappa(v)} \ \text{ keeps the decision on the same side}
```

Worked case: κ = 50 and a decision that flips when the output moves 10 percent need inputs within 0.2 percent. A source graded adequate elsewhere is degraded here, so at an H5 node K5 is judged against m/κ, not against the source's absolute grade.

```mermaid
quadrantChart
  title Where a node sits across the three cards
  x-axis Low v2 and v3 pressure --> High v2 and v3 pressure
  y-axis Few epistemic flags --> Many epistemic flags
  quadrant-1 Level 3 or 4 - verifier and coupled pairs
  quadrant-2 Level 1 or 3 - epistemic layer alone
  quadrant-3 Level 0 - v1 rules and the card kept
  quadrant-4 Level 0 or 2 - v2 gates and v3 panels
  Checkout case at intake: [0.8, 0.4]
  Checkout case at peak: [0.8, 0.95]
```

### I.12.2 Card conflicts and their resolution order

A card conflict is a pair of duties that cannot both be met by one action at one time. "The stricter wins" (H-01) does not settle most of them, because neither duty is a looser form of the other.

| Conflict | Example | Settled by step |
| --- | --- | --- |
| v2 says buy reversibility and wait; Part III says the deadline makes waiting worthless | Rollback decision with a test that ends after the deadline | 2: take the reversible part now, keep the irreversible part for the test (DC2-029); never a silent wait past the deadline |
| v3 search wants more candidates (C3); the acquisition cap is reached | Generation and fact-finding compete for one budget | 5: caps are separate meters, so neither borrows; a binding cap is shown by E10 and goes to a checkpoint |
| v3 panel majority rejects; K3 requires the heterodox floor | Four of five judges reject an outlier | 3: the candidate stays alive and owed a test (DC4-INV-15); the panel's verdict enters as evidence |
| v2 IV.6 needs a fresh pass; the only domain expert has already seen the work | Expertise and independence cannot both come from one agent | 4: the expert's verdict enters with its likelihood ratio, a fresh generalist gives the independent pass, and the gap is recorded |

```mermaid
flowchart TD
  C["Two duties cannot both be met"] --> S1{"Does a never-waived invariant decide it: INV-05, 08, 09, 13 or 18?"}
  S1 -- yes --> R1["That invariant wins"]
  S1 -- no --> S2{"Does one duty prevent irreversible loss?"}
  S2 -- yes --> R2["That duty wins, the other is staged"]
  S2 -- no --> S3{"Does one duty keep a candidate, dissent or record alive?"}
  S3 -- yes --> R3["Keep it alive, owed a test"]
  S3 -- no --> S4{"Do the rules differ in Level under H-02?"}
  S4 -- yes --> R4["Lower Level number wins"]
  S4 -- no --> S5{"Is it a budget conflict?"}
  S5 -- yes --> R5["Equalise marginal value, E10, and checkpoint a binding cap"]
  S5 -- no --> O["Decision owner decides, contract defect logged, DC4-001"]
  R1 --> W["Record conflict, step and outcome, DC4-249"]
  R2 --> W
  R3 --> W
  R4 --> W
  R5 --> W
  O --> W
```

**E10 Budget across the three layers.** With B_s, B_c and B_e the spend on solving, search and the epistemic layer, β_j each layer's cap and L the node's expected loss, the optimum equalises marginal loss reduction across layers except where a cap binds:

```math
\min_{B_s, B_c, B_e} L(B_s, B_c, B_e) \ \ \text{s.t.}\ \ \sum_j B_j \le B_v,\ \ B_j \le \beta_j B_v \quad \Longrightarrow \quad -\frac{\partial L}{\partial B_j} = \mu + \nu_j, \qquad \nu_j \ge 0, \qquad \nu_j\,\big(B_j - \beta_j B_v\big) = 0
```

These are the Karush–Kuhn–Tucker conditions for a convex loss. A layer with ν_j above zero is worth more per unit than the others, and that number is the evidence a checkpoint needs to raise its cap. It never licenses borrowing from another meter (DC4-011).

### I.12.3 Rescoring mid-solve

DC4-003 says when a card is rescored. Three things it leaves open break real runs: a child's flag lost at hand-off, a flag that flaps, and work done under a lighter regime before the level rose.

**E11 Upward inheritance.** With LB(p) the children of p whose outputs pass the flip test of Part II E4 for p, each epistemic flag of p is at least the largest held by those children:

```math
K_k(p) \ \ge\ \max_{c \,\in\, \mathrm{LB}(p)} K_k(c), \qquad k \in \{1, 2, 3, 4, 5\}
```

This is the epistemic analogue of v2's upward preservation of hardness (v2 I E6). An open information gap in a load-bearing child is an open gap in the parent, however confident the child's returned value looks. A child's flag that is not load-bearing for p is listed but does not set p's flag.

**E12 Flapping pin.** An indicator that changes value twice within the window is pinned on:

```math
\mathrm{pin}_k(v, t) \iff \sum_{s = t - w + 1}^{t} \mathbb{1}\big[K_k(v, s) \ne K_k(v, s - 1)\big] \ \ge\ 2, \qquad w = \texttt{dc4.stuck\_window}
```

A pinned indicator stays at 1 until the node closes, or until a verifier records that the cause of the flapping (a cache, a racing source, an unstable test) is fixed. Flapping means the condition is not stable, and an unstable condition is treated as present.

When ℓ rises from a to b, duties that were off at level a were not met for the work already done. So every acceptance, rejection and decision made at the node since the level last stood at b or higher is listed and re-checked under level b. Acceptances are re-vetted for wrong acceptance. Rejections are re-screened from the v3 archive (DC3-INV-09) for wrong rejection. When ℓ falls, only future steps get lighter: ledgers, dissent records and pins stay.

```mermaid
stateDiagram-v2
  [*] --> L0
  L0 --> L1: K rises to 1
  L1 --> L2: H or C reaches 1
  L1 --> L3: K reaches 3 or decision critical
  L2 --> L3: K reaches 3 or decision critical
  L3 --> L4: conflict, stuck or pair unmet
  L4 --> L3: owner settles, recorded
  L3 --> L2: rescore with evidence, no pin
  L2 --> L1: rescore with evidence, no pin
  L1 --> L0: every flag cleared with evidence
  L3 --> ReExamine: level rose this round
  L2 --> ReExamine: level rose this round
  ReExamine --> L3: past work re-checked
  L3 --> Closed: decision released
  L2 --> Closed: decision released
  L1 --> Closed: decision released
  Closed --> [*]
```

## I.13 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-41 | A dashboard alternates between a cached and a live export, so K5 fires in one round and clears in the next, three times in five rounds | The layer switches on and off; in the "off" rounds the stale reading bears load and ledger entries from "on" rounds are ignored | Pin K5 after its second change within `dc4.stuck_window` rounds (E12); a verifier clears the pin only after recording that the cache is fixed | DC4-251 |
| DE4-42 | A child node with K1 open (an unconfirmed vendor rate limit) returns a confident capacity figure to a parent whose own card shows K = 0 | The parent decides under v1 to v3 rules only; the open gap disappears at the hand-off | The child's output passes the parent's flip test, so the parent inherits K1 (E11); the parent card lists the flag with the child id and cannot clear it while the child holds it | DC4-250 |
| DE4-43 | Five same-family judges reject a contested candidate 4 to 1 while K3 requires the heterodox floor, and v2 H1 marks the decision critical | Either the majority wins by habit (wrong rejection), or the floor is read as overriding v2's decision gate (wrong acceptance) | Apply the order of I.12.2: the floor keeps the candidate alive and owed a test (step 3), the v2 gate still governs the action; the panel counts as one family (DC4-INV-25); record the conflict and the step | DC4-249 |
| DE4-44 | K3 fires in round 6, after the selector rejected the same candidate in round 3 under v3 rules alone | The round-3 rejection stands without a cited failed test because it predates the duty, so the floor is bypassed by timing | The level rises; every decision since the level last stood at 3 is listed and the round-3 rejection is re-screened from the archive before the node's next decision | DC4-252 |

## I.14 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-05 No authority bypass | No leader or expert can clear an indicator or lower the level; clearing needs a rescore citing evidence (DC4-003) | R: every clear cites evidence ids |
| DC4-INV-10 Sealed information budget | The error budget split and the layer caps are written before acquisition (DC4-005, DC4-011); a binding cap goes to a checkpoint with its E10 multiplier | R: seal time before first acquisition |
| DC4-INV-11 Independent first | Private items are posted before conclusions, and distributed-knowledge conclusions are flagged (DC4-007) | V: post times precede reads |
| DC4-INV-12 Claims are typed | The knowledge position types every load-bearing claim (DC4-006) | R |
| DC4-INV-19 Frame first | The heavy test of E2 needs D(d), and the error budget needs stakes, so neither can be computed before the decision frame is recorded; the joint state stores the frame version | R: frame version present on the joint state |
| DC4-INV-21 Freshness bound | K5 fires on a load-bearing fact past its half-life, and E9 tightens the bound at H5 nodes | R |
| DC4-INV-22 Open hypothesis set | Re-examination on escalation (DC4-252) re-screens rejected hypotheses, so the set reopens instead of narrowing by timing | V |
| DC4-INV-25 Family accounting | Redundant derivations count only across model families (DC4-009); same-family panels count as one member in conflicts (DE4-43) | V |
| DC4-INV-27 No silent drop | Inherited flags (E11) and pins (E12) travel with the result; the five-wrongs report lists every residual risk (DC4-010) | R and A |
| DC4-INV-30 Act and believe apart | The knowledge position holds credence, while the level fixes duties on actions; the report states both, so a staged action never reads as a settled belief | A |

## I.15 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-001 | Every v1, v2 and v3 rule and invariant holds unchanged and v4 relaxes none; a conflict goes to the stricter rule and is reported as a contract defect | 1 | MUST | A |
| DC4-002 | Every non-trivial node carries an epistemic card with K1 to K5 beside its hardness card and search card, and each indicator cites the record entries that set its value | 3 | MUST | R |
| DC4-003 | The epistemic layer is required exactly when K(v) is at least 1 (E2); the card is rescored when evidence, candidates, agents or the decision frame change, and an indicator is cleared only by a rescore citing the evidence that removed its condition | 2 | MUST | R |
| DC4-004 | Each fired indicator activates the parts routed to it in I.1; a heavy node (E2) has its evidence ledger checked by an independent verifier before its decision | 2 | MUST | V |
| DC4-005 | At an epistemic node the agent writes a total error budget and its split into information, inference and selection legs (E3, E4) before acquiring, with the reason for the split | 3 | MUST | R |
| DC4-006 | Every load-bearing claim records its knowledge position: holder, type, credence within `dc4.prior_floor`, grade, source, retrieval time and v1 X.1 state | 2 | MUST | R |
| DC4-007 | Before aggregation across agents, each posts its load-bearing private items to the ledger before seeing others' conclusions; a conclusion that follows only from the pooled items is flagged as distributed knowledge and verified | 2 | MUST | V |
| DC4-008 | A load-bearing claim passes need, acquire, vet and infer before it supports a decision; a stage that sends it back is recorded, and no stage is skipped | 2 | MUST | R |
| DC4-009 | A chain longer than `dc4.max_inference_chain`, or whose E6 product is below its error-budget leg, is re-grounded in observation or matched by an independent derivation before bearing load; same-model rederivation does not count | 2 | MUST | V |
| DC4-010 | The report of an epistemic node states, for each of the five wrongs, what checked it, the result and the residual risk | 2 | MUST | A |
| DC4-011 | Acquisition and consult spend are metered apart from solving spend and stay within the caps of E7; crossing a cap requires a recorded checkpoint decision | 3 | MUST | R |
| DC4-012 | The agent MAY run the layer at a node with K(v) equal to 0 when E1 shows the avoidable loss exceeds its cost, as when it suspects a missed indicator, recording both numbers | 5 | MAY | R |
| DC4-249 | Every epistemic node records its joint card state: the escalation level of E8 from all three cards, each coupled pair of I.12.1 that fired with its extra duty met or open, and every card conflict with the step of the I.12.2 order that settled it; a conflict no step settles goes to the decision owner | 2 | MUST | R |
| DC4-250 | A parent's epistemic indicators are at least the largest held by its load-bearing children (E11); the parent card lists each inherited flag with its child id and cannot clear it while the child holds it | 2 | MUST | R |
| DC4-251 | An indicator whose value changes twice within `dc4.stuck_window` rounds is pinned at 1 (E12) until the node closes or a verifier records that the cause of the change is fixed | 3 | MUST | R |
| DC4-252 | When the escalation level rises, every acceptance, rejection and decision made at the node since the level last stood that high is re-examined under the new level's duties before the next decision; when it falls, no ledger, dissent record or pin is deleted | 2 | MUST | V |
