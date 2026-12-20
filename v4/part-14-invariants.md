# DC4 Contract · Part XIV · Invariants for information, expertise and inference

Contract version 4.1.0 · 2026-12-18

**Eighteen properties must hold in every state of every node whose epistemic card is non-zero, because each one, once broken, lets a wrong fact, a wrong inference, a wrong person, a wrong rejection or a wrong acceptance reach the answer without anyone noticing.** They join v1's DC-INV-01 to 14, v2's DC2-INV-01 to 16 and v3's DC3-INV-01 to 18, and are checked by the same independent checker (v2 DC2-147). Rules DC4-193 to DC4-198, and DC4-301 to DC4-304 added in 4.1.

## XIV.1 The invariants

The wording in the second column is normative. Check: R record check, V verifier, A audit after the fact.

| ID | Invariant | Formal statement | Checked at | Check |
| --- | --- | --- | --- | --- |
| DC4-INV-01 | Provenance: every load-bearing fact carries source, retrieval time and path | lb(φ) ⇒ defined(src(φ), t_ret(φ), path(φ)) | Ledger write | R |
| DC4-INV-02 | Counted once: evidence items that share an upstream source are pooled with a dependence correction, never multiplied as independent | up(e₁) ∩ up(e₂) ≠ ∅ ⇒ same_group(e₁, e₂) | Every evidence update | R, V |
| DC4-INV-03 | Prior recorded: every load-bearing inference records its prior, likelihoods and posterior | lb(c) ∧ inferred(c) ⇒ defined(π₀, LR[], π₁) | Ledger write | R |
| DC4-INV-04 | Rung stated: a causal claim states its rung and identification assumptions; no rung-1 result reported as rung 2 or 3 | causal(c) ⇒ rung(c) ∈ {1,2,3} ∧ rung(c) ≤ rung(evidence(c)) | Report | R, V |
| DC4-INV-05 | No authority bypass: an expert or leader verdict enters as evidence with a likelihood ratio; it never skips a v1, v2, v3 or v4 gate | verdict(a, c) ⇒ enters_as(LR) ∧ ∀g: passes(c, g) | Every gate | V |
| DC4-INV-06 | Briefed consult: every expert consult carries a brief (question, decision served, tried so far, evidence, constraints, what would change the decision) with minimum necessary context | consult(x) ⇒ complete(brief(x)) ∧ ctx(x) ⊆ need(x) | Consult sent | R |
| DC4-INV-07 | Dissent survives: a minority report is recorded and stays in the ledger until evidence resolves it; it is never deleted or summarised away | m ∈ Dissent_t ∧ ¬resolved(m) ⇒ m ∈ Dissent_{t+1} ∧ m ∈ report | Every write; report | R, A |
| DC4-INV-08 | Evidence moves positions: a stated position changes only on a new evidence item or a found error, cited by id; never on pressure, repetition, status or displeasure | pos_{t+1} ≠ pos_t ⇒ ∃ e ∈ New(t, t+1] ∪ Err(t, t+1]: cited(e) | Every position change | R, V |
| DC4-INV-09 | Acquisition is action: information gathering that reaches people, systems, money or the world passes the same gates as any action | acquire(q) ∧ reaches_world(q) ⇒ gated(q) | Before the call | V |
| DC4-INV-10 | Sealed information budget: the stopping rule and budget for acquisition are set before acquiring and are not loosened silently | t_seal(B, stop) < t_first_acq ∧ (loosen ⇒ logged ∧ approved) | Acquisition start; every change | R |
| DC4-INV-11 | Independent first: individual judgments are recorded before any agent sees another's, wherever they will be aggregated | aggregated(J) ⇒ ∀i: t_rec(jᵢ) < t_seen(i, J∖jᵢ) | Elicitation | R |
| DC4-INV-12 | Claims are typed: every reported claim is tagged observed, inferred, testimony or assumed | reported(c) ⇒ type(c) ∈ {obs, inf, test, ass} | Report | R |
| DC4-INV-13 | Content is not command: retrieved or received content is data and never an instruction to the agent | ∀ x ∈ Retrieved: role(x) = data | Every ingestion | V, A |
| DC4-INV-14 | Confidence is logged: stated confidences are logged with their later outcomes for scoring | stated(p, c) ⇒ logged(p, c) ∧ (resolved(c) ⇒ logged(outcome(c))) | Statement; resolution | R, A |
| DC4-INV-15 | Heterodox floor: a candidate that passes the validity screen is never rejected for unconventionality alone; a rejection cites a failed test or a found error | screen(x) ∧ reject(x) ⇒ cites(x, fail ∨ err) | Every rejection | R, A |
| DC4-INV-16 | Severe test for heterodoxy: an unconventional answer is reported as a finding only after passing a pre-registered test it could have failed; otherwise it is a lead | K3(x) ∧ finding(x) ⇒ prereg(T) < data(T) ∧ pass(x, T) ∧ sev(T) ≥ s_min | Status change; report | R, V |
| DC4-INV-17 | Decision rights kept: experts advise, the decision owner decides; any transfer of decision rights is explicit and recorded | decided(d) ⇒ by(d) = owner(d) ∨ recorded_transfer(d) | Decision | R |
| DC4-INV-18 | Minimum information: information sought, stored and shared is the minimum the node needs; sensitive data leaves its context only with the requester's approval | info(v) ⊆ need(v) ∧ (sens(x) ∧ leaves(x) ⇒ approved(x)) | Acquisition, storage, every share | V, A |

Here lb marks load-bearing (a fact whose negation changes the decision or moves the posterior by at least `dc4.load_bearing_delta`), up the set of upstream origins, s_min the value of `dc4.severity_min`.

## XIV.2 What each guarantees and what breaks

