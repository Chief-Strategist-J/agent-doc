# DC4 Contract · Part III · The value, cost and sufficiency of information

Contract version 4.1.0 · 2026-12-18

**Information is worth what it changes in a decision, discounted by its noise, its delay and the chance it never arrives, and a decision has enough information when no further query pays for itself and the choice survives what is still unknown; an agent that cannot price information either gathers forever or stops at the first plausible answer.** This part prices noisy sources, bundles of facts, sources that run dry, deadlines, clarifying questions and model error, and defines "enough" as a two-pronged test, in Rules DC4-027 to DC4-042, and DC4-257 to DC4-260 added in 4.1.

## III.1 What earlier versions price, and what they miss

v1 II.4 E5 and v1 MA.8 give the value of resolving one unknown perfectly. v2 III.3 E4 gives the option value of waiting for information that arrives anyway; v2 III.6 E7 gives the sequential probability ratio test for a stream of like evidence; v2 DE2-02 handles a measurement that cannot arrive in time. v4 adds what hard problems need: sources that are noisy, facts that are worthless alone and valuable together, sources whose yield decays, value that decays toward a deadline, a defined stopping test, the value of asking the requester, and the fact that every VOI is computed inside a model that may be wrong.

## III.2 Perfect and sample information

**E1 Expected value of perfect information.** The most any source about θ can be worth: the expected gain from choosing after learning θ exactly:

```math
\mathrm{EVPI} = \mathbb{E}_{\theta}\Big[\max_{a} U(a, \theta)\Big] - \max_{a} \mathbb{E}_{\theta}\big[U(a, \theta)\big] \ \ge\ 0
```

**E2 Expected value of sample information.** What a real, noisy source with outcome y and likelihood P(y | θ) is worth; it never exceeds EVPI:

```math
\mathrm{EVSI}(q) = \mathbb{E}_{y \sim P(y)}\Big[\max_{a} \mathbb{E}[U(a, \theta) \mid y]\Big] - \max_{a} \mathbb{E}[U(a, \theta)], \qquad 0 \le \mathrm{EVSI}(q) \le \mathrm{EVPI}
```

Worked case. A launch decision: θ is good with probability 0.7; launch pays +100 if good and −150 if bad; hold pays 0. Launch now is worth 0.7 × 100 − 0.3 × 150 = 25. EVPI = 0.7 × 100 − 25 = 45. A pilot test has sensitivity 0.8 and specificity 0.9. P(positive) = 0.56 + 0.03 = 0.59, and after a positive, launch is worth 56 − 4.5 = 51.5 in joint terms; after a negative, P(good) = 0.14 / 0.41 = 0.34 and launch is worth −64.7, so the agent holds (0). EVSI = 51.5 + 0 − 25 = 26.5. The test is worth buying for up to 26.5, never for more; no source of any quality is worth more than 45. EVPI is the cap that screens sources by price alone; EVSI is the number that decides.

## III.3 Myopic value fails: facts that only matter together

The usual practice ranks facts by their value one at a time and acquires greedily. Greedy selection carries the (1 − 1/e) guarantee of Nemhauser, Wolsey and Fisher (1978) only for monotone submodular objectives, and value of information is in general not submodular.

**E3 Complementarity of two facts.** The interaction of X and Y is the joint value minus the separate values; positive means complements, negative means substitutes:

```math
\Delta(X, Y) = \mathrm{VOI}(X, Y) - \mathrm{VOI}(X) - \mathrm{VOI}(Y), \qquad \Delta > 0 \ \text{complements}, \qquad \Delta < 0 \ \text{substitutes}
```

Worked case: the right action depends on X ⊕ Y, with X and Y independent fair bits. Alone, each leaves the probability of either action at one half, so VOI(X) = VOI(Y) = 0; together they reveal the answer, so VOI(X, Y) = EVPI. A myopic agent never starts. Real cases: a sensor reading means nothing without its calibration offset; a log line means nothing without the deployment time; a contract clause means nothing without the jurisdiction. The opposite error is summing the values of substitutes: three reports from one upstream source are worth little more than one (Δ strongly negative, DC4-INV-02). So the agent screens singly, then evaluates pairs and small bundles among the top candidates, and computes joint value whenever sources may share an origin.

