# DC4 Contract · Part II · Knowing what you need to know

Contract version 4.1.0 · 2026-12-18

**The hardest step of a hard problem is often not finding a fact but knowing which facts the answer needs: an agent that gathers by topic instead of by decision collects much that does not matter, misses the one fact that does, and can answer the wrong question perfectly.** This part turns a question into a decision, the decision into an information requirement map, and the map into an ordered list of load-bearing facts with their identifiability and their unknown unknowns estimated, in Rules DC4-013 to DC4-026, and DC4-253 to DC4-256 added in 4.1.

## II.1 Start from the decision, not the topic

v1 II.4 lists unknowns and resolves them in value order (DC-14), but it assumes the list is given. Here the list is derived. Every information need is derived from a **decision frame**: the actions A open to the decision owner, the states Θ that matter, the utility U(a, θ), the current beliefs P(θ), the owner and the deadline. When the requester asks only "what is true", the frame is the requester's downstream use; when that use is unknown, U is a proper score of the reported belief (log score, Part VII), so the value of a fact is the expected reduction in that loss.

The **question behind the question** is found by a means-ends ladder: ask what the answer will be used for until the chain reaches a decision with an owner. Example: "Which database is fastest?" is used to pick a store for one service, and the decision is "choose a store meeting a 50 ms p99 latency target under a cost cap". The requirement changes from a benchmark ranking to p99 latency under that service's own access pattern, and most of the benchmark literature drops out as irrelevant.

## II.2 The error of the third kind

A Type III error is the right answer to the wrong question; Mitroff and Featheringham (1974) named it "the error of the third kind" in problem solving. It is the most expensive wrong because every downstream check passes: the evidence is good, the inference valid, the answer correct, and none of it serves the requester. Three signals raise it:

| Signal | Test the agent runs |
| --- | --- |
| The question carries an unverified presupposition ("why did X fail" when X may not have failed) | Verify the presupposition as the first requirement |
| No answer to the literal question would change any action the requester can take | Climb the ladder of II.1 one step |
| Two plausible framings give different sets of load-bearing facts | Build both maps; if the load-bearing sets differ, the framing itself is load-bearing |

When the framing is load-bearing, the agent asks one minimal clarifying question whose answer selects the framing (value in Part III E7, within DC-15), or, when asking is not worth it, records the chosen framing as an assumption and states it at the top of the result.

## II.3 Decision entropy and the relevance of a fact

Uncertainty about the world is not uncertainty about the decision. Let D* be the action that would be optimal if θ were known: D* = argmax over a of U(a, θ), a random variable under P(θ).

**E1 Decision entropy.** The uncertainty about which action is right, measured in bits:

```math
H(D^{*}) = -\sum_{a \in A} \Pr(D^{*} = a)\, \log_2 \Pr(D^{*} = a), \qquad \Pr(D^{*} = a) = \Pr_{\theta}\Big( a = \arg\max_{a'} U(a', \theta) \Big)
```

When H(D*) = 0 the same action wins in every plausible state, so the world can stay uncertain and no information is needed for this decision: the agent decides and records why. A node with large uncertainty about θ and zero decision entropy is common, and gathering facts there is pure waste.

**E2 Relevance as mutual information.** A fact X is relevant to the decision to the extent it reduces decision entropy; when the decision is a reported belief under log loss, the expected loss reduction equals the mutual information exactly:

```math
I(X; D^{*}) = H(D^{*}) - H(D^{*} \mid X), \qquad \mathbb{E}_{x}\big[\mathrm{LogLoss}_{\mathrm{prior}} - \mathrm{LogLoss}_{\mathrm{post}}(x)\big] = H(\theta) - H(\theta \mid X) = I(X; \theta)
```

Mutual information ignores stakes. A fact can have I(X; D*) above zero and value zero: if X moves the probability that "launch" is right from 0.7 to 0.6 or 0.8, launch remains the choice either way and v1 MA.8 gives VOI = 0. Mutual information is therefore a screen, never a reason to acquire.

**E3 The Pinsker screen.** With R the range of U, the value of information about θ is bounded by the mutual information, so a fact can be dropped without a full VOI computation when the bound is below its cost:

```math
\mathrm{VOI}(X) = \mathbb{E}_{x}\Big[\max_a \mathbb{E}[U(a) \mid x] - \mathbb{E}[U(a_0) \mid x]\Big] \ \le\ 2R\, \mathbb{E}_{x}\big[\mathrm{TV}(P_{\theta \mid x}, P_{\theta})\big] \ \le\ R\sqrt{2\, I(X; \theta)}
```

Derivation: a_0 is the prior choice, so E over x of E[U(a_0) | x] equals E[U(a_0)]; the gain at x is at most twice R times the total-variation distance between posterior and prior; Pinsker's inequality bounds that distance by the square root of half the Kullback–Leibler divergence; Jensen's inequality moves the expectation inside the root, and the expected divergence is I(X; θ) in nats. Worked case: R = 100 units, I = 0.001 nats, bound = 100 × √0.002 ≈ 4.5. A source costing 10 is dropped unread.

## II.4 Load-bearing facts: the flip test

v1 X E8 defines a load-bearing assumption as one whose negation changes the chosen action. v4 extends it in two ways: to answers that are beliefs, and to continuous facts.

**E4 The flip test.** A fact f is load-bearing when its negation changes the decision, or moves the answer's posterior by at least `dc4.load_bearing_delta`; a continuous fact x is load-bearing when its tipping value lies near its estimate:

```math
\mathrm{load}(f) \iff \arg\max_a \mathbb{E}[U(a) \mid f] \ne \arg\max_a \mathbb{E}[U(a) \mid \neg f] \ \ \lor\ \ \big|\Pr(H \mid f) - \Pr(H \mid \neg f)\big| \ge \delta_{\mathrm{lb}}, \qquad \mathrm{load}(x) \iff \frac{|\hat x - x^{\dagger}|}{\sigma_x} < \texttt{dc2.flip\_margin\_sigma}
```

Here x† solves E[U(a*) − U(b) | x†] = 0 for the runner-up b (v2 III E3). Load-bearing status is conditional: once f_1 resolves, f_2 may become load-bearing or stop being so, so the flip tests of the remaining requirements are re-run after every resolution (DC4-025). A fact that fails the flip test gets the cheap scan of Part IV and nothing more.

## II.5 Identifiability: can any obtainable data answer it?

Some questions cannot be answered by more of the data at hand, however much. Let a model give, for each parameter θ, the distribution P_θ of the data the agent can obtain, and let Q(θ) be the quantity the decision needs.

**E5 Identifiability.** Q is identified by the obtainable data when equal data distributions force equal answers; otherwise only a set of values is consistent with infinite data:

```math
Q \text{ identified} \iff \big( P_{\theta} = P_{\theta'} \Rightarrow Q(\theta) = Q(\theta') \big), \qquad \mathcal{Q}_{\mathrm{id}}(P) = \{\, Q(\theta) : P_{\theta} = P \,\}
```

The identified set is a point, an interval (partial identification) or everything. Worked case (Manski worst-case bounds): a survey reaches 70 percent of a population, and 40 percent of respondents report outcome Y. With no assumption about non-respondents, P(Y) lies in [0.7 × 0.4, 0.7 × 0.4 + 0.3] = [0.28, 0.58]. A larger survey with the same 30 percent non-response narrows sampling error but never this interval, because its width is a property of the design, not of sample size.

| Class | Meaning | What the agent does |
| --- | --- | --- |
| Identified | Obtainable data pins Q | Acquire by value (Part III) |
| Identified with a new source | A different instrument, an experiment or a person pins Q | Add that source to the map; acquisition is an action (DC4-INV-09) |
| Partially identified | Data pins an interval | Report the bounds; check whether the decision is the same across them |
| Not identified | No obtainable data narrows Q | State an assumption with its test, or decide robustly (v2 III.7) |

Causal questions from observational data are the standard case of the last two classes (Part VI). The common failure is to keep buying data of a kind that cannot answer the question.

## II.6 The information requirement map

```mermaid
flowchart TD
  Q["Requester's question"] --> L["Means-ends ladder to a decision with an owner"]
  L --> F["Decision frame: actions, states, utility, owner, deadline"]
  F --> T{"Two framings, same load-bearing set?"}
  T -- no --> C["Minimal clarifying question or recorded framing assumption"]
  C --> F
  T -- yes --> H{"Decision entropy zero?"}
  H -- yes --> Z["Decide now and record why"]
  H -- no --> R["Requirements: facts each candidate needs, and facts that would refute each candidate"]
  R --> P["Flip test per requirement"]
  P --> I["Identifiability class per load-bearing requirement"]
  I --> U["Unknown-unknown review with capture-recapture estimate"]
  U --> O["Order by value per cost, Part III"]
  O --> A["Acquire and vet, Parts III and IV"]
```

