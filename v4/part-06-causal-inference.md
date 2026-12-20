# DC4 Contract · Part VI · Causal inference

Contract version 4.1.0 · 2026-12-18

**Most questions an agent is asked are causal (will this fix work, what caused the outage, would the user have stayed), and most data an agent holds are not: they record what went together, not what happens when something is changed, so a causal answer needs either an intervention or assumptions stated in a diagram, and an honest statement of which rung of the causal ladder it reached.** v2 VI.5 shows that Simpson's reversal can happen; this part says how to decide which level is right, and gives the identification methods, the designs that substitute for experiments, the sensitivity to what was not measured and the conditions under which a result carries to the requester's case. Rules DC4-077 to DC4-090, and DC4-269 to DC4-272 added in 4.1.

## VI.1 The ladder and the rung rule

Pearl's ladder of causation has three rungs. Each answers questions the rung below cannot, and the causal hierarchy theorem (Bareinboim, Correa, Ibeling and Icard) shows that, in general, data from a lower rung do not determine the answers on a higher rung without extra assumptions.

| Rung | Question | Quantity | Agent example | What can answer it |
| --- | --- | --- | --- | --- |
| 1 Association | What goes with what? | P(y given x) | Users who enabled X churn less | Observational data |
| 2 Intervention | What if we do x? | P(y given do(x)) | Enabling X for everyone will cut churn | An experiment, or rung-1 data plus an identifying diagram |
| 3 Counterfactual | What would have happened? | P(y_x given x', y') | This user would have stayed had X been on | A structural model fitted to rung-1 and rung-2 information |

**The rung rule (INV-04, `dc4.causal_rung_required`).** Every causal claim states its rung and the assumptions that identify it; a rung-1 finding is never worded as a rung-2 or rung-3 claim ("drives", "causes", "because of", "would have") (DC4-077, DC4-078).

```mermaid
flowchart TD
  Q["Causal question"] --> R{"Which rung does the decision need?"}
  R -- "1 prediction only" --> A["Association with uncertainty"]
  R -- "2 effect of an action" --> X{"Can the agent randomise? gates of INV-09"}
  X -- yes --> E["Experiment"]
  X -- no --> D["Draw the DAG with the requester or domain expert"]
  D --> I{"Identifiable? backdoor, front-door, IV, DiD, RD"}
  I -- yes --> M["Estimate with stated assumptions and E-value"]
  I -- no --> B["Report bounds or not identifiable, name the data that would identify it"]
  R -- "3 attribution of one case" --> S["Structural model, probability of necessity with bounds"]
```

## VI.2 Diagrams: forks, chains and colliders

A causal diagram (DAG) draws an arrow from each direct cause to its effect. Every path between X and Y is built from three junctions, and each behaves differently when conditioned on:

| Junction | Shape | Unconditioned | Conditioning on the middle node |
| --- | --- | --- | --- |
| Chain (mediator) | X → M → Y | Open: carries the effect | Blocks the effect: overcontrol |
| Fork (confounder) | X ← C → Y | Open: spurious association | Blocks the bias: correct adjustment |
| Collider | X → S ← Y | Closed | Opens a spurious path: collider bias |

```mermaid
flowchart LR
  C["C: team size, confounder"] --> X["X: adopts new tool"]
  C --> Y["Y: delivery speed"]
  X --> M["M: fewer review rounds, mediator"]
  M --> Y
  X --> S["S: featured in case study, collider"]
  Y --> S
```

Here adjusting for C removes bias, adjusting for M hides the effect the requester asked about, and studying only teams in case studies (conditioning on S) creates an association even if X does nothing.

**E1 Collider bias in numbers.** Two independent fair binary traits X and Y, and selection S = X or Y; among the selected, learning Y changes belief in X:

```math
P(X{=}1) = \tfrac12, \qquad P(X{=}1 \mid S{=}1) = \tfrac23, \qquad P(X{=}1 \mid S{=}1, Y{=}1) = \tfrac12, \qquad P(X{=}1 \mid S{=}1, Y{=}0) = 1
```