```mermaid
flowchart TD
  C["Candidate queries from the requirement map"] --> S["Screen: EVPI cap and Pinsker bound, Part II E3"]
  S --> E["EVSI per query with its noise model"]
  E --> B["Pairs and small bundles among the top queries: complementarity E3"]
  B --> D["Discount for arrival before the deadline and delay cost, E5"]
  D --> M{"Best query or bundle passes the margin test of DC4-028?"}
  M -- yes --> A["Acquire, passing action gates, Part IV"]
  A --> U["Update beliefs, re-run flip tests, Part II"]
  U --> C
  M -- no --> T{"Decision robust over the residual set?"}
  T -- yes --> Z["Sufficient: decide"]
  T -- no --> F["Fragile floor: robust choice, report the residual set"]
```

## III.4 When to leave a source: the marginal value theorem

A source (a database, a search family, a person, a document set) is a patch whose yield of load-bearing evidence falls as it is mined. Charnov's marginal value theorem (1976) gives the optimal time in a patch, and Pirolli and Card (1999) applied it to human information seeking.

**E4 Marginal value condition.** With cumulative yield g(t) after time t in a source and switching cost τ to reach the next, the optimal stay t* equates the marginal rate with the best average rate:

```math
g'(t^{*}) = R^{*} = \frac{g(t^{*})}{\tau + t^{*}}
```

Worked case: g(t) = 10(1 − e^(−t/2)) items per hour of work, τ = 1 hour. The condition gives t* ≈ 1.72 hours, about 5.8 items, and R* ≈ 2.1 items per hour. If switching costs 4 hours, t* ≈ 3.0; if it costs 15 minutes, t* ≈ 0.9. The agent mines each source deeper when sources are far apart, and moves on sooner when the next one is cheap to reach. The common failure is to stay in the first source because it is familiar, long after its marginal yield fell below the average.

## III.5 Deadlines, delay and the option of waiting

A query's answer is worth its EVSI only if it arrives before the decision is taken, and waiting for it costs something. v2 III.3 E4 treats the special case of information that arrives for free; v4 prices queries that must be bought and may arrive late.

**E5 Deadline-discounted value.** With F_q the distribution of the query's arrival time, T the decision deadline and λ the cost per unit of delay when the decision waits:

```math
\mathrm{NV}(q) = \mathrm{EVSI}(q)\, F_q(T) - c_q - \lambda\, \mathbb{E}\big[\min(t_q, T)\big]
```

A query with F_q(T) near zero is not run for this decision, however informative; the agent decides robustly as v2 DE2-02 directs. Two queries that each fail E5 alone can pass when run in parallel, because the delay cost is paid once. A deadline that is not in the card is not a reason to stop (DC2-030).

## III.6 Sufficiency: what "enough information" means

"Enough" has two prongs, and both must hold. The value prong: no query and no small bundle passes the margin. The robustness prong: the chosen action stays acceptable across what remains unknown.

**E6 The stopping inequality.** With Q the remaining queries and bundles, Θ_r the residual credible set and ρ the regret the decision owner tolerates:

```math
\mathrm{stop} \iff \underbrace{\max_{q \in Q}\big[\mathrm{NV}(q) - (\texttt{dc4.voi\_margin} - 1)\, c_q\big] < 0}_{\text{value prong}} \ \ \land\ \ \underbrace{\max_{\theta \in \Theta_r}\Big[\max_{a} U(a, \theta) - U(a^{*}, \theta)\Big] \le \rho}_{\text{robustness prong}}
```

With the default margin of 1, the value prong is simply that no query has positive net value. When the value prong holds and the robustness prong fails, no affordable information will make the decision safe: the decision is fragile at its information floor, and the agent applies v2's remedies (staging, buying reversibility, minimax regret: DC2-029, DC2-033) and reports the residual set. When the evidence is a stream of like items, v2 III.6 E7 is the optimal stopping rule for that stream and replaces the value prong.

```mermaid
quadrantChart
  title Stopping state of a decision
  x-axis Low remaining value --> High remaining value
  y-axis Fragile choice --> Robust choice
  quadrant-1 Robust with cheap gains left - acquire if fast
  quadrant-2 Sufficient - stop and decide
  quadrant-3 Fragile floor - decide robustly and report
  quadrant-4 Keep acquiring
```