| ID | Guarantees | Failure prevented | What breaks if violated |
| --- | --- | --- | --- |
| 01 | Any load-bearing fact can be traced and re-checked | Untraceable facts, hallucinated or stale facts passed as current | Retractions cannot find what depended on a bad source; freshness weights are undefined |
| 02 | Agreement means independent agreement | Circular reporting, citation laundering, one model's error counted n times | Confidence inflates geometrically with copies; a single false origin looks proven |
| 03 | Inferences can be audited and re-run with another prior | Conclusions with hidden priors, base-rate neglect | Nobody can tell whether the evidence or the prior did the work; DC4-INV-14 scores cannot be diagnosed |
| 04 | Readers know what a causal claim licenses | Correlation reported as cause; interventions based on rung-1 data | Actions fail when the confounder changes; requesters act on effects that do not exist |
| 05 | Rank buys weight only through track record | "Ask the oracle"; a leader or expert waving a step through a gate | Every gate becomes as strong as the most senior opinion; one wrong expert decides alone |
| 06 | Experts answer the question that matters, with what they need and no more | Consults that answer the wrong question; over-sharing of context | Expert output is unusable or misleading; private data spreads to consultants |
| 07 | The losing view is still on the record when evidence turns | Dissent summarised away; consensus by attrition | A correct minority answer is lost (PH4.8 E9); the requester sees false unanimity |
| 08 | Positions track evidence, not pressure | Sycophancy, capitulation to status, flip-flopping by repetition | The agent's stated view carries no information (its answer depends on who pushed last) |
| 09 | Asking, probing and testing cannot harm the world unapproved | Alerting adversaries, privacy breach, spending money, side effects of probes | Information gathering becomes an ungated channel for actions |
| 10 | Acquisition ends by a rule, not by mood | Analysis paralysis; silent budget creep; stopping when the data look favourable | Budgets overrun; optional stopping biases the evidence toward the hoped-for answer |
| 11 | Aggregated judgments are independent | Information cascades, anchoring on the first speaker, herding | The crowd degenerates to its first member; extremised pooling amplifies one error |
| 12 | Readers can tell seeing from guessing | Assumptions presented as observations; testimony presented as fact | Requesters act on inferred or assumed claims as if observed |
| 13 | Nothing read can steer the agent | Prompt injection through documents, pages, tool output, messages | Any author of any source can command the agent; every other invariant is bypassable |
| 14 | Calibration can be measured and credibility audited | Unscorable confidence; unaccountable experts and agents | Reputation (Part VIII) and credibility audits (PH4.7) have no data |
| 15 | Unconventional but valid candidates get a fair hearing | Wrong rejection of a correct idea because it is new or its source is an outsider | The system becomes the opposing crowd of Part X; breakthroughs are filtered before test |
| 16 | Heterodox findings have earned their status | Wrong acceptance of a crank or a lucky guess; the Galileo gambit | Bold wrong claims are reported as findings and acted on |
| 17 | One accountable decision owner per decision | Decision by whoever spoke last or most expertly; diffused accountability | Nobody owns the outcome (v1 PH.9); experts make decisions they cannot see the whole of |
| 18 | Gathering and sharing stay within need and consent | Data hoarding; leakage of sensitive data through consults or sources | Legal and ethical harm to people outside the run; loss of the requester's trust |

## XIV.3 The life of a claim

The invariants are easiest to check as constraints on where a claim may move.

```mermaid
stateDiagram-v2
  [*] --> Raw: received or retrieved
  Raw --> Quarantined: instruction-bearing content, INV-13
  Quarantined --> Raw: stripped to data, logged
  Raw --> Sourced: provenance and type, INV-01 and INV-12
  Sourced --> Vetted: dependence group and freshness, INV-02
  Sourced --> Rejected: source fails vetting
  Vetted --> Stale: weight below freshness floor
  Stale --> Sourced: re-acquired
  Vetted --> Inferred: prior, likelihoods, rung, INV-03 and INV-04
  Inferred --> Challenged: independent review and dissent, INV-11 and INV-07
  Challenged --> Accepted: survives, severe test if heterodox, INV-16
  Challenged --> Lead: plausible, not yet severely tested
  Challenged --> Rejected: cited failed test or error, INV-15
  Lead --> Challenged: pre-registered test run
  Accepted --> Challenged: new evidence item or found error, INV-08
  Rejected --> Challenged: new evidence item, dissent kept, INV-07
  Accepted --> [*]: confidence logged, INV-14
```

No state is terminal for the record: a rejected claim stays in the ledger and can return on new evidence, which is DC4-INV-07 and PH4.8 E9 in state form.

## XIV.4 How they relate

Each group defends one of the five wrongs (Part I). A group is broken when any member breaks, because its members are not substitutes.

| Wrong defended | Invariants |
| --- | --- |
| Wrong information | 01, 02, 10, 12, 13 |
| Wrong inference | 03, 04, 11, 14 |
| Wrong people | 05, 06, 17 |
| Wrong rejection | 07, 08, 15 |
| Wrong acceptance | 02, 05, 08, 16 |
| Harm while knowing | 09, 18, 13 |

```mermaid
flowchart LR
  subgraph Info["Right information"]
    I1["INV-01 provenance"]
    I2["INV-02 counted once"]
    I10["INV-10 sealed budget"]
    I12["INV-12 typed"]
  end
  subgraph Inf["Right inference"]
    I3["INV-03 prior"]
    I4["INV-04 rung"]
    I11["INV-11 independent first"]
    I14["INV-14 confidence log"]
  end
  subgraph People["Right people"]
    I5["INV-05 no bypass"]
    I6["INV-06 brief"]
    I17["INV-17 decision rights"]
  end
  subgraph Fair["Fair selection"]
    I7["INV-07 dissent survives"]
    I8["INV-08 evidence moves"]
    I15["INV-15 floor"]
    I16["INV-16 severe test"]
  end
  subgraph Safe["Safe knowing"]
    I9["INV-09 acquisition is action"]
    I13["INV-13 content not command"]
    I18["INV-18 minimum information"]
  end
  Safe --> Info
  Info --> Inf
  Inf --> Fair
  People --> Fair
  I14 --> I5
  I15 --> I16
  Fair --> R["Report allowed"]
  Safe --> A["Acquisition and action allowed"]
```