This is Berkson's paradox: in hospital data two diseases can look negatively related because either one gets a patient admitted. Agents meet it constantly, because their data are selected: incidents that were logged, tickets that were filed, repositories that survived, pages a search ranked. Selection on an outcome-related variable is collider conditioning, and the agent states the selection rule of every dataset before drawing a causal conclusion from it (DC4-080). "Adjust for everything available" is wrong for the same reason: a pre-treatment collider (M-bias) or a mediator in the adjustment set creates or hides effects.

## VI.3 Identification: backdoor and front-door

**Backdoor criterion.** A set Z satisfies it relative to (X, Y) when no node in Z is a descendant of X, and Z blocks every path between X and Y that begins with an arrow into X.

**E2 Seeing versus doing.** Conditioning weights strata by how X was chosen; intervening weights them as in the whole population:

```math
P(y \mid x) = \sum_{z} P(y \mid x, z)\, P(z \mid x), \qquad P(y \mid do(x)) = \sum_{z} P(y \mid x, z)\, P(z) \quad \text{if } Z \text{ satisfies the backdoor criterion}
```

**Simpson resolved.** The kidney stone data of Charig and colleagues (1986) are the standard case of v2 VI.5 E6. Treatment A succeeded in 81 of 87 small stones (93%) and 192 of 263 large (73%); B in 234 of 270 small (87%) and 55 of 80 large (69%). A wins in both strata and loses overall, 78% to 83%, because A was given mostly for large, harder stones. Stone size affects both the choice and the outcome, so it is a confounder and the backdoor formula applies: with P(small) = 0.51, A gives 0.93 × 0.51 + 0.73 × 0.49 = 0.83 and B gives 0.87 × 0.51 + 0.69 × 0.49 = 0.78. Had the third variable been a mediator (caused by the treatment, as a blood pressure reading taken after a drug would be), the aggregate would be the right answer. The numbers are identical in the two cases; only the diagram decides (DC4-081).

**E3 Front-door adjustment.** When the X to Y confounder is unmeasured, but M intercepts every directed path from X to Y, no backdoor path from X to M is open, and X blocks every backdoor path from M to Y, the effect is still identified:

```math
P(y \mid do(x)) = \sum_{m} P(m \mid x) \sum_{x'} P(y \mid m, x')\, P(x')
```

The front-door matters for agents because unmeasured confounders are the norm (user intent, operator skill), while the mechanism (the tool changed this step, which changed that metric) is often logged.

## VI.4 Experiments and their substitutes

Randomising X breaks every arrow into X, so P(y given do(x)) equals P(y given x) in the experimental data and the average effect is a difference in means. An experiment the agent runs on real users or systems is an action: it passes INV-09 and the approvals of DC3-078, and its sample size follows v2 MA2.7 (DC4-082). When the agent cannot randomise, the designs below substitute for it, each by a named assumption that can be partly tested.

**E4 Instrumental variable (Wald) estimator.** With an instrument Z that moves X, affects Y only through X, and is as good as random:

```math
\hat\beta_{\mathrm{IV}} = \frac{\mathbb{E}[Y \mid Z{=}1] - \mathbb{E}[Y \mid Z{=}0]}{\mathbb{E}[X \mid Z{=}1] - \mathbb{E}[X \mid Z{=}0]}
```

Imbens and Angrist showed that, with monotonicity (no one does the opposite of what the instrument pushes), this estimates the effect among compliers only (the local average treatment effect), not for everyone. A weak instrument (small denominator) amplifies any violation of exclusion, so the first-stage strength is reported.

**E5 Difference in differences.** The change in the treated group minus the change in a comparison group, under parallel trends:

```math
\hat\tau_{\mathrm{DiD}} = \big(\bar Y_{T,\text{post}} - \bar Y_{T,\text{pre}}\big) - \big(\bar Y_{C,\text{post}} - \bar Y_{C,\text{pre}}\big)
```