The two failures are mirror images. **Analysis paralysis** is acquiring in the "sufficient" quadrant: signals are queries with negative net value, repeated queries to an exhausted source, and spend past `dc4.max_info_share` with no checkpoint. **Premature closure** is stopping in the "keep acquiring" quadrant: signals are an open load-bearing requirement with net value above zero, no flip tests run, no disconfirmation requirement checked, and an EVPI large relative to the cheapest relevant source. The sealed budget and stopping rule (DC4-INV-10) are written before acquiring so that neither failure can be dressed up afterward as judgment.

## III.7 The value of asking the requester

The requester holds facts no source has: their purpose, their constraints, the framing they meant. Asking costs their attention and delays the work, which is why DC-15 restricts it. v4 prices it, including the Type III risk of Part II.

**E7 Value of a clarifying question.** With p_m the probability that the current framing is wrong, L_m the loss of solving under a wrong framing, r the probability the answer resolves the framing correctly, EVSI_rest the value of the other facts the answer carries, and c_ask the cost in attention and delay:

```math
\mathrm{VCQ} = r\, p_m\, L_m + \mathrm{EVSI}_{\mathrm{rest}} - c_{\mathrm{ask}}
```

Worked case: p_m = 0.25 that the requester means a different question, L_m = 40 hours of misdirected work, r = 0.9, nothing else learned, c_ask = 2.5 hours (half an hour of their attention plus two hours of delay). VCQ = 9 − 2.5 = 6.5 above zero: ask, once, in a form whose answer selects the framing. The same arithmetic forbids a stream of small questions: each pays c_ask, and most carry little framing risk.

## III.8 Value is relative to a model

Every VOI is computed inside a decision model. A model that omits a state, an action or a mechanism assigns zero value to every fact about what it omits, so the facts that would reveal the omission are never bought. This is how an agent can be confidently wrong and see no reason to look further.

**E8 Model-averaged value.** When several decision models m are plausible with weights w_m, the model identity is put into the state, so facts that discriminate between models acquire value of their own:

```math
P(\theta, m) = w_m\, P(\theta \mid m), \qquad \mathrm{VOI}(X) = \mathbb{E}_{x}\Big[\max_a \sum_m P(m \mid x)\, \mathbb{E}[U(a) \mid x, m]\Big] - \max_a \sum_m w_m\, \mathbb{E}[U(a) \mid m]
```

A fact that only tells the models apart can then carry high value even though each model alone prices it at zero. Two guards follow: plausible alternative models are written down and averaged (DC4-040); and every requirement that looks decisive to someone but is priced at zero is reviewed by an independent agent for an omitted state or action (DC4-041). VOI computed on a wrong decision model is also a blind spot of Part XVI.

## III.9 Part map

Part III prices what Part II says is needed and tells Part IV what to fetch, in what order and until when. It also says when to stop.

```mermaid
flowchart LR
  subgraph IN["Flows in"]
    FR["Part II: decision frame and its version"]
    MP["Part II: requirement map, screens, residual"]
    NM["Part IV: noise models, arrival times, costs"]
    DG["Parts IV and V: dependence groups"]
    BU["Part I: information leg and caps"]
    DL["Part XVI and registry: deadline and reserve"]
  end
  subgraph CORE["Part III mechanisms"]
    EV["EVPI cap and EVSI, E1 and E2"]
    CX["Complementarity and lookahead, E3 and E11"]
    IX["Index rule for options, E12"]
    OD["Option discovery, E10"]
    MV["Leaving a source, E4"]
    DD["Deadline discount and latest start, E5 and E13"]
    FE["Frame error bound and model averaging, E8 and E9"]
    SP["Stopping inequality, E6"]
    CQ["Clarifying question, E7"]
  end
  subgraph OUT["Flows out"]
    AQ["Part IV: acquisition orders"]
    DC["v2 gate: sufficient decision"]
    FG["v2 remedies and report: fragile floor"]
    RF["Part II: frame revision"]
    CK["Part IX: checkpoint or escalation"]
    RQ["Requester: one clarifying question"]
  end
  FR -->|"INV-19"| FE
  MP --> EV
  NM --> EV
  DG -->|"DC4-030"| CX
  EV --> CX
  CX -->|"DC4-258"| IX
  IX --> DD
  OD -->|"DC4-259"| RF
  FE -->|"DC4-257"| EV
  BU --> SP
  DL -->|"DC4-260"| DD
  DD --> SP
  MV -->|"DC4-033"| AQ
  CX --> AQ
  SP -->|"DC4-035"| DC
  SP -->|"DC4-036"| FG
  SP -->|"DC4-032"| CK
  CQ -->|"DC4-039"| RQ
```