| Field | Content |
| --- | --- |
| Fact | The proposition or quantity, stated so that it can be true or false |
| Why needed | The candidate answer or the decision it serves |
| Flip result | Load-bearing or not, with E4's numbers |
| Holder | Who or what can supply it: person, document, data, instrument, experiment, other agent |
| Freshness | Maximum age, from `dc4.freshness_halflife` or the domain map |
| Identifiability | One of the four classes of II.5 |
| Value estimate | Screen (E3) and VOI or EVSI (Part III) |
| Status | Open, screened, queued, acquiring, resolved, unobtainable, dropped |

For every live candidate answer the map also holds its **disconfirmation requirements**: what the agent would need to see to know the candidate is wrong. These are the most valuable entries in most maps, because confirming observations are usually predicted by several candidates (likelihood ratio near 1, Part V), while a refuting observation removes a candidate outright.

## II.7 Unknown unknowns: estimating what nobody listed

v1 X.6 gives the pre-mortem, the red-team pass and the edge-case sweep, and v1 X E6 the Good–Turing estimate for one reviewer. v4 adds techniques aimed at missing information and an estimator that uses several reviewers.

| Technique | Prompt | Feeds |
| --- | --- | --- |
| Information pre-mortem | "The answer turned out wrong because we did not know ___" | New requirements |
| Disconfirmation | "What would I need to see to be wrong?" per candidate | Disconfirmation requirements |
| Question storming | Generate questions only, no answers, for a fixed time | New requirements |
| Perspective rotation | Re-read the frame as adversary, regulator, operator, end user | Missing states and actions |
| Independent reviewers | Two or more reviewers list missing facts without seeing each other's lists (DC4-INV-11) | E6 estimate |

**E6 Capture–recapture estimate of the unlisted.** If reviewer A lists n_1 missing facts, reviewer B lists n_2, and m appear on both lists, the Lincoln–Petersen estimate of the total, Chapman's bias-corrected form, and the estimated number still unfound are:

```math
\hat N_{\mathrm{LP}} = \frac{n_1 n_2}{m}, \qquad \hat N_{\mathrm{C}} = \frac{(n_1 + 1)(n_2 + 1)}{m + 1} - 1, \qquad \hat U = \hat N - (n_1 + n_2 - m)
```

Worked case: A lists 12, B lists 10, 6 overlap. Then N̂_LP = 20, N̂_C ≈ 19.4, and 16 are found, so about 3 to 4 remain unlisted: another round is warranted. When m = 0 the estimate is unbounded and the review is not finished. The estimator assumes independent reviewers with equal chance of spotting each item. Reviewers who share a base model, a prompt or a training corpus tend to find the same items; positive dependence inflates m and the estimate falls below the truth. So same-model reviewers yield a lower bound only, and the reviewers used for E6 differ in model family or role (DC4-024).

## II.8 Information needs change while solving

The map is a living record. It is re-evaluated on five triggers: a new candidate answer appears; a load-bearing fact resolves (conditional flip tests, II.4); the decision frame changes (new action, new owner, new deadline); a surprise exceeds the node's threshold (v3 VIII, Bayesian surprise); or the requester adds or withdraws a constraint.

```mermaid
stateDiagram-v2
  [*] --> open
  open --> screened: flip test and identifiability
  screened --> dropped: not load-bearing
  screened --> reframed: not identified from current sources
  reframed --> queued: new source or stated assumption
  screened --> queued: load-bearing and identified
  queued --> acquiring: value passes, Part III
  acquiring --> resolved
  acquiring --> unobtainable: budget or deadline
  resolved --> open: re-plan trigger
  dropped --> open: re-plan trigger
  resolved --> [*]
  unobtainable --> [*]
```

## II.9 Part map

Part II turns a question into the list of facts the decision needs. It takes the frame from the requester and the decision owner, and hands Part III a map to price and Part IV a list to acquire.