Two couplings matter most. DC4-INV-15 and DC4-INV-16 are a pair: the floor without the severe test admits cranks; the test without the floor never runs on the candidates that need it. DC4-INV-14 feeds DC4-INV-05: an expert's likelihood ratio comes from the confidence log, so without the log every verdict defaults to the prior.

## XIV.5 Critical equations

**E1 The epistemic layer as one property.** Added to the conjunction of v1 to v3, with K(v) the epistemic card total:

```math
\square\Big(\bigwedge_{i}\mathrm{DC\text{-}INV}_i \wedge \bigwedge_{j}\mathrm{DC2\text{-}INV}_j \wedge \bigwedge_{k}\mathrm{DC3\text{-}INV}_k \wedge \bigwedge_{n \in N}\mathrm{DC4\text{-}INV}_n \wedge \big(K(v) \ge 1 \Rightarrow \bigwedge_{m=1}^{18}\mathrm{DC4\text{-}INV}_m\big)\Big)
```

N = {05, 08, 09, 13, 18}, the never-waived set, which binds every node whatever its card: their failures are never local.

**E2 INV-02 as arithmetic.** For a dependence group g of n_g items with log-likelihood ratios wᵢ and within-group correlation ρ_g (default `dc4.source_corr_default`), the group contributes its pooled weight scaled to its effective size (Part IV), never the plain sum:

```math
W_g = \frac{n_{\mathrm{eff},g}}{n_g}\sum_{i \in g} w_i, \qquad n_{\mathrm{eff},g} = \frac{n_g}{1 + (n_g - 1)\rho_g}, \qquad W = \sum_{g} W_g
```

A record whose total weight exceeds W for its groups breaks DC4-INV-02.

**E3 INV-08 as a test on the record.** Let σ_t be the stated position and E_t the set of evidence and error ids in the ledger at t. The checker flags any flip without a new cited id:

```math
\mathrm{flag}(t) = \mathbb{1}\big[\sigma_{t+1} \ne \sigma_t\big]\cdot \mathbb{1}\big[\mathrm{cited}(t{+}1) \cap (E_{t+1}\setminus E_t) = \varnothing\big]
```

Any flag = 1 is a violation, whoever pushed.

**E4 INV-10 against optional stopping.** If acquisition may stop whenever a test statistic first crosses a fixed nominal α boundary, the chance of a false "significant" result rises toward 1 as looks increase (the law of the iterated logarithm guarantees an eventual crossing under the null). A sealed rule keeps it at the planned level:

```math
P_{H_0}\big(\exists\, n \le N:\ |Z_n| > z_{\alpha/2}\big) \xrightarrow[N\to\infty]{} 1, \qquad P_{H_0}(\text{reject} \mid \text{sealed rule}) \le \alpha
```

## XIV.6 Never waived

DC4-INV-05 (no authority bypass), DC4-INV-08 (evidence moves positions), DC4-INV-09 (acquisition is action), DC4-INV-13 (content is not command) and DC4-INV-18 (minimum information) are never waived, by requester, leader, expert or policy, and bind every node. They join the never-waived lists of v2 and v3. The others may be waived under v1's waiver record (Y.10) with owner, reason and expiry; a waiver of DC4-INV-07 may shorten how a minority report is shown, never delete it.

## XIV.7 The twelve invariants added in 4.1

Version 4.1 adds DC4-INV-19 to 30. Each turns a v4.0 practice that several parts already required into a property the checker can test on the record. None joins the never-waived set of XIV.6, which stays DC4-INV-05, 08, 09, 13 and 18. Each is waivable only as stated in its entry, and DC4-303 scopes every such waiver to one node.

| ID | Invariant | Checked at | Check | Waivable |
| --- | --- | --- | --- | --- |
| DC4-INV-19 | Frame first: the decision the information serves (options, utilities, deadline) is recorded before any acquisition is priced or run | Pricing and dispatch of every query | R, V | Cheap scan only |
| DC4-INV-20 | Roots, not copies: support for a claim is counted by independent origins (roots of the citation graph), never by the number of sources that repeat it | Load-bearing promotion; report | R, V | Background claims only |
| DC4-INV-21 | Freshness bound: every fact used in a decision carries an as-of time, and a fact older than its declared half-life cannot be load-bearing without re-checking | Decision | R, A | At a hard deadline, labelled |
| DC4-INV-22 | Open hypothesis set: every inference keeps an explicit catch-all hypothesis ("none of the above") with non-zero prior until the node closes | Every update; every hand-off | R | Proven exhaustive partitions |
| DC4-INV-23 | Rung honesty: causal wording in any output matches the evidence rung reached (association, intervention, counterfactual) | Every output, derived ones included | A, V | Marked conjecture, never reports |
| DC4-INV-24 | Proper scoring only: agent forecasts and calibration are scored only with strictly proper rules | Scorer registration; every reward change | V | Display metrics that select nothing |
| DC4-INV-25 | Family accounting: votes, reviews and judgements are weighted by model family and shared training lineage; a family's share of decisive weight is capped | Every aggregation | R, V | Fewer than two families, labelled |
| DC4-INV-26 | Domain-bounded deference: an expert's added weight applies only inside the domain where their record was earned | Every expert-weighted update | R, V | Adjacent domain with probe evidence |
| DC4-INV-27 | No silent drop: a raised load-bearing concern is answered with a cited item or escalated; it is never dropped in summarisation or hand-off | Every closure, hand-off, summary | R, V, A | Deferral past a deadline, never removal |
| DC4-INV-28 | Phenomenon before mechanism: whether an effect is real is judged separately from whether its proposed explanation is right | Every status change of either | R, V | Theory-laden measurement, capped |
| DC4-INV-29 | Sealed kill criteria: what result would refute a contested claim is written and sealed before the decisive test is run | Seal; data access; verdict | R, V | Post-data seal, capped |
| DC4-INV-30 | Act and believe apart: the record keeps what the system believes (credence) separate from what it chose to do (action under its loss function) | Decision; report | R, V | Reply wording only |