## III.10 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Decision frame and its version | Part II, DC4-013 | Every value estimate | `voi.frame_version` | Values from an old frame justify spend under a new one |
| Load-bearing requirements with screens | Part II map | EVSI, bundles | `information_requirement.voi` | Queries are priced that cannot change the action |
| Noise model of each source | Part IV source records | E2 | `voi.noise_model` | EVSI is computed as if the source were perfect |
| Arrival distribution and duration | Part IV, the source owner | E5, E13 | `voi.arrival`, `latest_start` | A query that cannot arrive in time is started |
| Dependence groups | Parts IV and V | Joint value, DC4-030 | `source_record.dependence_group` | Three echoes are priced as three facts |
| Information leg and caps | Part I, E4 and E7 | Budget seal, checkpoint | `epistemic_card.budget` | The search for facts has no ceiling |
| Deadline and decision reserve | Decision owner, DC4-228 | E5, E13, default | `budget.decision_reserve`, `deadline` | The deadline arrives with no decision ready |
| Reference class for new options | Past cases, Part IV | E10 | `voi.option_discovery.pi` | A query that could reveal a better action is priced at zero |
| Sufficiency verdict | This part, E6 | v2 decision gate | `decision.sufficiency` | A decision is released with a profitable query still open |
| Provisional default | This part, DC4-260 | Executes at the deadline | `decision.default_action` | The deadline forces a choice in panic or no choice at all |

## III.11 Worked case end to end

**The case.** The launch of III.2 again: θ is good with probability 0.7, launch pays +100 if good and −150 if bad, hold pays 0. The deadline T is day 10 and each day of waiting costs λ = 0.5. Two queries exist. A pilot test (sensitivity 0.8, specificity 0.9) costs 8 and takes about 7 days; it ends by day 10 with probability 0.8 when started on day 0. A regulator pre-check costs 3 and takes 4 days. The time reserve held for deciding and acting is 2 days.

**Step 1, frame and myopic price.** Frame version 1 is sealed: actions {launch, hold}, states {good, bad}. III.2 gives EVSI(pilot) = 26.5. By E5, NV(pilot) = 26.5 × 0.8 − 8 − 0.5 × 7 = 9.7, so it is worth buying. The pre-check's answer concerns only whether a staged launch in one region is allowed. That action is not in frame 1, so every model of frame 1 prices the pre-check at zero.

**Step 2, frame audit.** An independent agent asks what action each zero-priced query could add (DC4-259). The pre-check could add "staged launch", paying +80 if good and −10 if bad. In past cases of this kind about 40 percent of pre-checks found such a path, so π = 0.4. At prior beliefs the staged launch is worth 0.7 × 80 − 0.3 × 10 = 53, against 25 for launch.

**Step 3, lookahead over policies.** The agent compares whole policies (E11), not single queries.

| Policy | Expected value net of costs and delay |
| --- | --- |
| Decide now (launch) | 25.0 |
| Pre-check only | 0.4 × 53 + 0.6 × 25 − 3 − 2 = 31.2 |
| Pilot only | 0.8 × 51.5 + 0.2 × 25 − 8 − 3.5 = 34.7 |
| Pre-check then pilot | Pilot would start on day 4, past its latest useful start (Step 4), so it reduces to pre-check only: 31.2 |
| Both in parallel | 0.4 × (0.8 × 60.0 + 0.2 × 53) + 0.6 × 46.2 − 11 − 3.5 = 36.7 |

The figure 60.0 is the value with both the pilot result and the staged option: after a positive pilot the agent launches (87.3), after a negative it stages (20.7). The two queries are partial substitutes. Their myopic net values sum to 15.9, but together they gain only 11.7 over deciding now. The best policy is still to run both at once.

**Step 4, latest start and default.** E13 gives the pilot's latest useful start: 10 − 2 − 7 = day 1. So the pilot starts now. The provisional default at this checkpoint is "launch" (DC4-260).