```mermaid
flowchart LR
  subgraph IN["Flows in"]
    RQ["Requester: question, use, constraints"]
    OW["Decision owner: actions, deadline, stakes"]
    CA["Parts V and v3: live candidate answers"]
    RV["Parts VIII and IX: reviewers of other families and roles"]
    HO["Part IV: source map and holders"]
  end
  subgraph CORE["Part II mechanisms"]
    LD["Means-ends ladder and frame, II.1"]
    T3["Type III check, II.2"]
    DE["Decision entropy and relevance, E1 to E3"]
    QT["Question tree, completeness and pruning, E7 to E9"]
    FT["Flip test, E4"]
    ID["Identifiability class, E5"]
    UU["Unknown-unknown rounds, E6, E10, E11"]
    MP["Requirement map and re-plan, II.6 and II.8"]
  end
  subgraph OUT["Flows out"]
    P3["Part III: requirements to price, residual to the robustness prong"]
    P4["Part IV: leaves with holders to acquire"]
    P5["Parts V and XI: disconfirmation requirements"]
    P6["Part VI and v2 III.7: not-identified questions"]
    RP["Report: framing assumption at the top"]
    P1["Part I: K1 set or cleared"]
  end
  RQ --> LD
  OW --> LD
  LD -->|"DC4-013"| T3
  T3 -->|"DC4-015"| DE
  DE --> QT
  CA --> QT
  QT -->|"DC4-256"| FT
  FT -->|"DC4-017"| ID
  ID -->|"DC4-020"| MP
  RV --> UU
  UU -->|"DC4-255"| MP
  HO --> QT
  MP -->|"DC4-253"| P3
  MP --> P4
  MP -->|"DC4-022"| P5
  ID --> P6
  T3 --> RP
  MP --> P1
```

## II.10 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| The requester's use of the answer | Requester, by the ladder of II.1 | Decision frame | `epistemic_card.decision_served`, `decision_confirmed_by` | Facts are gathered by topic, and a Type III error passes every check |
| Actions, deadline and stakes | Decision owner | Frame, flip tests, Part III | `decision_frame.actions`, `deadline`, `stakes` | Flip tests have no actions to flip between |
| Live candidate answers | Part V ledger, v3 candidates | Disconfirmation requirements | `information_requirement.why` | Only confirming facts are sought |
| Independent reviewers | Parts VIII and IX | Unknown-unknown rounds | `uu_round.reviewers`, `families` | The estimate of what is missing is a same-model lower bound read as a total |
| Holders of each leaf | Part IV source map | Question tree leaves | `information_requirement.holders` | A leaf with no holder loops forever or is answered from model memory |
| Load-bearing requirements, ordered | This part, E4 | Part III pricing, Part IV acquisition | `moves_decision`, `status` | Acquisition spends on facts that cannot change the action |
| Identifiability class | This part, E5 | Part VI, v2 III.7 | `identifiable` | More data of a kind that cannot answer is bought |
| Completeness residual | This part, E7 | Part III robustness prong | `map.residual_bits` | The map is called complete while the decision is still undetermined |
| Unknown-unknown estimate and stop | This part, E10 and E11 | Part III, Part XVI | `uu_round.estimate`, `stop_reason` | Review ends too early or never ends |

## II.11 Worked case end to end

**The case.** Service S must pick its data store before a platform change freeze. The ladder of II.1 gives the decision: "choose a store meeting a 50 ms p99 latency target under a cost cap of 4,000 per month". Actions: stay on self-hosted Postgres (A1), move to managed Postgres (A2), move to a managed key-value store (A3).

**Step 1, decision entropy.** Before any acquisition the agent's chances that each action is the right one are 0.5, 0.3 and 0.2. By E1, H(D*) = 0.5 + 0.521 + 0.464 = 1.485 bits. Information can pay here.

**Step 2, question tree.** The root splits (AND) into Q1 "p99 per action under S's own access pattern", Q2 "monthly cost per action at projected load" and Q3 "migration risk before the freeze". Q1 has three leaves: S's access trace (holder: S's logs), A2's p99 on that trace and A3's p99 on that trace (holder: a load test, a new source). Q2 has two leaves: projected load (holder: the product team; partially identified, since it is a forecast) and the price sheets.