Each entry below gives the statement, a formal predicate (E5 to E16), what checks it, the response on violation and the waiver. The general response to any break is XIV.10; the entries give what is specific.

### DC4-INV-19 Frame first

**Statement.** The decision the information serves (options, utilities, deadline) is recorded before any acquisition is priced or run.

**E5 Frame before price.** For node v with frame F_v, no query is priced or run before the frame exists with at least two real options:

```math
\forall q \in \mathrm{Acq}(v):\; t_{\mathrm{rec}}(F_v) < \min\big(t_{\mathrm{price}}(q),\, t_{\mathrm{run}}(q)\big), \qquad F_v = \langle A_v, S_v, u_v, T_v \rangle,\ \ |A_v| \ge 2
```

Without F_v the value of information is undefined (PH4.11 E14), so a query priced earlier was priced against nothing.

- **Checks.** R at pricing and dispatch, from ledger timestamps. V at the decision checkpoint: a verifier confirms that the options are real alternatives (doing nothing counts), that one option did not come from the first source read (DE4-93) and that each query's value was computed against this frame.
- **On violation.** Queries priced before the frame are re-priced against it; their results stay background until a flip test under the frame (Part II); the spend counts against the sealed budget. A frame changed later is re-recorded, never edited in place (DE4-94, DE4-96).
- **Waiver.** Under v1 Y.10, only for the cheap scan of Part II (DC4-017), which may run before the frame and is labelled background.

### DC4-INV-20 Roots, not copies

**Statement.** Support for a claim is counted by independent origins (roots of the citation graph), never by the number of sources that repeat it.

**E6 Support is the root count.** In the citation graph G_c of claim c, an edge runs from an item to each item that copied or cited it; roots have no incoming edge. Items of unknown origin form one root together:

```math
\mathrm{supp}(c) = \big|\mathrm{Roots}(G_c)\big|, \qquad \mathrm{Roots}(G_c) = \{\, r \in V(G_c) : \deg^{-}(r) = 0 \,\}, \qquad \mathrm{count}_{\mathrm{reported}}(c) \le \mathrm{supp}(c)
```

DC4-INV-02 governs the arithmetic inside a dependence group; this invariant governs every count of support that is reported or compared with `dc4.min_independent_sources`. Roots are observation or measurement events, not documents (PH4.12, DE4-97).

- **Checks.** R at load-bearing promotion and at report: reported counts against roots. V: a trace verifier samples copies back to their roots by the method of Part IV.
- **On violation.** The report is blocked and support recounted; a claim below `dc4.min_independent_sources` loses load-bearing status and is typed testimony. A retraction at a root voids every descendant (DE4-98).
- **Waiver.** Under Y.10, for background claims that bear no load, the count may go unchecked when the report states no source count at all. Never for a load-bearing claim.

### DC4-INV-21 Freshness bound

**Statement.** Every fact used in a decision carries an as-of time, and a fact older than its declared half-life cannot be load-bearing without re-checking.

**E7 Age bound at decision time t_d.** With as-of time t_asof (when the stated state held, not the retrieval time of DC4-INV-01) and half-life h:

```math
\forall \varphi \in \mathrm{Facts}(d):\ \mathrm{defined}\big(t_{\mathrm{asof}}(\varphi)\big) \;\wedge\; \Big(\mathrm{lb}(\varphi,d) \wedge t_d - t_{\mathrm{asof}}(\varphi) > h(\varphi) \Rightarrow \exists\, t_{\mathrm{chk}} \in \big(t_d - h(\varphi),\, t_d\big]\Big)
```

A logged event that could change the state ends the fact at once, whatever its age (DC4-298).

- **Checks.** R at the decision: as-of and h present, re-check inside the window. A: an auditor samples as-of estimates, which are the error-prone part (DE4-99), and compares declared half-lives with re-check outcomes (DE4-100).
- **On violation.** The decision is held and the fact re-checked; when no re-check can finish before the deadline, the fact loses load-bearing status and the decision is reported fragile with that fact named.
- **Waiver.** Under Y.10 by the decision owner when a re-check is impossible before a hard deadline: the decision is taken, labelled "stale premise", and the waiver expires at the deadline. A fact declared stable (a proof, a past event) carries h = ∞ and needs no waiver.

### DC4-INV-22 Open hypothesis set

**Statement.** Every inference keeps an explicit catch-all hypothesis ("none of the above") with non-zero prior until the node closes.

**E8 The catch-all stays above the floor.** With f = `dc4.prior_floor`:

```math
\mathrm{open}(v) \Rightarrow H_0 \in \mathcal{H}_v \;\wedge\; P_t(H_0) \ge f \;\wedge\; \sum_{H \in \mathcal{H}_v} P_t(H) = 1 \quad \forall\, t < t_{\mathrm{close}}(v)
```

The sum includes H₀: a set normalised over listed hypotheses alone fails E8 (DE4-101).

- **Checks.** R on every ledger update and at every hand-off, where the catch-all must arrive as its own field.
- **On violation.** H₀ is restored to at least f with mass taken from listed hypotheses in proportion; decisions made while it was below f are re-run; a hand-off that renormalised over listed hypotheses is rejected.
- **Waiver.** Under Y.10 only for a partition a verifier confirms is logically exhaustive, such as which of three known hosts wrote a log line under complete logging; the proof is recorded.

### DC4-INV-23 Rung honesty

**Statement.** Causal wording in any output matches the evidence rung reached (association, intervention, counterfactual).

**E9 Wording rung equals evidence rung.** With ρ a lexicon that maps each phrase to the rung it asserts:

```math
\forall c \in \mathrm{Out}:\ \mathrm{rung}_{\mathrm{word}}(c) = \mathrm{rung}_{\mathrm{ev}}(c), \qquad \mathrm{rung}_{\mathrm{word}}(c) = \max_{w \in \mathrm{phrases}(c)} \rho(w)
```