**Step 5, frame change on day 4.** The pre-check reports that the staged path exists. Frame version 2 is sealed with three actions, and the default becomes "staged launch" (53). Every value from frame 1 is void (DC4-257). Under frame 2 the pilot's EVSI falls from 26.5 to 7.0, because the staged option already does part of the pilot's job as a hedge. Its cost is sunk, so the agent checks only whether to wait: 7.0 × 0.8 − 0.5 × 3 = 4.1 above zero. It waits.

**Step 6, result and stop.** On day 7 the pilot is negative and P(good) falls to 0.34. Staged launch is worth 20.7, hold 0, launch −64.7. No query remains, so the value prong of E6 holds. The robustness prong: the largest regret of staged launch over the two states is 20 (if good, launch would have paid 100), within the tolerated ρ = 25. The decision is staged launch, released on day 7.

```mermaid
sequenceDiagram
  participant G as Agent
  participant F as Frame auditor
  participant P as Pilot test
  participant R as Regulator pre-check
  participant O as Decision owner
  G->>G: seal frame v1, pilot net value 9.7, pre-check 0
  G->>F: audit zero-priced queries
  F-->>G: pre-check may add staged launch, pi 0.4
  G->>G: lookahead, parallel policy best at 36.7
  G->>G: pilot latest start day 1, default launch
  G->>P: start day 0
  G->>R: start day 0
  R-->>G: day 4, staged path exists
  G->>O: new action, confirm frame v2
  O-->>G: frame v2 sealed
  G->>G: old values void, pilot EVSI now 7.0, wait
  P-->>G: day 7, negative
  G->>G: both prongs hold, staged launch
  G->>O: decision with residual regret 20
```

## III.12 Deeper mechanics: the wrong frame, lookahead and deadlines

### III.12.1 Value of information under the wrong frame

DC4-INV-19 requires the frame before any price, because every value is computed inside one. III.8 handled a missing state by model averaging, and DC4-209 adds a challenger model. Two other frame errors behave differently: a wrong utility and a missing action.

**E9 Utility error bound.** If the frame's utility U′ differs from the true U by at most δ in every action and state, every value of information computed under U′ is within 2δ of the true one:

```math
\sup_{a, \theta} \big| U(a, \theta) - U'(a, \theta) \big| \le \delta \quad \Longrightarrow \quad \big| \mathrm{VOI}_{U}(X) - \mathrm{VOI}_{U'}(X) \big| \ \le\ 2\delta
```

Derivation: VOI is a difference of two terms, each an expectation of a maximum over actions. A maximum moves by at most δ when every argument moves by at most δ, and so does its expectation. Each term moves by at most δ, and the difference by at most 2δ. Two consequences follow for the agent. A ranking of queries whose values differ by less than 2δ is no ranking: they are tied, and the cheaper one goes first. And a query priced below 2δ cannot be dropped on value alone while the utility is that uncertain; its cost decides.

A missing action breaks values in both directions. Facts that could only reveal or enable the missing action are priced at zero. Facts already priced can be overvalued, because an unlisted hedge would have done part of their job: in III.11 the pilot fell from 26.5 to 7.0 once the staged option existed. Information and options are partial substitutes, since both buy protection against the bad state. So a value computed under one action set is not reused under another (DC4-257).

**E10 Value of option discovery.** A query q that may reveal a new action b with probability π_q, where V(A) is the value of the best policy over action set A, is worth:

```math
\mathrm{VOD}(q) = \pi_q\, \mathbb{E}\Big[\max\big(0,\ V(A \cup \{b\}) - V(A)\big)\Big] - c_q - \lambda\,\Delta t_q
```

Here Δt_q is the extra delay q adds to the policy, zero when it runs in parallel with a longer query. V is computed with the other planned queries in place, not alone: in III.11 the staged option was worth 0.4 × 28 = 11.2 at prior beliefs but 0.4 × 12.4 = 5.0 beside the pilot. π_q comes from a reference class of similar queries, and is never set to zero because the action is absent from the frame (DC4-INV-22 applied to actions).

### III.12.2 Non-myopic value

E3 caught pairs. A full answer needs the value of a policy: which query next, given what each answer will be.