**Step 3, flip tests.** Projected load: A3 becomes cheapest above 2.4 times current load. The estimate is 1.8 times with σ = 0.4, so the distance is 1.5 σ, below `dc2.flip_margin_sigma` = 2. Load-bearing. The price sheets fail the flip test (no realistic change moves the choice) and get the cheap scan only.

**Step 4, first review round.** Reviewer A (model family X) lists 9 missing facts and reviewer B (family Y) lists 7. A third agent that wrote neither list rewrites them as propositions with the decision each moves, and matches 3 as the same (DC4-254). E6: Chapman's estimate is 10 × 8 / 4 − 1 = 19, found 13, so about 6 remain.

**Step 5, second round.** Reviewer C, in the operator role, adds 9 items. Across the three lists 16 distinct items are found: 9 by one reviewer, 5 by two, 2 by all three. E10 gives 16 + (2/3) × 81 / 10 = 21.4, so about 5 remain. Of the 16, 3 proved load-bearing (p_lb = 0.19), and a load-bearing item found has been worth about 4 agent-hours of avoided loss. E11: 5.4 × 0.19 × 4 = 4.1, above the round cost of 3. Continue. One of C's items is an unknown known: the platform team plans a change freeze from 1 March, written nowhere the agents could read. It flips Q3, since A3's migration cannot finish before the freeze.

**Step 6, third round and stop.** Reviewer D, in the adversary role, mostly repeats earlier items. With four lists, 18 distinct items, 5 found once and 8 found twice, and 4 of the 18 load-bearing (p_lb = 0.22): E10 gives 18 + (3/4) × 25 / 16 = 19.2. E11: 1.2 × 0.22 × 4 = 1.0, below 3. Review stops, with the numbers recorded.

**Step 7, completeness.** With every leaf resolved, the decision under the working model should be determined. E7 shows a residual of 0.47 bits: whether A2 meets p99 depends on index write amplification, which no leaf names. A new requirement opens, a targeted load test resolves it, and the residual falls to 0. The map is complete: A2, with the migration scheduled before the freeze.

```mermaid
sequenceDiagram
  participant G as Agent
  participant A as Reviewer A, family X
  participant B as Reviewer B, family Y
  participant M as Matcher
  participant C as Reviewer C, operator
  participant D as Reviewer D, adversary
  participant T as Platform team
  G->>A: frame and map, list what is missing
  G->>B: frame and map, list what is missing
  A-->>M: 9 items
  B-->>M: 7 items
  M-->>G: canonical list, 3 matched, about 6 unfound
  G->>C: frame and map, round 2
  C-->>M: 9 items, one names a change freeze
  M-->>G: 16 distinct, bound 21.4, continue
  G->>T: confirm the freeze date
  T-->>G: freeze from 1 March, flips Q3
  G->>D: frame and map, round 3
  D-->>M: mostly repeats
  M-->>G: bound 19.2, stop
  G->>G: completeness residual 0.47 bits, open requirement
  G->>G: load test resolves it, residual 0
```

## II.12 Deeper mechanics: decomposing a question and finding what nobody listed

### II.12.1 The question tree

A requirement map is flat. The questions that produce it are not. The agent builds a question tree from the decision down: each internal node is a sub-question, joined as AND (the parent needs every child) or OR (any child settles the parent), and each leaf is a fact with a holder. The tree is the place where omissions show, because a gap between a parent and its children can be tested.

```mermaid
flowchart TD
  R["Which store meets 50 ms p99 under the cost cap before the freeze?"] --> Q1["Q1 p99 per action on S's own pattern"]
  R --> Q2["Q2 monthly cost per action at projected load"]
  R --> Q3["Q3 migration risk before the freeze"]
  Q1 --> L1["Access trace: holder S's logs"]
  Q1 --> L2["A2 p99 on trace: holder load test"]
  Q1 --> L3["A3 p99 on trace: holder load test"]
  Q1 --> L7["Index write amplification: found by E7"]
  Q2 --> L4["Projected load: holder product team, partly identified"]
  Q2 --> L5["Price sheets: not load-bearing"]
  Q3 --> L6["Freeze date: holder platform team, unknown known"]
  Q3 --> L8["Migration time per action: holder past runbooks"]
```