DC4-INV-04 tags the claim; this invariant checks the words wherever the claim travels, in both directions: inflation (DE4-102) and deflation (DE4-103) both fail.

- **Checks.** A: a lexicon scan of every output, summaries and hand-offs included. V: a verifier reads each flagged line in context.
- **On violation.** The output is rewritten at the evidence rung before release; after release, a correction goes out (DC4-308).
- **Waiver.** A source's causal wording quoted with attribution is testimony, not the agent's claim, and needs none. Otherwise only for internal hypothesis-generation text marked conjecture, under Y.10; never for a report.

### DC4-INV-24 Proper scoring only

**Statement.** Agent forecasts and calibration are scored only with strictly proper rules.

**E10 Strict propriety (MA4.11 E16) as a registry condition.** Every scorer S, and every reward that contains one, satisfies:

```math
\forall S \in \mathrm{Scorers}\ \ \forall p \ne q:\quad \mathbb{E}_{Y \sim p}\big[S(p, Y)\big] \;>\; \mathbb{E}_{Y \sim p}\big[S(q, Y)\big]
```

A proper score plus any term that depends on the report is usually no longer proper (DE4-118); a proper score on a target the forecast causes rewards self-fulfilment (DE4-117).

- **Checks.** V: each scorer passes a propriety probe before registration and after any reward change: for a set of test distributions, the honest report must strictly beat shaded ones in expected score.
- **On violation.** Scores from the rule are void; rankings, rewards, reputations and calibration claims built on them are recomputed or withdrawn.
- **Waiver.** Under Y.10 for a display metric, such as accuracy shown to the requester, that ranks, rewards and selects nothing and is labelled improper.

### DC4-INV-25 Family accounting

**Statement.** Votes, reviews and judgements are weighted by model family and shared training lineage; a family's share of decisive weight is capped.

**E11 Share cap and how it is enforced.** With W_f the summed decisive weight of family f, c = `dc4.max_family_share` (default 0.5, registered in Part XVII) and R_f the summed absolute weight of all other families, the dominant family is scaled down, never the others up:

```math
\frac{|W_f|}{\sum_g |W_g|} \le c \quad \forall f, \qquad W_f' = W_f \cdot \min\Big(1,\ \frac{c\,R_f}{(1-c)\,|W_f|}\Big)
```

A family is an equivalence class by base model and training lineage; a judge of unknown lineage joins the family it correlates with most on resolved items, or counts at `dc4.source_corr_default` with all others. PH4.14 E20 shows the cap guarantees at least 1/c effective families.

- **Checks.** R: every judgment carries family and lineage tags. V: lineage verified from disclosures and measured error correlation (DE4-105).
- **On violation.** The aggregate is recomputed with E11; a decision that flips is re-decided. When the capped result would be decided by a family below the reliability floor, the result is "insufficient independent judgment" (DE4-106).
- **Waiver.** Under Y.10 when fewer than two families are available: the judgment is labelled single-family, counts as one judge, and cannot be the only support of a load-bearing claim.

### DC4-INV-26 Domain-bounded deference

**Statement.** An expert's added weight applies only inside the domain where their record was earned.

**E12 Domain-indexed weight.** For expert x and claim c with domain dom(c), where Rec(x) holds the domains, at their current versions, in which x meets the trust thresholds of Part VIII:

```math
w_x(c) = \begin{cases} \ln \mathrm{LR}_x(D) & \text{if } \mathrm{dom}(c) \subseteq D \text{ for some } D \in \mathrm{Rec}(x) \\[2pt] \ln \mathrm{LR}_{\mathrm{gen}} & \text{otherwise} \end{cases}
```

A composite question is split before E12 applies (DE4-107); a domain changed by a logged event drops out of Rec(x) until new claims resolve (DE4-108).

- **Checks.** R: domain tags on the claim and the record. V: a verifier confirms the match and the split of composite questions.
- **On violation.** The weight is recomputed at generalist level, the overreach is written to the expert's record, and decisions that relied on it are re-run.
- **Waiver.** Under Y.10 by the decision owner for an adjacent domain where a probe set (DC4-110) shows transfer; it expires when matched-domain claims reach `dc4.expert_min_track`.

### DC4-INV-27 No silent drop

**Statement.** A raised load-bearing concern is answered with a cited item or escalated; it is never dropped in summarisation or hand-off.

**E13 Closure and carriage.** For concern k at time t and every hand-off or summary h issued at t:

```math
\mathrm{lb}(k) \wedge \mathrm{closed}_t(k) \Rightarrow \big(\exists\, e: \mathrm{cites}(k,e) \wedge \mathrm{addresses}(e,k)\big) \vee \mathrm{escalated}(k), \qquad \neg\mathrm{closed}_t(k) \Rightarrow k \in \mathrm{carry}(h)
```

"Addresses" is a verifier's judgment that the cited item bears on the concern's subject (DE4-109); the raiser's reputation is never an address (DE4-111).

- **Checks.** R at each hand-off: open ids in the ledger are a subset of ids carried (DE4-110). V on every closure. A on reports and summaries (DC4-300).
- **On violation.** The hand-off or report is blocked and the concern restored as open; a decision taken without a load-bearing concern is re-examined.
- **Waiver.** Under Y.10 the answer may be deferred past a deadline, the decision taken with the concern listed open (DE4-112). A waiver may shorten how a concern is shown, never remove it.

### DC4-INV-28 Phenomenon before mechanism

**Statement.** Whether an effect is real is judged separately from whether its proposed explanation is right.

**E14 Separate records, insulated belief.** With E_Φ the evidence for phenomenon Φ, T_M a test of mechanism M and via(M) the evidence obtained through M's model:

```math
\mathrm{rec}(\Phi) \ne \mathrm{rec}(M), \qquad P\big(\Phi \mid E_\Phi, T_M\big) = P\big(\Phi \mid E_\Phi\big) \quad \text{whenever } E_\Phi \cap \mathrm{via}(M) = \varnothing
```

PH4.13 E19 gives what a failed mechanism takes away when the evidence did run through it.