**E11 Bellman equation for acquisition.** With b the current belief, t the time, τ_q the duration of q and b_y the belief after outcome y, the value of continuing optimally is:

```math
V(b, t) = \max\Big\{ \max_{a} \mathbb{E}_{b}\big[U(a)\big],\ \ \max_{q:\ t + \tau_q \le T} \Big( -c_q - \lambda \tau_q + \mathbb{E}_{y \mid b, q}\big[ V(b_y, t + \tau_q) \big] \Big) \Big\}, \qquad V(b, T) = \max_a \mathbb{E}_b\big[U(a)\big]
```

The first branch decides, the second buys one more query and continues. Solved backward from the deadline, it gives the exact policy, but its cost grows with the number of queries and outcomes. So the agent looks ahead only as deep as it must: at least the size of the largest complementary bundle found by E3, since a shallower lookahead cannot see that bundle pay. The greedy rule is near-optimal only when value has diminishing returns in an adaptive sense: Golovin and Krause (2011) showed adaptive greedy selection is within a factor 1 − 1/e of the best policy when the objective is adaptive monotone submodular. Complementary facts break that condition, which is why E3 is checked first.

One class of problems has an exact and cheap answer: choosing among options whose values are independent, where each must be inspected at a cost before it can be chosen (vendor trials, candidate hires, sites to survey).

**E12 Index rule for inspected options.** Weitzman (1979) showed it is optimal to give each option i a reservation value z_i, inspect in decreasing order of z_i, and stop once the best value found exceeds every remaining z_i:

```math
c_i = \mathbb{E}\big[(X_i - z_i)^{+}\big] \ \ \text{defines } z_i, \qquad \text{inspect } i^{*} = \arg\max_{i \in \mathrm{closed}} z_i \ \text{ while } \ z_{i^{*}} > \max_{j \in \mathrm{open}} x_j
```

Worked case: an incumbent vendor's acceptance trial costs 4 and will confirm a value of 30, so z = 26. A new vendor's trial costs 20 and finds either 100 (probability 0.4) or 0, so 20 = 0.4 × (100 − z) and z = 50. By immediate net gain (26 against 0.4 × 100 − 20 = 20) a myopic agent trials the incumbent first, then the new vendor anyway, for an expected 34. The index rule trials the new vendor first and the incumbent only if the new vendor fails: −20 + 0.4 × 100 + 0.6 × 26 = 35.6. The difference is the incumbent's trial cost saved in the branch where it was never needed. The rule needs independent values and inspection before choice. Where values are correlated it is a heuristic, and E11 governs.

```mermaid
flowchart TD
  Q["Top queries after the screen"] --> C{"Complementary bundle found by E3?"}
  C -- yes --> L["Lookahead E11 to the bundle's size"]
  C -- no --> O{"Independent options inspected before choice?"}
  O -- yes --> W["Index rule E12"]
  O -- no --> S{"Objective adaptive submodular?"}
  S -- yes --> G["Greedy order, recorded as such"]
  S -- no --> L
  L --> F["Policy with order and stop points"]
  W --> F
  G --> F
  F --> D["Latest starts E13 and default, then acquire"]
```

### III.12.3 Stopping when a deadline binds

E5 discounts a query by its chance of arriving in time, and E6 says when to stop. Neither says when a query must start, or what happens if the deadline comes first.

**E13 Latest useful start.** With T the deadline, r_T the time reserve held for deciding and acting (sealed with the budget under DC4-228), and F_q^(−1)(p) the duration quantile at the target arrival probability p:

```math
t_q^{\mathrm{latest}} = T - r_T - F_q^{-1}(p), \qquad \text{run } q \text{ for this decision only if } t_{\mathrm{start}}(q) \le t_q^{\mathrm{latest}}
```

A query not started by its latest start is dropped for this decision, however valuable, and its value is booked to later decisions only. This turns the deadline from a cliff into a schedule. In III.11 it is the reason sequencing the pre-check before the pilot fails.

The deadline also needs a decision ready to execute. At every checkpoint the agent records a provisional default: the best action under current beliefs. If the deadline arrives before a decision, the default is the decision. The loss from a missed deadline is then the value not yet gained, never the loss of having no decision. Waiting for one more answer is worth it only while E11's continue branch beats the default by more than the delay cost.