**E7 Completeness residual.** With X_1 to X_n the leaves and m ranging over the recorded decision models (Part III E8), the tree is complete when its leaves determine the decision under every model, up to a stated tolerance:

```math
\mathrm{res}(T) = \max_{m} \; H_m\big(D^{*} \mid X_1, \dots, X_n\big), \qquad \mathrm{complete}(T) \iff \mathrm{res}(T) = 0 \ \ \lor\ \ \mathrm{res}(T) \text{ is passed to the robustness prong of Part III E6}
```

The residual is computed by asking, for each joint value of the leaves, whether the best action is the same across the states the model still allows. A residual above zero means some variable outside the leaves still matters. Either it gets a name and a leaf, or the decision must be shown robust across it.

**E8 Chain rule of relevance.** The relevance of the leaves together splits into the relevance each adds given those before it:

```math
I(X_1, \dots, X_n;\, D^{*}) = \sum_{i=1}^{n} I\big(X_i;\, D^{*} \mid X_1, \dots, X_{i-1}\big)
```

This is exact, and it shows two things the single-fact screen of E2 hides. A leaf with zero conditional term given earlier leaves is a substitute, already covered, and needs no acquisition. A leaf with zero marginal relevance but a positive conditional term is a complement, relevant only beside another leaf (the same structure as Part III E3). So leaves are screened in the order they will be resolved, conditioning on what comes first.

**E9 Entropy bound for pruning.** A sub-question Y can carry no more information about the state than its own uncertainty, so with R the range of U the value of fully answering it is bounded:

```math
I(Y; \theta) \le H(Y) \qquad \Longrightarrow \qquad \mathrm{VOI}(Y) \ \le\ R\sqrt{2\, H_{\mathrm{nats}}(Y)}
```

This follows from E3 with I(Y; θ) replaced by its upper bound H(Y). A sub-question whose answer is nearly certain is pruned without expanding its subtree: with P(yes) = 0.995, H is about 0.031 nats, and with R = 20 the bound is 20 × √0.062 ≈ 5.0. If expanding and answering it costs more than 5, the subtree is cut, with the bound recorded.

A node stops expanding when one of three things holds: it has a named holder who can answer it in one acquisition, its subtree is pruned by E9 or by E3, or it is classed not identified and routed by DC4-020.

### II.12.2 Where unknown unknowns hide

An unknown unknown is not random. It hides in a few places, and each has a probe.

| Hiding place | Example | Probe |
| --- | --- | --- |
| Missing state | A failure mode nobody modelled | Perspective rotation; the catch-all hypothesis kept open (DC4-INV-22) |
| Missing action | A staged or partial option the owner never listed | Ask what else the owner could do; price option discovery (Part III) |
| Missing constraint | A freeze, a contract term, a regulation | Ask each holder of the domain what would block the plan |
| Missing mechanism | A physical or market process outside the team's field | Consult (K2, Part VIII) |
| False presupposition | "Why did X fail" when X did not fail | The Type III check of II.2 |
| Unknown known | A fact someone in the organisation holds but nobody asked | Holder elicitation under the action gates (DC4-INV-09) |

```mermaid
quadrantChart
  title Who holds the fact, and does the team know it is missing
  x-axis Team knows it is missing --> Team does not know it is missing
  y-axis Nobody holds it --> Someone holds it
  quadrant-1 Unknown known - elicit from holders
  quadrant-2 Known unknown with a holder - acquire
  quadrant-3 Known unknown with no holder - experiment or decide robustly
  quadrant-4 Unknown unknown - rotate perspectives and estimate
  Freeze date: [0.85, 0.85]
  Write amplification: [0.7, 0.3]
  Projected load: [0.2, 0.6]
```

The two right-hand quadrants are invisible to the map until a probe hits them. Capture–recapture estimates how much of that region is still unexplored; it cannot say what is there.

### II.12.3 Estimating the rest and deciding when to stop looking

E6 assumes two reviewers with equal chances of spotting each item. Real items differ: some are obvious, some are found only by one kind of reviewer. Under that heterogeneity two-list estimates fall short, and with three or more reviewers a lower bound that uses the rare items is better.

**E10 Incidence lower bound (Chao2).** With k reviewers, S_obs distinct items found, Q_1 items found by exactly one reviewer and Q_2 by exactly two:

```math
\hat N = S_{\mathrm{obs}} + \frac{k - 1}{k}\,\frac{Q_1^{2}}{2\,Q_2} \quad (Q_2 > 0), \qquad \hat N = S_{\mathrm{obs}} + \frac{k - 1}{k}\,\frac{Q_1 (Q_1 - 1)}{2} \quad (Q_2 = 0)
```

This is Chao's estimator for incidence data, a lower bound on the total under unequal detection. Many items seen once and few seen twice mean many still unseen. Same-family reviewers still bias it downward (DC4-024), so it is used with reviewers of different families or roles.

**E11 When to stop the review.** Review continues while the expected value of the load-bearing items the next round would find exceeds its cost:

```math
\mathrm{continue} \iff \hat U \cdot \hat p_{\mathrm{lb}} \cdot \bar v_{\mathrm{lb}} \ >\ c_{\mathrm{round}}, \qquad \hat U = \hat N - S_{\mathrm{obs}}, \qquad \hat p_{\mathrm{lb}} = \frac{\#\,\text{load-bearing among found}}{S_{\mathrm{obs}}}
```

Here v̄_lb is the mean avoided loss of a load-bearing item found so far. This is the sufficiency test of Part III E6 applied to discovery itself: looking for unknowns stops when the next look does not pay, not when the reviewers feel done and not after a fixed number of rounds. It assumes unseen items are as often load-bearing as seen ones; when the domain suggests the unseen are worse (rare failure modes), p̂_lb is raised and the reason recorded.

```mermaid
stateDiagram-v2
  [*] --> Round
  Round --> Canonicalise: lists received
  Canonicalise --> Match: propositions with decision links
  Match --> Estimate: E6 for two lists, E10 for three or more
  Estimate --> NotDone: no overlap
  NotDone --> Round: add a reviewer of another family or role
  Estimate --> Decide: estimate finite
  Decide --> Round: E11 holds
  Decide --> Complete: E11 fails
  Complete --> Residual: E7 on the full tree
  Residual --> Round: residual names nothing yet
  Residual --> [*]: residual zero or passed to Part III
```

## II.13 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-45 | Two reviewers describe the same missing fact in different words ("replica lag", "stale reads after failover"), so the lists show zero overlap | E6 is unbounded and the review never ends; or a careless merge joins different facts and inflates the overlap, so the estimate falls too low | Rewrite each item as a proposition with the decision it moves; an agent that wrote neither list does the matching; the canonical list and match table are recorded | DC4-254 |
| DE4-46 | Every leaf of the question tree is resolved, but the best action still depends on a variable none of them names (index write amplification) | The map is declared complete because every row reads "resolved", and a decision that is still a guess is reported as informed | Compute E7 before declaring completeness; a residual above zero names a new leaf, or is passed to Part III's robustness prong as fragility | DC4-253 |
| DE4-47 | Each review round finds a few new items, nearly all trivial (wording of logs, a minor config flag), and rounds go on | Analysis paralysis inside discovery: budget drains into items that cannot move the decision | Stop when E11 fails, using the load-bearing share and value of items found so far; record the counts, the bound and the stopping numbers | DC4-255 |
| DE4-48 | A leaf's only holder is a team nobody has asked (a planned change freeze), or the agent's own memory | The leaf is answered from model memory, or left open and never classed, so an unknown known decides the outcome unseen | Every leaf names a holder other than the agent's memory; a person or team not yet asked is listed as an unknown known and asked under the action gates before the map is complete, or recorded as unasked with the reason | DC4-256 |

## II.14 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-19 Frame first | The ladder, frame and Type III check come before any requirement is priced (DC4-013 to DC4-015); E1, E4 and E7 all need the frame to be computed at all | R: frame time before first requirement value |
| DC4-INV-11 Independent first | Missing-fact lists are written without sight of each other's lists, and matching is done by a third agent (DC4-023, DC4-254) | V |
| DC4-INV-22 Open hypothesis set | Disconfirmation requirements for every candidate (DC4-022) and the missing-state probe keep the catch-all alive | R |
| DC4-INV-25 Family accounting | Reviewers for E6 and E10 differ in family or role; same-family estimates are labelled lower bounds (DC4-024) | R |
| DC4-INV-27 No silent drop | A raised missing fact enters the canonical list and leaves it only by a recorded flip test or prune (E4, E9) | R and A |
| DC4-INV-12 Claims are typed | A chosen framing is typed assumed and shown at the top of the result (DC4-015) | R |
| DC4-INV-09 Acquisition is action | Asking holders for unknown knowns passes the action gates (DC4-256) | V |
| DC4-INV-18 Minimum information | Clarifying and elicitation questions ask only what selects the framing or settles the leaf | A |
| DC4-INV-21 Freshness bound | Each requirement carries its freshness field, and a leaf answered past it is reopened at re-plan (DC4-025) | R |
| DC4-INV-10 Sealed information budget | Review rounds draw on the sealed acquisition budget, and the stop of E11 is a recorded decision, not a mood | R |