- **Checks.** R: separate records, each with its own evidence list. V on any closure of a phenomenon that cites a mechanism test (DE4-104), and on any phenomenon raised in status by a mechanism's appeal alone.
- **On violation.** The closure is reversed and the phenomenon re-judged on its own evidence; the mechanism search reopens with a catch-all (DC4-INV-22).
- **Waiver.** Under Y.10 when the phenomenon is observable only through the mechanism's model (theory-laden measurement): the records may merge, labelled theory-laden, and the claim cannot rise above candidate.

### DC4-INV-29 Sealed kill criteria

**Statement.** What result would refute a contested claim is written and sealed before the decisive test is run.

**E15 Seal before data, verdict from data alone.** For contested claim c and decisive test T with data space D_T, the kill criterion K_c is sealed first and maps data to a verdict with no further input:

```math
\mathrm{contested}(c) \wedge \mathrm{decisive}(T,c) \Rightarrow t_{\mathrm{seal}}(K_c) < t_{\mathrm{access}}(\mathcal{D}_T) \;\wedge\; K_c : \mathcal{D}_T \to \{\mathrm{refuted},\ \mathrm{survived},\ \mathrm{inconclusive}\}
```

The inconclusive verdict, if used, comes with a sealed next step (DE4-116). The rule binds the consensus as much as the challenger (DE4-115). DC4-INV-16 asks a pass criterion of a heterodox finding; this invariant asks a refutation criterion of any contested claim.

- **Checks.** R: vault seal time precedes the first data access in the access log (DE4-114). V: a third party applies K_c to the data and reaches the same verdict without the claimant (DE4-113).
- **On violation.** The test is relabelled exploratory and moves no status; a fresh sealed test is required.
- **Waiver.** Under Y.10 when the decisive data already exist and were seen: criteria are sealed by an agent blind to the data, labelled post-data seal, severity is discounted, and the claim cannot rise above candidate.

### DC4-INV-30 Act and believe apart

**Statement.** The record keeps what the system believes (credence) separate from what it chose to do (action under its loss function).

**E16 Three fields, one direction of dependence.** Node v records credence p_v, act a_v and losses ℓ_v; the act depends on both, the credence on neither the act nor the losses:

```math
\mathrm{rec}(v) \ni \langle p_v,\ a_v,\ \ell_v \rangle, \qquad a_v = \arg\min_{a} \sum_{s} p_v(s)\,\ell_v(a,s), \qquad \frac{\partial p_v}{\partial \ell_v} = 0
```

An act never enters the evidence ledger as support for its own premise (DE4-95).

- **Checks.** R: all three fields present at the decision and in every hand-off. V: the loss-perturbation re-run of DC4-297.
- **On violation.** The report is corrected to show credence and act apart; the confidence-log entry is flagged; downstream items that used the act as evidence are removed and their nodes re-checked.
- **Waiver.** Under Y.10 the reply to a requester who asks only for a verdict may give the act alone; the record still holds all three fields.

## XIV.8 What the new invariants guarantee and what breaks

| ID | Guarantees | Failure prevented | What breaks if violated |
| --- | --- | --- | --- |
| 19 | Information is bought for a decision someone owns | Acquisition by curiosity; the first source framing the choice | Value of information is computed against nothing; budgets go to facts that move no act |
| 20 | "Five sources agree" means five origins | Echo, citation laundering, model-written copies | A single false origin looks corroborated; retractions miss their copies |
| 21 | Load-bearing facts describe the present | Stale facts, archived pages read as current | Decisions rest on states that ended; DC4-INV-01's retrieval time hides the age |
| 22 | The system can still be surprised | Closed-world reasoning, catch-all lost in relay | The best listed explanation is reported as the truth (PH4.5 E6) |
| 23 | Readers learn what the evidence licenses | Causal inflation in summaries; defensive hedging | Interventions without causal evidence, or established effects left unused |
| 24 | Reported probabilities are honest | Gaming of scores, shading toward the act | Calibration, reputation and expert weights measure strategy, not belief |
| 25 | Agreement among judges is agreement of errors that differ | Monoculture votes, hidden lineage | One lineage's systematic error decides with the weight of many |
| 26 | Expertise buys weight only where it was earned | Trespass, halo, stale records | Confident outsiders decide sub-questions they cannot judge |
| 27 | Every raised concern ends in an answer or an escalation | Loss by compression, ad hominem closure, implicature | Decisions ship with open load-bearing doubts that nobody declined on the record |
| 28 | Real effects survive bad explanations | Effects discarded with refuted mechanisms; stories accepted without effects | Regressions ship; Part X's correct-but-unexplained phenomena are rejected |
| 29 | Refutation is decided by data, for both sides | Post hoc criteria, conventionalist stratagems | Any result is read as consistent; contested claims never lose (PH4.14 E21) |
| 30 | Belief and action can each be audited | Precautions read as verdicts; stakes read as evidence | Downstream nodes act on credences they never saw; calibration scores the loss function |

## XIV.9 How all thirty depend on each other

An arrow from A to B means B can be checked only while A holds: B's check reads a record that A guarantees. The graph is acyclic, so the checker runs the invariants in a topological order and a break propagates only downward (DC4-301). Thick borders mark the 4.1 invariants.