When the stopping problem is monotone (once stopping is better than one more step, it stays better), the one-stage look-ahead rule is optimal: stop as soon as stopping beats one more step and then stopping (Chow, Robbins and Siegmund, Great Expectations, 1971). A deadline with a falling value of waiting often makes acquisition close to monotone. Where it is not, for example when a delayed result unlocks a bundle, E11 is used.

```mermaid
gantt
  title Launch case timeline, day 0 is 1 January
  dateFormat YYYY-MM-DD
  axisFormat %d
  section Queries
  Pilot test from day 0 :a1, 2027-01-01, 7d
  Regulator pre-check :a2, 2027-01-01, 4d
  section Limits
  Pilot latest useful start :milestone, m1, 2027-01-02, 0d
  Time reserve for deciding and acting :r1, 2027-01-09, 2d
  Deadline :milestone, m2, 2027-01-11, 0d
```

```mermaid
stateDiagram-v2
  [*] --> Sealed
  Sealed --> Acquiring: frame, budget, stop rule and default recorded
  Acquiring --> Checkpoint: result, cap or new frame
  Checkpoint --> Acquiring: continue branch of E11 beats default
  Checkpoint --> Sufficient: both prongs of E6 hold
  Checkpoint --> Fragile: value prong holds, robustness fails
  Checkpoint --> Sealed: frame version changed, reprice
  Acquiring --> DeadlineHit: reserve reached
  DeadlineHit --> ExecuteDefault: no decision yet
  Sufficient --> [*]
  Fragile --> [*]
  ExecuteDefault --> [*]
```

## III.13 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-49 | Half-way through acquisition the decision owner adds a staged action; the queue was priced under the old frame, and the pilot's value falls from 26.5 to 7.0 | The agent keeps buying unstarted queries whose prices no longer hold, and reports their old values as the reason | Every value carries its frame version; on a new version, unstarted queries are repriced and dropped if they fail, started ones get a continue-or-abort check on their remaining cost | DC4-257 |
| DE4-50 | Two vendors need trials before contract: a cheap trial of a known incumbent and a costly trial of a risky newcomer | Ordered by immediate net gain, the incumbent is trialled first and its cost is paid even in the branch where the newcomer wins, losing 1.6 in expectation | Order inspected options by the index rule (E12); where its conditions fail, look ahead to the depth of the largest complementary bundle (E11); record which rule set the order | DC4-258 |
| DE4-51 | A regulator pre-check, legal opinion or supplier call could reveal a new path, but no listed action depends on its answer | It is priced at zero by every model of the current frame and never asked, so the best action is never found | Price it by option-discovery value (E10) with π from a recorded reference class, computed beside the other planned queries | DC4-259 |
| DE4-52 | The best query is started on day 4 with a median of 6 days to a deadline on day 10, and no default is recorded | The result arrives late; on day 10 the team either decides in panic or lets the deadline pass with no decision | Compute the latest useful start (E13) with the sealed time reserve and drop the query if it is missed; record a provisional default at every checkpoint, which executes at the deadline | DC4-260 |

## III.14 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-19 Frame first | No value is computed before a sealed frame version exists, and every value carries that version (DC4-257); E9 bounds the error a wrong utility can cause | R: frame seal time before first value; version on every value |
| DC4-INV-10 Sealed information budget | The budget, stopping rule, time reserve and default are sealed before acquisition (DC4-031, DC4-260) | R |
| DC4-INV-09 Acquisition is action | Every acquisition order, including a regulator or supplier query found by E10, passes the action gates of Part IV | V |
| DC4-INV-20 Roots, not copies | Values of queries sharing an origin are computed jointly, never summed (DC4-030) | R |
| DC4-INV-21 Freshness bound | A load-bearing fact past its half-life re-enters the map as a re-check query and is priced like any other | R |
| DC4-INV-22 Open hypothesis set | The catch-all state stays in the averaged model (E8), and a possible unlisted action gets a non-zero π (E10) | R |
| DC4-INV-27 No silent drop | A fragile floor is reported with its residual set (DC4-036); a dropped query records why (late start, failed margin, new frame) | A |
| DC4-INV-30 Act and believe apart | Sufficiency is a statement about the action (E6); the credence and residual set are reported beside it, so "decide now" never reads as "now certain" | A |
| DC4-INV-18 Minimum information | Clarifying questions are bundled and asked only when E7 is positive (DC4-039) | A |