## II.15 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-013 | Before acquiring for an epistemic node, the agent writes the decision frame: actions, states, utility or proper score, owner, deadline and stakes | 2 | MUST | R |
| DC4-014 | The means-ends ladder from the literal question to a decision with an owner is recorded; when the requester's use is unknown, that is stated and a proper score stands in for U | 3 | MUST | R |
| DC4-015 | The Type III check of II.2 runs before heavy acquisition; when the framing is load-bearing the agent asks one minimal clarifying question (within DC-15) or records the framing as an assumption shown at the top of the result | 2 | MUST | R |
| DC4-016 | The node keeps an information requirement map with every field of II.6, including disconfirmation requirements for each live candidate | 2 | MUST | R |
| DC4-017 | Every requirement carries a flip test (E4) with its numbers; only load-bearing requirements receive acquisition beyond the cheap scan | 3 | MUST | R |
| DC4-018 | When decision entropy is zero over the plausible states (E1), the agent decides without acquisition and records the states checked | 3 | MUST | R |
| DC4-019 | Requirements are ordered by value per cost (Part III); mutual information is used only as a screen, and a requirement whose E3 bound is below `dc4.voi_margin` times its cost may be dropped with the bound recorded | 3 | MUST | R |
| DC4-020 | Every load-bearing requirement has an identifiability class (II.5); a not-identified requirement is never pursued with more data of the same kind, and gets a new source, a stated assumption with a test, bounds or a robust decision | 2 | MUST | R |
| DC4-021 | A partially identified quantity is reported as its bounds with the assumptions behind them, never as a point estimate stated as fact | 2 | MUST | A |
| DC4-022 | For each live candidate answer, the agent writes at least one observation that would refute it and adds it to the map | 2 | MUST | R |
| DC4-023 | At a node with K1 set, at least two reviewers list missing facts independently; the E6 estimate and residual are recorded; with no overlap the review is not finished | 3 | MUST | V |
| DC4-024 | Reviewers used for E6 differ in model family or role; an estimate from same-model reviewers is labelled a lower bound | 3 | MUST | R |
| DC4-025 | The map is re-evaluated on every trigger of II.8, and the flip tests of all open requirements are re-run after each load-bearing resolution | 2 | MUST | R |
| DC4-026 | The agent MAY skip the full map at a node where K1 is 0 and the answer is a lookup it can verify directly at grade E3, recording the decision frame and the verification | 5 | MAY | R |
| DC4-253 | A requirement map is declared complete only when its leaves determine the decision under every recorded decision model (E7 residual zero), or the residual is named and passed to the robustness prong of Part III E6; a residual traced to an unlisted variable opens a new requirement | 2 | MUST | R |
| DC4-254 | Missing-fact lists from independent reviewers are rewritten as canonical propositions, each with the decision it moves, and matched by an agent that wrote none of the lists, before overlap is counted for E6 or E10; the canonical list and match table are recorded | 3 | MUST | V |
| DC4-255 | Unknown-unknown review continues in rounds while E11 holds and stops when it fails; with three or more reviewers the E10 lower bound replaces E6; each round records its counts, the bound, the load-bearing share and the stopping numbers | 3 | MUST | R |
| DC4-256 | Each load-bearing sub-question is expanded until every leaf has a named holder other than the agent's own memory and an identifiability class, or is pruned by E9 or E3 with the bound recorded; a leaf whose only holder is a person or team not yet asked is listed as an unknown known and asked under the action gates (DC4-INV-09) before the map is declared complete, or recorded as unasked with the reason | 3 | MUST | R |