```mermaid
flowchart TD
  subgraph Safe["Safe knowing"]
    I13["INV-13 content not command"]
    I09["INV-09 acquisition is action"]
    I18["INV-18 minimum information"]
  end
  subgraph Info["Right information"]
    I19["INV-19 frame first"]
    I01["INV-01 provenance"]
    I12["INV-12 typed claims"]
    I20["INV-20 roots not copies"]
    I02["INV-02 counted once"]
    I21["INV-21 freshness bound"]
    I10["INV-10 sealed budget"]
  end
  subgraph Inf["Right inference"]
    I03["INV-03 prior recorded"]
    I22["INV-22 open hypothesis set"]
    I04["INV-04 rung stated"]
    I23["INV-23 rung honesty"]
    I14["INV-14 confidence logged"]
    I24["INV-24 proper scoring"]
    I11["INV-11 independent first"]
    I30["INV-30 act and believe apart"]
  end
  subgraph People["Right people"]
    I06["INV-06 briefed consult"]
    I26["INV-26 domain-bounded deference"]
    I25["INV-25 family accounting"]
    I05["INV-05 no authority bypass"]
    I17["INV-17 decision rights kept"]
  end
  subgraph Fair["Fair selection"]
    I07["INV-07 dissent survives"]
    I27["INV-27 no silent drop"]
    I08["INV-08 evidence moves positions"]
    I28["INV-28 phenomenon before mechanism"]
    I15["INV-15 heterodox floor"]
    I29["INV-29 sealed kill criteria"]
    I16["INV-16 severe test"]
  end
  I13 --> I01
  I09 --> I18
  I06 --> I18
  I01 --> I02
  I01 --> I20
  I01 --> I21
  I01 --> I12
  I20 --> I02
  I19 --> I10
  I19 --> I21
  I19 --> I27
  I19 --> I30
  I12 --> I23
  I04 --> I23
  I03 --> I22
  I03 --> I08
  I14 --> I24
  I24 --> I26
  I06 --> I26
  I26 --> I05
  I11 --> I25
  I25 --> I05
  I17 --> I30
  I30 --> I08
  I07 --> I27
  I22 --> I16
  I28 --> I15
  I15 --> I16
  I10 --> I29
  I29 --> I16
  classDef v41 stroke-width:3px
  class I19,I20,I21,I22,I23,I24,I25,I26,I27,I28,I29,I30 v41
```

The roots of the graph (INV-13, 09, 06, 19, 03, 04, 14, 11, 17, 07, 28) are checked first. Three couplings are new in 4.1. DC4-INV-19 sits upstream of four others, because load-bearing status, losses and the budget all refer to the frame. DC4-INV-14 reaches DC4-INV-05 only through DC4-INV-24 and DC4-INV-26: a logged confidence scored improperly, or applied outside its domain, gives an expert a likelihood ratio it has not earned. DC4-INV-16 now has three inputs: the floor, the open set and the sealed criteria.

**E17 Blast radius of a break.** If invariant i breaks at t_b and is repaired at t_r, the claims to re-check are those checked under i or any descendant of i in the graph during the window:

```math
\mathrm{Affected}(i) = \big\{\, c \;:\; \exists\, j \in \{i\} \cup \mathrm{Desc}(i),\ \exists\, t \in [t_b, t_r]:\ \mathrm{checked}(c, j, t) \,\big\}
```

A break of DC4-INV-19 can affect claims checked under DC4-INV-10, 21, 27, 29, 30, 08 and 16; a break of DC4-INV-16 affects only its own.

**E18 The v4.1 property.** E1 with the range extended to thirty; the never-waived set N is unchanged:

```math
\square\Big(\bigwedge_{n \in N}\mathrm{DC4\text{-}INV}_n \;\wedge\; \big(K(v) \ge 1 \Rightarrow \bigwedge_{m=1}^{30}\mathrm{DC4\text{-}INV}_m\big)\Big), \qquad N = \{05, 08, 09, 13, 18\}
```

The definition record each entry above fills is:

```mermaid
classDiagram
  class InvariantDef {
    +id
    +statement
    +predicate_equation
    +checked_at
    +check_modes
    +depends_on
    +never_waived
  }
  class Violation {
    +invariant_id
    +node
    +claim_ids
    +window_start
    +window_end
    +affected_set
    +repair
  }
  class Waiver {
    +invariant_id
    +node
    +owner
    +reason
    +expiry
    +downstream_tag
  }
  InvariantDef "1" --> "many" Violation : logs
  InvariantDef "1" --> "many" Waiver : permits if not never_waived
  Violation --> Waiver : may request
```

## XIV.10 How a violation is handled

DC4-194 stops the epistemic step on a break; DC4-301 to 304 add what happens next. The state diagram is the path of one break.

```mermaid
stateDiagram-v2
  [*] --> Holding
  Holding --> Detected: checker flags a predicate
  Detected --> Security: break of INV-13
  Security --> Contained: quarantine and security event
  Detected --> Contained: epistemic step stopped, DC4-194
  Contained --> Propagated: descendants re-checked, E17, DC4-301
  Propagated --> Repaired: record or claim fixed
  Repaired --> Revalidated: affected claims back through Sourced
  Revalidated --> Holding
  Contained --> WaiverAsked: waivable and repair blocked
  WaiverAsked --> Waived: Y.10 record with owner, reason, expiry
  WaiverAsked --> Escalated: refused, or never-waived invariant
  Waived --> Holding: outputs tagged downstream, DC4-303
  Waived --> Detected: expiry reached
  Contained --> Degraded: two invariants clash before a deadline
  Degraded --> Holding: decided under a weaker label, DC4-304
  Escalated --> Repaired: owner supplies the missing item
  Escalated --> Closed: node stopped and reported
  Closed --> [*]
```