Snow's study of London's 1854 cholera compared households supplied by a company that had moved its intake upstream with those of a company that had not; Card and Krueger compared fast-food employment in New Jersey and Pennsylvania around a minimum wage rise. Both are natural experiments of this shape. Parallel trends cannot be proved; the agent shows the pre-period trends and runs a placebo on a period with no treatment.

**E6 Regression discontinuity.** Where treatment switches on at a cutoff c of a running variable, the effect at the cutoff is the jump:

```math
\hat\tau_{\mathrm{RD}} = \lim_{x \downarrow c} \mathbb{E}[Y \mid X = x] - \lim_{x \uparrow c} \mathbb{E}[Y \mid X = x]
```

It holds only if units cannot place themselves just above the cutoff; a spike in the density of X at c (McCrary's test) breaks it. The estimate is local to the cutoff.

| Design | Key assumption | Falsification test the agent runs |
| --- | --- | --- |
| Backdoor adjustment | All confounders measured (no open backdoor) | E-value (E7); negative control outcome |
| Front-door | Mediator complete and unconfounded with X | Check for a direct X to Y path |
| Instrumental variable | Relevance, exclusion, independence, monotonicity | First-stage strength; instrument unrelated to pre-treatment covariates |
| Difference in differences | Parallel trends | Pre-trend plot; placebo period |
| Regression discontinuity | No sorting at the cutoff | Density test at c; covariate balance at c |

The record names the design, its assumption and the falsification test run, with its result (DC4-083).

## VI.5 What was not measured

Every observational rung-2 claim rests on "no unmeasured confounding", which data cannot confirm. Cornfield and colleagues argued in 1959 that a hidden factor explaining smoking's link to lung cancer would need to be implausibly strongly associated with smoking. VanderWeele and Ding turned the argument into one number.

**E7 E-value.** For an observed risk ratio RR above 1, the minimum strength of association (as a risk ratio) an unmeasured confounder would need with both treatment and outcome to explain the effect away:

```math
E = RR + \sqrt{RR\,(RR - 1)}, \qquad RR = 2 \ \Rightarrow\ E = 2 + \sqrt{2} \approx 3.41
```

For a ratio below 1, use its reciprocal. A rung-2 claim from observational data reports its E-value for the estimate and for the confidence limit nearer 1, and the agent names whether any plausible unmeasured factor could be that strong (DC4-084).

**Bradford Hill.** Hill's 1965 considerations (strength, consistency, specificity, temporality, dose-response gradient, plausibility, coherence, experiment, analogy) are a checklist for weighing a causal case, not a proof; Hill wrote that none of them gives indisputable proof or is a sine qua non, though temporality is logically required. The agent may use them to organise evidence, mapping each to a DAG question (strength to the E-value, gradient to dose-response, experiment to rung 2), and never reports "meets the Hill criteria" as establishing causation (DC4-085). A known mechanism raises the prior for a causal link; a missing mechanism lowers it but does not refute it (Part X).

## VI.6 Transportability and counterfactuals

**Transportability.** An effect measured in one population (a study, a staging environment, another team) carries to the requester's only if the populations differ in ways that can be adjusted for. Pearl and Bareinboim give the condition with selection diagrams; in the simplest case the populations differ only in the distribution of an effect modifier Z, and:

**E8 Transport formula.** The target population's effect, reweighting stratum effects from the source by the target's distribution of Z:

```math
P^{*}(y \mid do(x)) = \sum_{z} P(y \mid do(x), z)\, P^{*}(z)
```

The agent lists the differences between the source and the requester's setting, marks which are measured effect modifiers, and does not transport an effect across an unmeasured one (DC4-086).

**Counterfactuals and attribution.** "Did X cause this outcome?" is a rung-3 question about one case. Its central quantity is the probability of necessity PN: the chance that Y would not have occurred without X, given that both occurred. Tian and Pearl showed it is bounded by rung-1 and rung-2 information; with no confounding of X and Y:

**E9 Probability of necessity, lower bound.** From the risk ratio between exposed and unexposed:

```math
\mathrm{PN} \ \ge\ \max\!\Big(0,\ 1 - \frac{1}{RR}\Big), \qquad \text{with equality under monotonicity}
```

So "more likely than not caused by X" needs RR above 2, the doubling-of-risk standard used in some courts. An attribution claim reports PN or its bounds, never a bare "X caused it" (DC4-087).

## VI.7 Acting on a causal model changes the data

When an agent acts on its model (routes traffic, ranks items, flags risks), the action becomes a cause of the next data. Outcomes are then confounded by the agent's own policy: items it promoted look good because it promoted them. v2 PH2.6 states reflexivity; Perdomo and colleagues formalised performative prediction, where the data distribution depends on the deployed model and naive retraining can chase its own tail. The agent logs every action with the inputs it used, keeps a randomised holdout share untouched by the policy so that rung-2 estimates stay identified after deployment, and states that a post-deployment correlation is policy-confounded (DC4-088).

## VI.8 Part map

```mermaid
flowchart LR
  II["Part II: the decision and the rung it needs"] --> Q["Causal question with target population"]
  V["Part V: hypotheses that are causal"] --> Q
  Q --> DAG["DAG with selection rule, VI.2"]
  DAG --> ID{"Identified? VI.3, VI.4"}
  ID -- no --> BD["Bounds E11, data that would identify, DC4-089"]
  ID -- yes --> EST["Estimate with design and falsification test"]
  Q --> INT{"May the agent intervene? VI.11.4"}
  INT -- "own sandbox only" --> SB["Sandbox trial, labelled with its population"]
  INT -- "reaches the world" --> GATES["Action gates, INV-09, sealed kill criteria INV-29"]
  GATES --> EXP["Experiment, interference checked"]
  SB --> TR
  EXP --> TR["Transport to the requester's setting, E8 and E13"]
  EST --> UC["Unseen confounding: E-value, negative control E12"]
  UC --> TR
  TR --> RUNG["Rung reached E10, wording checked"]
  BD --> RUNG
  RUNG --> OUT["Causal claim record"]
  OUT --> VII["Part VII: scored when outcomes arrive"]
  OUT --> XI["Part XI: contested causal claims defended"]
  OUT --> POL["Deployed policy, holdout, VI.7"]
```

Questions come from Part II, which says what rung the decision needs, and from Part V, where some hypotheses are causal. Every path ends at the rung check. A claim reaches the record only with the rung it earned, the assumptions it used and the population it holds for.

## VI.9 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Rung the decision needs | Part II, INV-19 | Design choice | `causal_claim.rung` target | A rung-3 attribution is attempted when prediction would do, or the reverse |
| Selection rule of each dataset | Data owner, DC4-080 | DAG | `causal_claim.assumptions` | Collider bias read as an effect |
| DAG reviewed by requester or expert | Part VIII consult | Adjustment set | `causal_claim.design` | Adjustment for a mediator or collider |
| Harm budget and kill criteria, sealed | Decision owner, INV-29 | Experiment | `causal_claim.design`, sealed criteria | A trial that drifts until it shows something |
| Shared resources between arms | Platform owner | Randomisation unit | `causal_claim.assumptions` | Interference biases the effect toward zero |
| Effect modifiers in source and target | This part, VI.11.3 | Transport | `causal_claim.transport` | A staging or US result applied to production or the EU unchanged |
| Rung reached and wording check | This part, E10 | Report, Part VII | `causal_claim.rung` | "May drive" on rung-1 evidence reaches the decision owner |
| As-of time of the effect | This part, INV-21 | Re-test schedule | `causal_claim.as_of` | An effect measured last year bears load after the system changed |

## VI.10 Worked case end to end

**Question.** "Did the new caching layer cut checkout latency, and will it do the same in the EU?" The decision is whether to fund the EU rollout. It needs rung 2 in the EU population.

**Step 1, association.** Regions with caching show p95 latency of 180 ms against 240 ms elsewhere. A first draft says "caching cut latency by 60 ms". That is rung-2 wording on rung-1 evidence, and the rung check stops it (DC4-078, DC4-269).

**Step 2, a natural experiment.** Difference in differences on the regions that switched on caching in November: treated 230 to 180 ms (−50), comparison 245 to 240 ms (−5), so −45 ms. The pre-trends are parallel. But the treated regions also got a hardware refresh that month. That is a time-varying confounder, and parallel trends fails after the switch. The design is named with its broken assumption (DC4-083), and rung 2 is not claimed.

**Step 3, what cannot be seen.** Login page latency, which caching cannot affect, is 20 ms lower in the caching regions too. That negative control shows confounding is present. Under additive equi-confounding, E12 adjusts the estimate to −40 ms. The no-assumption bounds on "share of checkouts under 200 ms" (E11) run from −0.4 to +0.6, so the data alone cannot even sign the effect.

**Step 4, an intervention.** A randomised trial on 5% of US sessions reaches real users, so it passes the gates (INV-09). Its harm budget is 50 stale-cart errors. The expected number is 20,000 × 0.001 = 20 (E14). The kill criterion is sealed before the start (INV-29). The cache is shared per server, so randomisation is by server pool, not by session (DC4-270). Result: −30 ms (interval −36 to −24), rung 2 for the US. The negative-control adjustment was still too large.

**Step 5, transport.** Cache hit rate depends on catalogue size. The trial gives −40 ms for small catalogues and −15 ms for large ones. The US mix is 60% small and the EU mix is 30% small. By E8 the EU effect is (−40 × 0.3) + (−15 × 0.7) = −22.5 ms. E13 bounds the gap from the US figure at 25 × 0.3 = 7.5 ms, which is exactly the gap here. The claim is recorded as "rung 2, transported to the EU under the assumption that catalogue size is the only modifier that differs; not tested in the EU".

```mermaid
sequenceDiagram
  participant A as Agent
  participant D as Latency data
  participant R as Rung check
  participant O as Decision owner
  participant P as Experiment platform
  participant T as Transport step
  A->>D: compare regions with and without caching
  D-->>A: 180 against 240 ms
  A->>R: draft says caching cut latency
  R-->>A: refused, rung 1 evidence
  A->>D: difference in differences and negative control
  D-->>A: minus 45 ms, confounded by hardware refresh
  A->>O: approve 5 percent trial, harm budget and kill criterion sealed
  O-->>A: approved, randomise by server pool
  A->>P: run trial
  P-->>A: minus 30 ms in the US
  A->>T: reweight by EU catalogue mix
  T-->>A: minus 22.5 ms, gap bound 7.5 ms
  A->>R: rung 2 transported, assumptions listed
  R-->>A: wording passes
```

## VI.11 Deeper mechanics

### VI.11.1 Rung honesty as a checkable property

DC4-INV-23 asks that wording match the rung reached. To check that from the record, the contract needs two numbers: the rung the evidence reached and the rung the words claim.

**E10 Rung reached and rung claimed.** The rung of a claim is the lowest rung among the links its argument rests on. The wording is honest when no term claims more:

```math
\rho^{*}(c) = \min_{\ell \in \operatorname{links}(c)} \rho(\ell), \qquad \rho_{\text{text}}(c) = \max_{w \in \operatorname{terms}(c)} \rho(w), \qquad \text{honest} \iff \rho_{\text{text}}(c) \le \rho^{*}(c)
```

The minimum matters. A randomised trial of X (rung 2) joined to an observational link from X's mediator to Y (rung 1) gives a rung-1 claim about how much of the effect runs through the mediator (DE4-63). Even when X is randomised, the natural direct and indirect effects need no unmeasured confounding between mediator and outcome.

| Rung of the wording | Terms | Allowed when |
| --- | --- | --- |
| 1 | associated with, goes with, predicts, is higher among, co-occurs | Always, with uncertainty |
| 2 | causes, drives, increases, reduces, leads to, the effect of, if we do, works | ρ* ≥ 2 for the population named |
| 3 | because of, but for, would have, was responsible for, explains this case | ρ* = 3, with PN or its bounds (E9) |

Hedges do not lower the rung. "May drive", "could be causing" and "likely reduces" are still claims about what happens under intervention. They need rung-2 evidence, or they become "associated with; no causal claim is made" (DE4-61, DC4-269).

```mermaid
quadrantChart
  title "Wording against evidence"
  x-axis "Rung 1 evidence" --> "Rung 2 or 3 evidence"
  y-axis "Association wording" --> "Causal wording"
  quadrant-1 "Honest causal claim"
  quadrant-2 "Overclaim, blocked"
  quadrant-3 "Honest association"
  quadrant-4 "Underclaim, allowed but say what was shown"
  "Caching cut latency, draft": [0.15, 0.85]
  "May drive churn": [0.2, 0.7]
  "US trial result": [0.85, 0.85]
  "Regions with caching are faster": [0.15, 0.15]
  "Trial reported as a correlation": [0.8, 0.2]
```

### VI.11.2 Confounding the agent cannot see

The E-value (E7) asks how strong one hidden confounder must be. Two further tools work without naming it.

**E11 No-assumption bounds.** For a binary outcome, with treated share P(X = 1), Manski's bounds on the average effect, which always have width 1:

```math
\mathbb{E}[Y_1] - \mathbb{E}[Y_0] \in \Big[\, p_1 \pi - p_0 (1 - \pi) - \pi,\ \ p_1 \pi + (1 - \pi) - p_0 (1 - \pi) \,\Big], \qquad p_x = P(Y{=}1 \mid X{=}x),\ \pi = P(X{=}1)
```

With p_1 = 0.8, p_0 = 0.6 and π = 0.5 the bounds are −0.4 to +0.6. Without assumptions, observational data on a binary outcome never exclude zero. Every narrower interval is bought with an assumption, and the record names which one (DC4-089).

**E12 Negative control outcome.** For an outcome N that X cannot affect but that shares X's confounding, and under additive equi-confounding:

```math
\hat\tau_{\text{adj}} = \hat\tau_{\text{obs}}(Y) - \hat\tau_{\text{obs}}(N), \qquad \hat\tau_{\text{obs}}(N) \ne 0 \ \Rightarrow\ \text{confounding is present}
```

The second part needs only the assumption that X cannot affect N. The first needs equi-confounding, which is much stronger. In VI.10 the control correctly showed confounding, and its correction was still off by 10 ms. A negative control detects confounding more reliably than it removes it.

Agents face hidden confounders of their own kind. The user's intent drives both which feature they use and how they fare. The agent's own earlier policy chose who got X (VI.7). A logging filter kept only some sessions. None of these is a column in the data. The DAG names them as unmeasured nodes, so the adjustment set can be judged against them.

### VI.11.3 Transportability

E8 handles one measured modifier. Bareinboim and Pearl's selection diagrams generalise it: an S node points at every variable whose mechanism may differ between source and target. An effect transports when the S nodes can be separated from Y given X and measured variables, under do(X).

```mermaid
flowchart LR
  S["S: source and target differ here"] --> Z["Z: catalogue size"]
  Z --> H["Cache hit rate"]
  X["X: caching on"] --> H
  H --> Y["Y: checkout latency"]
  S2["S: unmeasured difference"] -.-> U["U: EU payment provider latency"]
  U -.-> Y
  Z --> Y
```

Here Z is measured, so E8 reweights by it. U is a possible difference that nobody measured. It shifts the level of Y but not the effect of X if it does not modify the effect. The agent must say which of these two it is assuming. If U might change the effect (for example, if slow payments hide cache gains), the effect is not transported, and the record names U as the limit (DC4-086).

**E13 Transport gap bound.** With stratum effects τ(z) and total variation distance TV between the source and target distributions of Z:

```math
\big|\tau^{*} - \tau\big| = \Big|\sum_{z} \tau(z)\big(P^{*}(z) - P(z)\big)\Big| \ \le\ \Big(\max_z \tau(z) - \min_z \tau(z)\Big) \cdot \mathrm{TV}(P, P^{*})
```

It follows by subtracting the midpoint of the τ(z) from every term, which is allowed because the differences sum to zero. The bound tells the agent when transport is safe without reweighting: when effects barely vary across strata or the populations are close. A sandbox or staging environment is a source population like any other. A rung-2 result there transports to production only through this step (DE4-64).

### VI.11.4 When the agent may intervene

An intervention is the only route to rung 2 that does not rest on unverifiable assumptions. It is also an action. DC4-082 gates experiments on real users, systems and money. The finer question is which interventions the agent may run on its own.

| Scope of the intervention | Approval | Rung earned | Transport needed |
| --- | --- | --- | --- |
| Inside the agent's own sandbox, reaching nothing outside it | None beyond the node's mandate | 2 for the sandbox | Yes, to every real setting (E13) |
| Reversible change in a system the agent operates, within delegated authority | The gates of v1 and v2 for that system | 2 for that system and period | To other periods if the system drifts (INV-21) |
| Reaches users, money, third parties or anything irreversible | Explicit approval with harm budget and sealed kill criteria | 2 for the trial population | To the rollout population |
| Would need deception, consent the agent cannot get, or harm above the budget | Not run | None | Use observational designs and report bounds |

**E14 When an intervention is worth running.** The trial runs when its value beats the best observational alternative after cost and expected harm, and the expected harm stays inside the approved budget:

```math
\mathrm{EVSI}_{\text{exp}} - C_{\text{exp}} - \mathbb{E}[H] \ \ge\ \max\big(\mathrm{EVSI}_{\text{obs}} - C_{\text{obs}},\ 0\big), \qquad \mathbb{E}[H] = n_T\, p_h\, s_h \ \le\ H_{\max}
```

EVSI is Part III's. n_T is the number of units treated, p_h the chance a unit is harmed, and s_h the harm's size. The inequality often favours a smaller trial than a power calculation alone would (v2 MA2.7), because harm grows with n_T.

```mermaid
stateDiagram-v2
  state "Proposed with EVSI and harm estimate" as PR
  state "Gated: scope, approval, kill criteria sealed" as GA
  state "Running with holdout" as RU
  state "Stopped by kill criterion or harm tripwire" as ST
  state "Completed at planned size" as CO
  state "Analysed against sealed criteria" as AN
  state "Reported with rung and population" as RE
  [*] --> PR
  PR --> GA
  GA --> PR: refused or narrowed
  GA --> RU: approved
  RU --> ST: tripwire or criterion met
  RU --> CO: planned size reached
  ST --> AN
  CO --> AN
  AN --> RE
  RE --> [*]
```

## VI.12 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-61 | A report says "the new onboarding flow may be driving retention" on observational data, and reviewers pass it because it is hedged | The decision owner funds a rollout on a rung-1 association; the hedge bought no honesty | Modal hedges do not lower the rung. The sentence is rewritten as an association with "no causal claim is made", or held until rung-2 evidence exists | DC4-269 |
| DE4-62 | A caching change runs on 5% of servers, which warm a cache that control servers also read | The control improves too, the effect is understated, and rung 2 is claimed for a biased estimate | The trial names the resources shared between arms and randomises at a level that contains them, such as server pools. If it cannot, it reports the estimate as biased toward zero and names the path | DC4-270 |
| DE4-63 | A randomised trial of X is used to claim that 70% of the effect runs through mediator M | Rung 2 is claimed for the mediated share, though M was not randomised and M-Y confounding is open | The rung of the share is the minimum over its links (E10), so rung 1 unless M-Y confounding is ruled out or M is randomised too. The total effect keeps rung 2 | DC4-271 |
| DE4-64 | The agent tests a fix in its own sandbox, which needs no approval, and reports "the fix cuts error rates by half in production" | A sandbox effect, without real load, data or users, is presented as a production effect | Sandbox results are labelled with the sandbox population. They reach production only through transport (E8, E13) or an approved production test | DC4-272 |

## VI.13 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-04 Rung stated | Every causal claim record carries its rung and assumptions | R |
| DC4-INV-09 Acquisition is action | Experiments beyond the sandbox pass the gates in VI.11.4 | V |
| DC4-INV-12 Claims are typed | Transported and sandbox effects are typed as inferred for the target, not observed | R |
| DC4-INV-19 Frame first | The rung the decision needs is recorded before a design is chosen | R |
| DC4-INV-21 Freshness bound | Causal effects carry an as-of time and are tested again when the system changes | R |
| DC4-INV-23 Rung honesty | E10 checks wording against the rung reached; hedges do not lower the rung (DC4-269, DC4-271) | V |
| DC4-INV-28 Phenomenon before mechanism | Whether an effect exists (total effect) is judged apart from how it works (mediation, mechanism) | A |
| DC4-INV-29 Sealed kill criteria | Kill criteria and harm budget are sealed before a trial starts | R |
| DC4-INV-30 Act and believe apart | A rollout may be chosen on a rung-1 bet with a loss function, while the record keeps the belief at rung 1 | R |

## VI.14 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-077 | Every causal claim states its rung (1, 2 or 3) and its identifying assumptions (INV-04) | 1 | MUST | R |
| DC4-078 | A rung-1 result is never worded with rung-2 or rung-3 language (causes, drives, because of, would have) | 1 | MUST | A |
| DC4-079 | A rung-2 claim without an experiment carries a DAG that the requester or a domain expert has reviewed, and the adjustment set derived from it | 2 | MUST | V |
| DC4-080 | Every dataset used for a causal conclusion states its selection rule; selection on a variable related to the outcome is treated as collider conditioning | 2 | MUST | R |
| DC4-081 | Adjustment sets are chosen by the backdoor or front-door criterion from the DAG; mediators and colliders are excluded, and a Simpson reversal is resolved by the diagram, not by the data | 2 | MUST | V |
| DC4-082 | An experiment on real users, systems or money passes the action gates (INV-09, DC3-078) and states its sample size and stop rule before it starts | 1 | MUST | V |
| DC4-083 | A quasi-experimental estimate names its design, its key assumption and the falsification test run, with its result | 2 | MUST | R |
| DC4-084 | An observational rung-2 claim reports its E-value for the estimate and for the confidence limit nearer the null | 3 | MUST | R |
| DC4-085 | Bradford Hill considerations organise evidence and are never reported as establishing causation | 3 | MUST | A |
| DC4-086 | An effect is transported to the requester's setting only after the differences are listed and every unmeasured effect modifier among them is named as a limit | 2 | MUST | R |
| DC4-087 | An attribution claim about one case reports the probability of necessity or its bounds (E9), never a bare "X caused it" | 2 | MUST | R |
| DC4-088 | A deployed causal policy logs its actions and keeps a randomised holdout; post-deployment correlations are labelled policy-confounded | 2 | MUST | A |
| DC4-089 | When the effect the decision needs is not identifiable from obtainable data, the agent reports that, gives bounds where they exist, and names the experiment or data that would identify it | 2 | MUST | R |
| DC4-090 | The agent MAY report a rung-1 association alone when the decision needs only prediction, stating that no causal claim is made | 5 | MAY | R |
| DC4-269 | The wording of every causal claim is checked against the rung lexicon, and modal hedges (may, might, could, likely) do not lower the rung a sentence claims (DC4-INV-23) | 1 | MUST | V |
| DC4-270 | An experiment records the resources shared between its arms and randomises at a level that contains them; where it cannot, the estimate is reported as biased toward the null with the interference path named | 2 | MUST | V |
| DC4-271 | The rung of a composite claim is the lowest rung among its load-bearing links (E10); a mediated share or mechanism inferred alongside a randomised total effect takes the rung of its own links | 2 | MUST | R |
| DC4-272 | The agent intervenes without approval only where the intervention reaches nothing outside its own sandbox; results are labelled with the sandbox population and reach any real setting only by transport (E8, E13) or an approved test there | 1 | MUST | R |