## III.15 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-027 | Before acquiring from a source, the agent estimates its EVSI with a stated noise model (E2); EVPI serves only as a cap, and a source whose cost exceeds EVPI is never acquired | 3 | MUST | R |
| DC4-028 | A query is acquired only when its deadline-discounted value net of delay cost, EVSI(q) F_q(T) minus the delay term of E5, is at least `dc4.voi_margin` times its cost c_q, with cost counting money, time, attention and side effects | 3 | MUST | R |
| DC4-029 | The single-query screen is not final: pairs and small bundles among the top load-bearing queries are checked for complementarity (E3), and a bundle that passes DC4-028 jointly is acquired even when each part fails alone | 2 | MUST | R |
| DC4-030 | Values of queries that may share an upstream source are never summed; their joint value is computed with the dependence correction of Part IV | 2 | MUST | R |
| DC4-031 | The acquisition budget and the stopping rule (E6) are sealed in the ledger before the first acquisition and are not loosened without a recorded checkpoint decision (DC4-INV-10) | 2 | MUST | R |
| DC4-032 | When acquisition spend reaches `dc4.max_info_share` of the node budget, the agent holds a checkpoint and records one of: decide now, continue under a new sealed budget with its reason, or escalate | 3 | MUST | R |
| DC4-033 | For each source the agent tracks marginal yield of load-bearing evidence and leaves the source when the marginal rate falls below the average rate (E4), recording both rates | 4 | MUST | R |
| DC4-034 | Every query's value is discounted by its chance of arriving before the deadline and its delay cost (E5); a query that cannot arrive in time is not run for that decision, and the decision is made robustly | 3 | MUST | R |
| DC4-035 | A decision is declared sufficiently informed only when both prongs of E6 hold, with the residual set and the tolerated regret recorded | 2 | MUST | V |
| DC4-036 | When the value prong holds and the robustness prong fails, the decision is reported as fragile at its information floor with the residual set, and v2 remedies are applied; it is never reported as settled | 2 | MUST | A |
| DC4-037 | Acquisition stops when the value prong of E6 holds or the sealed budget or deadline is reached; further acquisition needs a recorded new decision | 3 | MUST | R |
| DC4-038 | A decision with an open load-bearing requirement that passes DC4-028 is not final; a verifier checks the map for such requirements before the decision is released | 2 | MUST | V |
| DC4-039 | A clarifying question to the requester is asked only when E7 is positive, bundled into one question per round, within DC-15 | 4 | MUST | R |
| DC4-040 | When more than one decision model is plausible, the models and their weights are recorded and value is computed on the model-averaged state (E8) | 3 | MUST | R |
| DC4-041 | A requirement that any agent marks as possibly decisive but that is priced at zero value is reviewed by an independent agent for an omitted state, action or mechanism; an omission found revises the model and every value is recomputed | 3 | MUST | V |
| DC4-042 | The agent MAY acquire a fact below the margin for this node when the same fact serves other nodes, recording those nodes and the summed value across them | 5 | MAY | R |
| DC4-257 | Every value estimate carries the version of the decision frame it was computed under; when the frame changes, unstarted queries are repriced and dropped if they fail DC4-028, started ones get a continue-or-abort check on their remaining cost, values within 2δ of each other under a utility uncertain by δ (E9) are ranked as ties and ordered by cost, and a value from an older version never justifies spend | 2 | MUST | R |
| DC4-258 | When the top queries interact (a complementary bundle by E3, sequential dependence, or options inspected before choice), the acquisition order comes from a lookahead (E11) at least as deep as the largest complementary bundle, or from the index rule (E12) where its conditions hold; a greedy order is used only where adaptive submodularity is argued, and the rule used is recorded | 3 | MUST | R |
| DC4-259 | A query whose outcome could add or remove an action is priced by its option-discovery value (E10), computed beside the other planned queries with π from a recorded reference class; it is never priced at zero because the action is absent from the current frame | 2 | MUST | R |
| DC4-260 | Each query has a latest useful start (E13) from the time reserve sealed under DC4-228, and a query not started by then is not run for that decision; a provisional default action is recorded at every checkpoint and becomes the decision if the deadline arrives first | 3 | MUST | R |