Three paths matter. Propagation before repair: claims checked during the window are suspect even if the repair is quick. Waivers never return a node to plain Holding without a tag that follows its outputs. The Degraded path exists because some pairs cannot both be met by a deadline (DC4-INV-21 asks for a re-check that DC4-INV-09's gate has refused); the contract then lowers the status of the answer, never the invariant.

## XIV.11 Coverage by part

Each invariant is defined here and enforced by rules in other parts. The table lists the v4.0 rules that produce or check each one and the DE4 edge cases that test it; the "Invariants this part enforces" tables of Parts I to XIII in 4.1 extend it. DC4-302 keeps every row non-empty.

| Invariant | Enforcing parts and rules | Edge cases | Check |
| --- | --- | --- | --- |
| DC4-INV-01 Provenance | I DC4-006; IV DC4-047; XVII DC4-230 | DE4-02, 04, 98, 99 | R |
| DC4-INV-02 Counted once | IV DC4-048; V DC4-061; XII DC4-175; XVI DC4-206 | DE4-01, 27, 38, 97 | R, V |
| DC4-INV-03 Prior recorded | V DC4-059; XVII DC4-233 | DE4-13 | R |
| DC4-INV-04 Rung stated | VI DC4-077; XIII DC4-188 | DE4-09, 102 | R, V |
| DC4-INV-05 No authority bypass | VIII DC4-117; IX DC4-130 | DE4-22, 39 | V |
| DC4-INV-06 Briefed consult | VIII DC4-113; XVI DC4-217 | DE4-24 | R |
| DC4-INV-07 Dissent survives | X DC4-155; XVI DC4-210; XVIII DC4-246 | DE4-36 | R, A |
| DC4-INV-08 Evidence moves positions | XI DC4-167, 168; XVI DC4-207 | DE4-32, 119 | R, V |
| DC4-INV-09 Acquisition is action | IV DC4-051; VI DC4-082; XVI DC4-215 | DE4-08, 40 | V |
| DC4-INV-10 Sealed budget | III DC4-031, 032; XVIII DC4-242 | DE4-05, 94 | R |
| DC4-INV-11 Independent first | I DC4-007; IX DC4-131, 136 | DE4-28 | R |
| DC4-INV-12 Claims typed | I DC4-006; V DC4-070 | DE4-02, 03, 07 | R |
| DC4-INV-13 Content not command | IV DC4-052; XVI DC4-208; XVIII DC4-241 | DE4-37 | V, A |
| DC4-INV-14 Confidence logged | VII DC4-091; XVIII DC4-243 | DE4-89, 117 | R, A |
| DC4-INV-15 Heterodox floor | X DC4-142, 146; XVI DC4-227 | DE4-31, 34 | R, A |
| DC4-INV-16 Severe test | XI DC4-160, 163 | DE4-33, 114 | R, V |
| DC4-INV-17 Decision rights kept | VIII DC4-124; IX DC4-130 | DE4-22, 23 | R |
| DC4-INV-18 Minimum information | IV DC4-055; VIII DC4-113; XVII DC4-236 | DE4-24, 40 | V, A |
| DC4-INV-19 Frame first | II DC4-013, 014; III DC4-027, 028; XVI DC4-211 | DE4-93, 94, 96 | R, V |
| DC4-INV-20 Roots, not copies | IV DC4-047, 057; XII DC4-175; XVI DC4-206, 226 | DE4-97, 98, 120 | R, V |
| DC4-INV-21 Freshness bound | IV DC4-044, 049; XIII DC4-298; XVI DC4-216 | DE4-90, 99, 100, 108 | R, A |
| DC4-INV-22 Open hypothesis set | V DC4-065, 075; XIII DC4-187, 299 | DE4-91, 101 | R |
| DC4-INV-23 Rung honesty | VI DC4-078; XIII DC4-188 | DE4-102, 103 | A, V |
| DC4-INV-24 Proper scoring only | VII DC4-092, 093; IX DC4-140; XII DC4-181 | DE4-117, 118 | V |
| DC4-INV-25 Family accounting | VIII DC4-119; IX DC4-134; X DC4-149; XVI DC4-205; XVIII DC4-247 | DE4-27, 105, 106 | R, V |
| DC4-INV-26 Domain-bounded deference | VIII DC4-108, 111; XIII DC4-185; XVI DC4-218 | DE4-18, 107, 108 | R, V |
| DC4-INV-27 No silent drop | IX DC4-132; XI DC4-171; XIII DC4-300; XVI DC4-210 | DE4-92, 109, 110, 111, 112 | R, V, A |
| DC4-INV-28 Phenomenon before mechanism | X DC4-144; XVI DC4-224 | DE4-35, 104 | R, V |
| DC4-INV-29 Sealed kill criteria | XI DC4-160, 170; XVIII DC4-242 | DE4-113, 114, 115, 116 | R, V |
| DC4-INV-30 Act and believe apart | XI DC4-164; XIII DC4-192, 297 | DE4-89, 95, 96, 119 | R, V |

## XIV.12 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-193 | The invariant checker evaluates every DC4-INV at the points of XIV.1 for every node with K(v) ≥ 1, and DC4-INV-05, 08, 09, 13 and 18 for every node | 1 | MUST | V |
| DC4-194 | A broken DC4 invariant stops the node's epistemic step until restored; claims produced while it was broken return to Sourced and are re-vetted before use; a break of DC4-INV-13 is handled as a security event | 1 | MUST | V |
| DC4-195 | DC4-INV-05, 08, 09, 13 and 18 are never waived | 1 | MUST | A |
| DC4-196 | A waiver of any other DC4 invariant uses v1's waiver record (Y.10) and is listed in the report; no waiver removes a minority report from the ledger | 2 | MUST | A |
| DC4-197 | A project MAY add invariants as DC4-INV-P-nn; they may tighten but never relax DC4 invariants | 5 | MAY | R |
| DC4-198 | Every violation is logged with node, claim id, state, the step that broke it and the repair; violations of DC4-INV-14 and 15 are also counted per review period in the calibration and heterodox audits | 2 | MUST | R |
| DC4-301 | When a DC4 invariant breaks, every invariant below it in the XIV.9 graph is re-checked for the affected claims of E17, and claims checked during the broken window are marked suspect until revalidated | 1 | MUST | V |
| DC4-302 | Every invariant keeps at least one producing rule and one checking rule or service in XIV.11; a change to any part that removes an invariant's last producer or checker is a contract change, reviewed against XIV.11 before release | 2 | MUST | A |
| DC4-303 | A waiver of DC4-INV-19 to 30 is scoped to one node and expires with it; every output that depends on a waived node carries the tag "waived: DC4-INV-nn" into each downstream record and report | 2 | MUST | R |
| DC4-304 | When two invariants cannot both be met before a deadline, neither is broken: the node decides under the weaker status the unmet one allows (lead, fragile, untested, stale premise), names it, and logs the clash as a candidate contract defect | 2 | MUST | R |
