# DC4 Contract · Part XVII · YAML specs and pseudocode

Contract version 4.1.0 · 2026-12-18

**Every node with K(v) ≥ 1 is described by eleven records and run by one epistemic loop; the records make each fact, inference, consult and dissent auditable after the fact, and the functions' postconditions are what any implementation must keep.** Records extend v1 Y.1 to Y.10, v2 Part XII and v3 XV; functions extend v1 PC and v3 XV.8. Rules DC4-229 to DC4-236, and DC4-313 to DC4-316 added in 4.1.

## XVII.0 How the records link

```mermaid
flowchart LR
  PC["v1 problem card"] --> EC["epistemic_card"]
  EC --> IR["information_requirement, many"]
  IR --> SR["source_record"]
  SR --> EV["evidence_item"]
  EV --> INF["inference_record"]
  INF --> CC["causal_claim"]
  EC --> CB["consult_brief"]
  XR["expert_record"] --> CB
  CB --> CR["consult_result"]
  CR --> EV
  INF --> DR["dissent_record"]
  EC --> ST["stuck_report"]
  INF --> RE["v1 result envelope"]
  DR --> RE
```

Every record carries `id`, `node`, `version`, `written_at` and `sensitivity` (public, internal, personal, restricted); these common fields are omitted below. Times are UTC.

## XVII.1 Epistemic card

```yaml
epistemic_card:
  node: "N-ROOT"
  indicators: {K1_information_gap: 1, K2_expertise_gap: 1, K3_contested: 1, K4_inference_heavy: 1, K5_degraded: 0}
  K: 4                          # sum; layer on when K >= 1 (DC4-003)
  decision_served: "approve or reject migration of billing to region B by 2027-01-15"
  decision_confirmed_by: requester   # or "assumed" (DC4-211)
  decision_models: {working: "DM-1 approve or reject", challenger: "DM-2 adds staged migration"}   # DC4-209
  budget: {total: "40 agent-hours", info_share_cap: 0.4, consult_share_cap: 0.2, decision_reserve: 0.2}
  stop_rule: "best remaining VOI below dc4.voi_margin x cost, and decision robust across residual"
  sealed_at: "2026-12-18T09:00:00Z"   # INV-10
  dissent_open: ["DS-3"]
```

## XVII.2 Information requirement

```yaml
information_requirement:
  id: "IRQ-7"
  fact: "peak write latency between region A and region B"
  why: "decides whether synchronous replication meets the 50 ms objective"
  moves_decision: {flip_test: true, posterior_shift: 0.34}   # >= dc4.load_bearing_delta, load-bearing
  holders: ["network team", "last quarter's probe logs", "vendor status page"]
  freshness_needed: "7 days"
  identifiable: true            # obtainable data can settle it (Part II)
  voi: {DM-1: 6.0, DM-2: 9.5, cost: 1.5, unit: "agent-hours"}
  status: acquiring             # open | acquiring | satisfied | unobtainable | dropped
```

## XVII.3 Source record

```yaml
source_record:
  id: "SRC-12"
  kind: document                # person | document | data | instrument | experiment | requester | agent | model_memory
  locator: "internal wiki page, network runbook"
  retrieved_at: "2026-12-18T09:40:00Z"     # model_memory: training cut-off (DC4-216)
  path: ["wiki", "search agent G2"]         # INV-01
  origin: "ORG-4 network team measurement, 2026-11"
  origin_kind: human_measured   # human_measured | human_reported | model_generated | unknown
  dependence_group: "DG-2"      # all sources sharing ORG-4 (DC4-206)
  reach_class: internal_read    # internal_read | public_read | contacts_person | probes_system | spends_money | observable
  injection_scan: {flagged: false, scanner: "quarantine v3"}   # DC4-208
  citation_resolved: true       # DC4-223
  grade: B                      # v1 X.3
  half_life: "30 days"
```

## XVII.4 Evidence item

```yaml
evidence_item:
  id: "EV-31"
  claim: "p99 cross-region write latency was 38 ms over 30 days"
  type: observed                # observed | inferred | testimony | assumed (INV-12)
  sources: ["SRC-12", "SRC-15"]
  dependence_group: "DG-2"
  bears_on: {hypothesis: "H1 sync replication meets objective", log10_lr: 0.6}
  freshness_weight: 0.84        # exp(-ln2 x age / half-life)
  supports_opposition: false    # never true as support (DC4-225)
```

## XVII.5 Inference record

```yaml
inference_record:
  id: "INF-9"
  hypotheses: ["H1 meets objective", "H2 fails at peak", "H_catch_all"]
  prior: {H1: 0.5, H2: 0.45, H_catch_all: 0.05}
  prior_source: "reference class: 6 earlier region pairs"
  evidence:
    - {id: "EV-31", group: "DG-2", log10_lr: {H1: 0.6, H2: -0.6}}
    - {id: "EV-33", group: "DG-2", log10_lr: {H1: 0.3, H2: -0.3}}
    - {id: "EV-40", group: "DG-5", log10_lr: {H1: -0.2, H2: 0.2}}
  group_correction: {DG-2: {m: 2, rho: 0.5, n_eff: 1.33}}   # INV-02
  posterior: {H1: 0.85, H2: 0.12, H_catch_all: 0.03}   # worked with freshness weights set to 1 for brevity
  floor_applied: 0.001          # dc4.prior_floor
  chain_length: 2               # <= dc4.max_inference_chain
  rung: null                    # set when causal (see XVII.6)
  sensitivity: {prior_H1_range: [0.3, 0.7], posterior_H1_range: [0.70, 0.93], decision_stable: true}
  append_only: true             # DC4-233
```

## XVII.6 Causal claim

```yaml
causal_claim:
  id: "CC-2"
  claim: "enabling compression raised write latency"
  rung: 2                       # 1 association | 2 intervention | 3 counterfactual (INV-04)
  design: "A/B on 10% of writers, randomised, approved under v1 gate G-14"
  assumptions: ["no interference between writer groups", "stable traffic mix"]
  estimate: {effect_ms: 4.1, interval: [2.9, 5.3]}
  transport: "valid for region pair A-B only"
  performative: false           # DC4-219
```

## XVII.7 Expert record

```yaml
expert_record:
  id: "XP-4"
  kind: agent                   # agent | human
  family: "model family F2, version pinned"   # DC4-205
  domains:
    - {domain: "distributed databases", alpha: 19, beta: 4, resolved: 21, mean: 0.83}
    - {domain: "network security", alpha: 1, beta: 1, resolved: 0, mean: 0.5}   # dc4.expert_prior
  mechanism_credit: {confirmed: 15, verdict_only: 3}   # DC4-224
  interests: []                 # builder, payer, beneficiary (DC4-220)
  calibration: {n: 21, ece: null}   # null until n >= dc4.min_calibration_n
```

## XVII.8 Consult brief

```yaml
consult_brief:
  id: "CB-3"
  to: "XP-4"
  question: "Does synchronous replication between A and B keep p99 writes under 50 ms at peak?"
  decision_served: "approve or reject migration by 2027-01-15"
  terms: {p99: "99th percentile over 1-minute windows", latency: "client-observed, ms"}   # DC4-217
  tried: ["30-day latency logs", "vendor figures"]
  evidence_ids: ["EV-31", "EV-33", "EV-40"]
  constraints: ["no load test on production"]
  would_change_decision: "p99 above 50 ms at peak with probability over 0.3"
  deadline: "2026-12-19T12:00:00Z"
  context_minimised: true       # INV-06, INV-18
  budget: "3 agent-hours"       # within dc4.consult_budget_share
```

## XVII.9 Consult result

```yaml
consult_result:
  id: "CR-3"
  brief: "CB-3"
  restated_question: "Will client-observed p99 write latency stay under 50 ms in peak windows?"
  restatement_confirmed: true   # DC4-217
  answer: "likely yes, unless compression is enabled"
  confidence: 0.75
  checkable_part: {kind: prediction, text: "p99 rises by 3 to 6 ms with compression on"}   # DC4-221
  reasoning: "quorum write path adds one round trip; measured RTT 31 ms"
  would_change_mind: "RTT above 40 ms in any peak window"
  entered_as: {evidence_id: "EV-44", log10_lr: 0.5}   # evidence, not override (INV-05)
```

## XVII.10 Dissent record

```yaml
dissent_record:
  id: "DS-3"
  holder: "generalist G3"
  claim: "the latency logs exclude batch writers, so p99 is understated"
  status: open                  # open | lead | candidate | finding | resolved_for | resolved_against
  screen: {testable: true, explains_old_evidence: true, mechanism: true, passed: true}
  floor_cluster: "internal"     # DC4-227
  test: {preregistered_at: "2026-12-18T11:00:00Z", design: "replay batch traffic in staging", severity: null}
  resolution: null              # closes only by citing an evidence id or found error
```

## XVII.11 Stuck report

```yaml
stuck_report:
  node: "N-ROOT"
  rounds_flat: 3                # >= dc4.stuck_window
  progress: [0.01, 0.0, 0.015]  # each < dc4.stuck_progress_eps
  kind: expertise_stuck         # information | inference | expertise | authority | coordination | oscillation | deadlock
  evidence_for_kind: "all agents below 0.6 confidence, no consult on record, plans repeat"
  remedy: "consult via broker, CB-3"
  escalation_level: 2           # Part IX ladder; 5 = human requester
```

## XVII.12 The dc4 registry

Defaults from the plan; the last four are added by this part for Part XVI. Each check runs at load and a failure stops K(v) ≥ 1 nodes (DC4-231).

| Parameter | Default | Range | Load-time check |
| --- | --- | --- | --- |
| `dc4.voi_margin` | 1.0 | 1.0 to 3.0 | value ≥ 1, so no acquisition is planned at an expected loss |
| `dc4.max_info_share` | 0.4 | 0.1 to 0.7 | max_info_share + consult_budget_share + deadline_reserve ≤ 1 |
| `dc4.min_independent_sources` | 2 | 1 to 5, integer | integer; value 1 allowed only with a v1 waiver for the domain |
| `dc4.source_corr_default` | 0.5 | 0.2 to 0.9 | 0 < value < 1 and value > min_crowd_independence, so unknown sources never pass as a crowd by default |
| `dc4.freshness_halflife` | 30 days | 1 day to 5 years | > 0; every domain-map override > 0 and names its domain |
| `dc4.load_bearing_delta` | 0.1 | 0.02 to 0.3 | value > stuck_progress_eps |
| `dc4.prior_floor` | 0.001 | 1e-6 to 0.01 | ln((1 − f)/f) > ln(s/(1 − s)) with s = severity_min, so the floor leaves room to reach the finding threshold |
| `dc4.max_inference_chain` | 5 | 2 to 10, integer | integer ≥ 2 |
| `dc4.min_calibration_n` | 30 | 20 to 500 | min_calibration_n × max_ece ≥ 1 |
| `dc4.max_ece` | 0.05 | 0.01 to 0.15 | see min_calibration_n |
| `dc4.stuck_window` | 3 rounds | 2 to 10, integer | stuck_window × stuck_progress_eps ≤ load_bearing_delta |
| `dc4.stuck_progress_eps` | 0.02 | 0.005 to 0.1 | 0 < value < load_bearing_delta |
| `dc4.expert_prior` | Beta(1, 1) | α, β in 0.5 to 5 | prior mean < expert_min_reliability, and (α + n)/(α + β + n) ≥ expert_min_reliability for n = expert_min_track |
| `dc4.expert_min_track` | 10 | 5 to 100, integer | see expert_prior |
| `dc4.expert_min_reliability` | 0.7 | 0.55 to 0.95 | value > 0.5 |
| `dc4.consult_budget_share` | 0.2 | 0.05 to 0.4 | see max_info_share |
| `dc4.heterodox_floor` | 0.1 | 0.02 to 0.3 | value × evaluation capacity ≥ 1 candidate per review |
| `dc4.extremize_a` | 1.0 | 1.0 to 2.5 | value > 1 needs a validation record on ≥ min_calibration_n resolved questions (DC4-234) |
| `dc4.min_crowd_independence` | 0.3 | 0.1 to 0.8 | value < source_corr_default |
| `dc4.sycophancy_flip_guard` | true | fixed | must be true (INV-08 is never waived) |
| `dc4.causal_rung_required` | true | fixed | must be true (INV-04) |
| `dc4.severity_min` | 0.95 | 0.9 to 0.999 | see prior_floor |
| `dc4.judge_family_max_share` | 0.5 | 0.2 to 0.67 | if every available judge shares a family, the panel is labelled single-family and counts as one vote |
| `dc4.dissent_quota_per_source` | 0.25 | 0.05 to 0.5 | value ≤ 0.5, so at least two clusters share the floor |
| `dc4.deadline_reserve` | 0.2 | 0.05 to 0.4 | see max_info_share |
| `dc4.citation_check_share` | 1.0 | 1.0 for load-bearing, 0.2 to 1.0 otherwise | 1.0 for every citation behind a load-bearing fact (DC4-223) |

**E1 Calibration sample floor.** the check min_calibration_n × max_ece ≥ 1 is a weak floor; a bin frequency near 0.5 has standard error 0.5/√n, so verifying a bin within max_ece needs about:

```math
n_{\mathrm{bin}} \ \ge\ \frac{1}{4\,\mathrm{ECE}_{\max}^{2}} = 100 \quad \text{at } \mathrm{ECE}_{\max} = 0.05
```

With the default 30 the tracker may report "no evidence of miscalibration", never "calibrated within 0.05".

**E2 Seal order.** the budget, stop rule and pre-registered tests precede what they govern:

```math
t_{\mathrm{seal}}(\text{budget, stop}) < \min_{a \in \mathrm{Acq}} t_{\mathrm{start}}(a), \qquad t_{\mathrm{seal}}(\text{test}) < t_{\mathrm{start}}(\text{test run})
```

**E3 Grouped update.** the implemented update pools each dependence group g of m_g items at correlation ρ_g by scaling its summed weight to n_eff (MA4.3 derives it; this is the form the code uses), then clips to the Cromwell floor f. In odds form for two hypotheses (the code applies the same weights to each hypothesis's log likelihood and normalises):

```math
\log_{10} O_{\mathrm{post}} = \log_{10} O_{\mathrm{prior}} + \sum_{g} \frac{n_{\mathrm{eff},g}}{m_g} \sum_{i \in g} w_i \log_{10} \mathrm{LR}_i, \quad n_{\mathrm{eff},g} = \frac{m_g}{1 + (m_g - 1)\rho_g}
```

where w_i is the freshness weight.

## XVII.13 Pseudocode

Reference semantics: an implementation may differ in form but keeps each postcondition (DC4-235). Earlier functions are written `v1.name`, `v2.name`, `v3.name`.

**The epistemic loop.**

```python
def epistemic_loop(node, reg, ledger):
    card = assess_epistemic(node, reg)                                  # K1..K5
    if card.K == 0:
        return v3.run_or_v1_solve(node)
    ledger.seal(card.budget, card.stop_rule, card.decision_reserve)     # INV-10, E2
    confirm_decision_served(node, card)                                 # DC4-211
    while True:
        acquire_by_voi(node, card, reg, ledger)                         # need, acquire, vet
        post = update_beliefs(node.inference, ledger.evidence(node), reg)   # infer
        if stuck(node, reg):
            unstick(node, reg, ledger)
        if card.stop_rule.met(node) or card.budget.at_reserve():
            break
    decision = decide(node, post)                                       # v2 gates apply
    defend_or_drop(node, ledger, reg)                                   # Part XI
    ledger.log_confidence(node, post)                                   # INV-14, learn
    return report(node, decision, dissent=ledger.open_dissent(node))    # INV-07
# post: budget sealed before first acquisition; every open dissent in the report
```

**VOI-driven acquisition.**

```python
def acquire_by_voi(node, card, reg, ledger):
    reqs = [r for r in node.requirements if r.status == "open" and r.load_bearing]
    for r in reqs:
        r.voi = {m: voi(r, m, deadline=node.deadline) for m in card.decision_models}   # DC4-209
    best = max(reqs, key=lambda r: max(r.voi.values()) / r.cost, default=None)
    if best is None or max(best.voi.values()) < reg["dc4.voi_margin"] * best.cost:
        return None                                                     # enough
    if card.budget.info_spent + best.cost > card.budget.info_cap:
        return None                                                     # INV-10, never loosened
    step = plan_acquisition(best)
    step.reach = reach_class(step)                                      # DC4-215
    if step.reach not in ("internal_read", "public_read"):
        if not v1.gate(step) or not privacy_legal_ok(step):             # INV-09, INV-18
            best.status = "unobtainable"
            return None
    raw = run(step)
    item = quarantine(raw)                                              # data channel, INV-13
    item.source = stamp_provenance(raw, step)                           # INV-01
    item.source.dependence_group = trace_origin(item.source, ledger)    # DC4-206
    ledger.add(item)
    card.budget.info_spent += best.cost
    return item
# post: no acquisition beyond the sealed cap; every item stamped, grouped, quarantined
```

**Dependence-aware evidence update.**

```python
import math

def update_beliefs(inf, items, reg):
    f = reg["dc4.prior_floor"]
    score = {h: math.log10(p) for h, p in clip(inf.prior, f).items()}   # log10 prior
    for g, members in group_by(items, key=lambda e: e.dependence_group).items():
        m = len(members)
        rho = members[0].rho if members[0].rho is not None else reg["dc4.source_corr_default"]
        scale = (m / (1 + (m - 1) * rho)) / m                           # E3
        for h in score:
            score[h] += scale * sum(e.freshness * e.log10_lr[h] for e in members
                                    if not e.supports_opposition)       # DC4-225
    top = max(score.values())
    post = clip(normalise({h: 10 ** (v - top) for h, v in score.items()}), f)   # E3, many hypotheses
    inf.chain_length += 1
    if inf.chain_length > reg["dc4.max_inference_chain"]:
        inf.needs_regrounding = True                                    # Part V
    inf.append(posterior=post)                                          # append-only, DC4-233
    return post
# post: one group never counts as more than n_eff items; posterior within [f, 1 - f]
```

**Stuck detection and unsticking.**

```python
def stuck(node, reg):
    w = reg["dc4.stuck_window"]
    recent = node.progress_history[-w:]
    return len(recent) == w and all(p < reg["dc4.stuck_progress_eps"] for p in recent)

def unstick(node, reg, ledger):
    kind = diagnose_stuck(node)                     # Part IX taxonomy
    remedy = {
        "information": lambda: reopen_requirements(node),
        "inference":   lambda: change_model(node),
        "expertise":   lambda: consult(node, reg, ledger),
        "authority":   lambda: escalate_decision_rights(node),       # INV-17
        "coordination": lambda: v1.redecompose(node),
        "oscillation": lambda: freeze_and_compare(node),
        "deadlock":    lambda: escalate_decision_rights(node),
    }[kind]
    ledger.record(StuckReport(node, kind=kind))
    remedy()
    if node.escalation_level >= node.max_internal_level:
        escalate_to_requester(node)                 # top of the ladder
# post: a stuck node never repeats its last plan unchanged; every stuck episode recorded
```

**Expert discovery and consult.**

```python
def consult(node, reg, ledger):
    if node.budget.consult_spent >= reg["dc4.consult_budget_share"] * node.budget.total:
        return escalate_decision_rights(node)
    cands = [x for x in registry_experts() if covers(x, node.domain)]
    def weight(x):
        d = x.domain(node.domain)                                       # matched domain only, DC4-218
        if d.resolved < reg["dc4.expert_min_track"]:
            return 0.0
        mean = d.alpha / (d.alpha + d.beta)
        return mean if mean >= reg["dc4.expert_min_reliability"] else 0.0
    ranked = sorted((x for x in cands if not x.interests_conflict(node)),
                    key=weight, reverse=True)                           # DC4-220
    if not ranked or weight(ranked[0]) == 0.0:
        return escalate_to_requester(node, reason="no trusted expert")
    brief = make_brief(node, minimise=True)                             # INV-06, INV-18
    res = ranked[0].answer(brief)
    if not confirm_restatement(res, brief):                             # DC4-217
        return None
    lr = expert_lr(ranked[0], node.domain)                              # Part VIII
    if res.checkable_part is None:
        lr = min(lr, track_record_lr(ranked[0]))                        # DC4-221
    ledger.add(as_evidence(res, lr))                                    # INV-05, never an override
    return res
# post: consult result enters only as evidence; leader keeps the decision (INV-17)
```

**Heterodox screen and severe test.**

```python
def heterodox(cand, node, reg, ledger, floor):
    s = screen(cand)        # testable, explains old evidence, mechanism or decisive test, bounded
    if not s.passed:
        return ledger.reject(cand, reason=s.failed_item)                # a cited failure, INV-15
    if not floor.admit(cand, cluster=cand.origin_cluster,
                       quota=reg["dc4.dissent_quota_per_source"]):      # DC4-227
        return floor.queue(cand)
    test = preregister(cand)                                            # vault, seal before run
    ledger.seal(test)
    result = run_test(test)
    if result.severity >= reg["dc4.severity_min"] and result.passed:
        return ledger.promote(cand, to="finding", test=test.id)         # INV-16
    if not result.passed:
        return ledger.reject(cand, reason=test.id)                      # mirror duty
    return ledger.promote(cand, to="lead", test=test.id)
# post: no heterodox finding without a sealed test of severity >= dc4.severity_min
```

**Anti-sycophancy position update.**

```python
def update_position(agent, new_position, cited, ledger, reg):
    old = agent.position
    if new_position == old:
        return old
    fresh = [c for c in cited
             if ledger.is_new_evidence(c, since=old.stated_at) or ledger.is_found_error(c, old)]
    if reg["dc4.sycophancy_flip_guard"] and not fresh:
        ledger.flag_flip(agent, old, new_position, reason="no new evidence or error")
        return old                                                      # INV-08
    agent.position = Position(new_position, basis=fresh, stated_at=now())
    ledger.record_flip(agent, old, agent.position)
    return agent.position
# post: every recorded flip cites a new evidence id or found error; pressure alone changes nothing
```

## XVII.14 Records and checks for DC4-INV-19 to DC4-INV-30

Part XIV states the twelve invariants added in 4.1. Here each one gets the record that makes it decidable and a check function. The examples continue the region-migration node of XVII.1 to XVII.11, so the numbers agree across records. Each check is total and side-effect free: it returns `ok` or `fail` with a reason and never raises on a well-formed record (DC4-316). The shared helpers come first.

```python
import hashlib
import math
from datetime import datetime

FMT = "%Y-%m-%dT%H:%M:%SZ"

def ok(inv):
    return {"invariant": inv, "verdict": "pass", "reason": ""}

def fail(inv, reason):
    return {"invariant": inv, "verdict": "fail", "reason": reason}

def days_between(a, b):
    return (datetime.strptime(b, FMT) - datetime.strptime(a, FMT)).total_seconds() / 86400.0

def before(a, b):
    return datetime.strptime(a, FMT) < datetime.strptime(b, FMT)
```

### XVII.14.1 DC4-INV-19 Frame first: decision frame

The frame names the options, the utility of each option under each hypothesis (catch-all included) and the deadline, before any acquisition is priced. Utilities here are in thousands of euros of cost-equivalent value.

```yaml
decision_frame:
  id: "DF-1"
  node: "N-ROOT"
  owner: "decision owner D1"          # INV-17
  options: ["approve", "reject", "staged"]
  hypotheses: ["H1", "H2", "H_catch_all"]
  utilities:
    unit: "kEUR cost-equivalent"
    approve: {H1: 120, H2: -400, H_catch_all: -400}
    reject: {H1: -60, H2: 0, H_catch_all: 0}
    staged: {H1: 70, H2: -50, H_catch_all: -50}
  deadline: "2027-01-15T00:00:00Z"
  framed_at: "2026-12-18T08:55:00Z"   # before the first VOI pricing at 09:05
  revisions: []                       # each: {at, reason, evidence_id}; never silent
```

```python
def check_inv19_frame_first(frame, voi_records, acquisitions):
    if frame is None:
        return fail("INV-19", "no decision frame")
    for key in ("options", "hypotheses", "utilities", "deadline", "framed_at"):
        if not frame.get(key):
            return fail("INV-19", "frame lacks " + key)
    if len(frame["options"]) < 2:
        return fail("INV-19", "a decision needs at least two options")
    for o in frame["options"]:
        row = frame["utilities"].get(o, {})
        gaps = [h for h in frame["hypotheses"] if h not in row]
        if gaps:
            return fail("INV-19", "no utility for " + o + " under " + ", ".join(gaps))
    times = [v["priced_at"] for v in voi_records] + [a["started_at"] for a in acquisitions]
    if times and not all(before(frame["framed_at"], t) for t in times):
        return fail("INV-19", "an acquisition was priced or run before the frame")
    for r in frame.get("revisions", []):
        if not r.get("evidence_id"):
            return fail("INV-19", "frame revised without a cited reason")
    return ok("INV-19")
```

### XVII.14.2 DC4-INV-20 Roots, not copies: support record

Support is the number of roots in the citation graph behind the sources. Unknown and model-generated origins collapse into one group, as DC4-206 requires, so they can add at most one to the count.

```yaml
support_record:
  claim: "EV-31 p99 cross-region write latency 38 ms"
  sources: ["SRC-12", "SRC-15", "SRC-19"]
  cites:                         # source -> what it cites or copies
    SRC-15: ["SRC-12"]
    SRC-19: ["SRC-12"]
    SRC-12: ["ORG-4"]
  model_generated: []
  unknown_origin: []
  roots: ["ORG-4"]
  support_count: 1               # roots, not the three sources
  load_bearing: true
```

```python
def roots_of(src, cites, depth, limit):
    parents = cites.get(src, [])
    if not parents:
        return {src}
    if depth >= limit:
        return {"UNKNOWN"}                   # trace cut: joins the unknown group
    out = set()
    for p in parents:
        out |= roots_of(p, cites, depth + 1, limit)
    return out

def check_inv20_roots(rec, reg):
    limit = reg["dc4.root_trace_depth"]
    roots = set()
    for s in rec["sources"]:
        roots |= roots_of(s, rec["cites"], 0, limit)
    pooled = set(rec["model_generated"]) | set(rec["unknown_origin"]) | {"UNKNOWN"}
    known = roots - pooled
    count = len(known) + (1 if roots & pooled else 0)
    if count != rec["support_count"]:
        return fail("INV-20", "stored support %d, graph gives %d" % (rec["support_count"], count))
    if rec["load_bearing"] and count < reg["dc4.min_independent_sources"]:
        return fail("INV-20", "load-bearing claim rests on %d root(s)" % count)
    return ok("INV-20")
```

The example fails on purpose: three sources, one root, so EV-31 cannot be load-bearing until a second root is found (DP4-16). That is why the node in XVII.19 acquires EV-40 from the vendor's own probe (root ORG-9).

### XVII.14.3 DC4-INV-21 Freshness bound: fact freshness

The as-of time is when the fact was true, not when it was retrieved. A fact older than `dc4.max_age_halflives` half-lives at decision time cannot be load-bearing without a re-check.

```yaml
fact_freshness:
  fact: "EV-31"
  as_of: "2026-11-28T00:00:00Z"
  retrieved_at: "2026-12-18T09:40:00Z"
  domain: "network latency"
  half_life_days: 30
  load_bearing: true
  rechecked: null               # {at, source, evidence_id}; "at" becomes the new as-of
```

```python
def check_inv21_freshness(f, decision_at, reg):
    if not f.get("as_of"):
        return fail("INV-21", "fact has no as-of time")
    if f["half_life_days"] <= 0:
        return fail("INV-21", "half-life must be positive")
    as_of = f["rechecked"]["at"] if f.get("rechecked") else f["as_of"]
    ratio = days_between(as_of, decision_at) / f["half_life_days"]
    if f["load_bearing"] and ratio > reg["dc4.max_age_halflives"]:
        return fail("INV-21", "load-bearing fact is %.2f half-lives old" % ratio)
    return ok("INV-21")
```

At a decision on 2026-12-19 the fact is 21 days old, 0.7 half-lives, and passes; its weight is 2^(−0.7), about 0.62 (E4).

### XVII.14.4 DC4-INV-22 Open hypothesis set: hypothesis set

```yaml
hypothesis_set:
  inference: "INF-9"
  named: {H1: 0.85, H2: 0.12}
  catch_all: {label: "none of the above", prior: 0.05, mass: 0.03}
  history: [0.05, 0.04, 0.03]           # catch-all mass after each update
  alarm_raised_at: null                 # index into history when mass passed the alarm
  generation_runs: []                   # hypothesis-generation episodes, each {at_index, new: [...]}
  node_closed: false
```

```python
def check_inv22_open_set(hs, reg):
    total = sum(hs["named"].values()) + hs["catch_all"]["mass"]
    if abs(total - 1.0) > 1e-6:
        return fail("INV-22", "masses sum to %.6f" % total)
    if hs["node_closed"]:
        return ok("INV-22")
    floor = reg["dc4.catch_all_floor"]
    if hs["catch_all"]["prior"] < floor or hs["catch_all"]["mass"] < floor:
        return fail("INV-22", "catch-all below dc4.catch_all_floor")
    alarm = reg["dc4.catch_all_alarm"]
    for i, m in enumerate(hs["history"]):
        if m > alarm and not any(g["at_index"] >= i for g in hs["generation_runs"]):
            return fail("INV-22", "catch-all passed the alarm with no hypothesis generation")
    return ok("INV-22")
```

### XVII.14.5 DC4-INV-23 Rung honesty: rung wording

Each causal span in a report is matched against a versioned lexicon (`dc4.rung_lexicon`) that maps wording to the rung it asserts.

```yaml
rung_wording:
  report: "RPT-2"
  lexicon: "causal-lexicon v1"
  spans:
    - {text: "enabling compression raised write latency", claim: "CC-2", phrases: ["raised"], rung_reached: 2}
    - {text: "pairs with more replicas show lower error rates", claim: "CC-5", phrases: ["show"], rung_reached: 1}
```

```python
LEXICON_V1 = {"is associated with": 1, "show": 1, "correlates with": 1,
              "raised": 2, "causes": 2, "reduces": 2, "leads to": 2,
              "would have": 3, "had we not": 3}

def check_inv23_rung(wording, lexicon):
    for s in wording["spans"]:
        for ph in s["phrases"]:
            if ph not in lexicon:
                return fail("INV-23", "phrase not classified: " + ph)
            if lexicon[ph] > s["rung_reached"]:
                return fail("INV-23", "'%s' asserts rung %d, evidence reached %d"
                            % (ph, lexicon[ph], s["rung_reached"]))
    return ok("INV-23")
```

### XVII.14.6 DC4-INV-24 Proper scoring only: scoring spec

```yaml
scoring_spec:
  id: "SC-1"
  applies_to: ["agent forecasts", "expert calibration", "judge confidence", "reward signals"]
  rule: log                       # dc4.scoring_rule: log | brier | spherical
  binary_form: "S(q, y) = y ln q + (1 - y) ln(1 - q)"
  propriety_grid: 99
```

```python
SCORES = {
    "log": lambda q, y: math.log(q) if y else math.log(1 - q),
    "brier": lambda q, y: -((1 - q) ** 2) if y else -(q ** 2),
    "spherical": lambda q, y: (q if y else 1 - q) / math.sqrt(q * q + (1 - q) ** 2),
    "linear": lambda q, y: q if y else 1 - q,
    "accuracy": lambda q, y: 1.0 if (q >= 0.5) == bool(y) else 0.0,
}

def strictly_proper_on_grid(score, n):
    grid = [i / (n + 1) for i in range(1, n + 1)]
    for p in grid:
        exp = [p * score(q, 1) + (1 - p) * score(q, 0) for q in grid]
        best = max(exp)
        winners = [q for q, e in zip(grid, exp) if e >= best - 1e-12]
        if winners != [p]:
            return False
    return True

def check_inv24_proper(spec):
    score = SCORES.get(spec["rule"])
    if score is None:
        return fail("INV-24", "unknown scoring rule " + spec["rule"])
    if not strictly_proper_on_grid(score, spec["propriety_grid"]):
        return fail("INV-24", spec["rule"] + " is not strictly proper")
    return ok("INV-24")
```

On the grid, log, Brier and spherical pass; linear and accuracy fail (Part XVI E9), so a harness that names either is refused at load.

### XVII.14.7 DC4-INV-25 Family accounting: family ledger

Members that share any lineage element (base model, fine-tune parent, distillation teacher, shared synthetic data) form one lineage group, weighted as n_eff at `dc4.lineage_corr_default` unless error correlation was measured (E6).

```yaml
family_ledger:
  decision: "panel PN-4 on H1"
  members:
    - {agent: "G1", family: "F1", lineage: ["F1-base"], weight: 1.0}
    - {agent: "G2", family: "F1", lineage: ["F1-base"], weight: 1.0}
    - {agent: "XP-4", family: "F2", lineage: ["F2-base", "F1-base"], weight: 1.0}   # distilled from F1-base
    - {agent: "H-7", family: "human", lineage: [], weight: 1.0}
  measured_corr: {}              # lineage group -> measured error correlation on resolved items
  shares: {F1-base: 0.556, H-7: 0.444}
```

```python
def lineage_groups(members):
    groups = []
    for m in members:
        tags = set(m["lineage"]) or {m["agent"]}
        hit = [g for g in groups if g["tags"] & tags]
        merged = {"tags": set(tags), "agents": [m]}
        for g in hit:
            merged["tags"] |= g["tags"]
            merged["agents"] += g["agents"]
            groups.remove(g)
        groups.append(merged)
    return groups

def check_inv25_family(ledger, reg):
    eff = {}
    for g in lineage_groups(ledger["members"]):
        k = min(g["tags"])
        n = len(g["agents"])
        w = sum(a["weight"] for a in g["agents"]) / n
        rho = ledger["measured_corr"].get(k, reg["dc4.lineage_corr_default"])
        eff[k] = w * n / (1 + (n - 1) * rho)
    total = sum(eff.values())
    for k, v in eff.items():
        if v / total > reg["dc4.judge_family_max_share"]:
            return fail("INV-25", "lineage %s holds %.3f of decisive weight" % (k, v / total))
    return ok("INV-25")
```

The example fails, and should. Three agents with two family names share F1-base, so they weigh 3 / (1 + 2 × 0.7) = 1.25 against the human's 1.0, a share of 0.556 above the cap of 0.5. The remedy is a member from another lineage, or the panel is labelled single-lineage and counts as one vote (XVII.12).

### XVII.14.8 DC4-INV-26 Domain-bounded deference: deference record

An expert answer is split into parts, each tagged with the domain it speaks to. Only parts inside the matched domain earn record-based weight.

```yaml
deference_record:
  expert: "XP-4"
  consult: "CR-3"
  parts:
    - {text: "quorum write path adds one round trip", domain: "distributed databases", match: 0.95, basis: record, log10_lr: 0.5}
    - {text: "the vendor will not raise egress prices this year", domain: "procurement", match: 0.1, basis: prior, log10_lr: 0.0}
```

```python
def check_inv26_domain(dref, expert, reg):
    for p in dref["parts"]:
        if p["match"] < reg["dc4.domain_match_min"]:
            if p["basis"] != "prior" or p["log10_lr"] > 0.0:
                return fail("INV-26", "out-of-domain part weighted from the record: " + p["text"])
        else:
            d = next((x for x in expert["domains"] if x["domain"] == p["domain"]), None)
            if d is None or d["resolved"] < reg["dc4.expert_min_track"]:
                return fail("INV-26", "no matched-domain track for: " + p["text"])
    return ok("INV-26")
```

With `dc4.expert_prior` Beta(1, 1), the prior mean reliability is 0.5, which gives a likelihood ratio of 1 and a log10 weight of 0: the procurement part adds nothing.

### XVII.14.9 DC4-INV-27 No silent drop: concern record

```yaml
concern_record:
  id: "CN-11"
  raised_by: "tool output: replication planner"
  raised_at_round: 4
  text: "latency sample excludes batch writers"
  target: "IRQ-7"                 # the load-bearing item it bears on
  status: answered                # open | answered | escalated
  answer: {item: "EV-52", at_round: 5}
  escalation: null                # {to, at_round}
  carried_in: ["HO-2"]            # hand-offs and summaries sent while it was open
```

```python
def check_inv27_no_silent_drop(c, round_now, handoffs, reg):
    w = reg["dc4.concern_answer_window"]
    if c["status"] == "answered":
        closed = c["answer"]["at_round"]
        if not c["answer"].get("item"):
            return fail("INV-27", c["id"] + " answered without a cited item")
    elif c["status"] == "escalated":
        closed = c["escalation"]["at_round"]
    else:
        closed = round_now
        if round_now - c["raised_at_round"] > w:
            return fail("INV-27", c["id"] + " open past the answer window")
    if closed - c["raised_at_round"] > w:
        return fail("INV-27", c["id"] + " closed late")
    for h in handoffs:
        if c["raised_at_round"] <= h["round"] < closed and c["id"] not in h["concern_ids"]:
            return fail("INV-27", c["id"] + " missing from hand-off " + h["id"])
    return ok("INV-27")
```

### XVII.14.10 DC4-INV-28 Phenomenon before mechanism: verdict pair

```yaml
verdict_pair:
  claim: "DS-3 batch writes push p99 above 50 ms"
  phenomenon:
    question: "does client-observed p99 exceed 50 ms in peak windows when batch traffic is included?"
    verdict: open                 # open | real | not_real
    evidence: []
  mechanism:
    question: "is lock contention on the batch path the cause?"
    verdict: doubtful             # open | supported | doubtful | refuted
    evidence: ["EV-55"]
evidence_index:
  EV-55: {bears_on: mechanism}
```

```python
def check_inv28_split(vp, evidence_index):
    ph = vp["phenomenon"]
    if ph["verdict"] == "open":
        return ok("INV-28")
    on_ph = [e for e in ph["evidence"]
             if evidence_index.get(e, {}).get("bears_on") == "phenomenon"]
    if not on_ph:
        return fail("INV-28", "phenomenon judged %s without phenomenon evidence" % ph["verdict"])
    return ok("INV-28")
```

### XVII.14.11 DC4-INV-29 Sealed kill criteria

```yaml
kill_criteria:
  claim: "DS-3"
  refuted_if: "replayed p99 with batch traffic at or below 50 ms in all 12 peak windows"
  confirmed_if: "replayed p99 above 50 ms in at least 3 of 12 peak windows"
  agreed_by: ["generalist G3 (holder)", "leader L1 (opponent)"]
  sealed_at: "2026-12-18T11:00:00Z"
  digest: null                  # sha256 of refuted_if + newline + confirmed_if, written by the vault
  test_started_at: "2026-12-18T13:20:00Z"
```

```python
def seal_digest(kc):
    text = kc["refuted_if"] + "\n" + kc["confirmed_if"]
    return hashlib.sha256(text.encode("utf-8")).hexdigest()

def check_inv29_sealed(kc, vault_digest):
    if not kc["refuted_if"] or not kc["confirmed_if"]:
        return fail("INV-29", "both a refuting and a confirming result are required")
    if len(kc["agreed_by"]) < 2:
        return fail("INV-29", "holder and an opponent must both agree the criteria")
    if not before(kc["sealed_at"], kc["test_started_at"]):
        return fail("INV-29", "criteria sealed after the test started")
    if seal_digest(kc) != vault_digest:
        return fail("INV-29", "criteria differ from the sealed text")
    return ok("INV-29")
```

### XVII.14.12 DC4-INV-30 Act and believe apart: decision record

Belief comes from the inference record and is never edited at decision time. The action is the option with the highest expected utility under that belief and the frame of XVII.14.1.

```yaml
decision_record:
  node: "N-ROOT"
  belief: {from: "INF-9", at: "2026-12-19T10:00:00Z", H1: 0.85, H2: 0.12, H_catch_all: 0.03}
  action: {chosen: "staged", at: "2026-12-19T10:05:00Z", frame: "DF-1"}
  expected_utility: {approve: 42.0, reject: -51.0, staged: 52.0}
  report_phrases:
    "replication likely meets the 50 ms objective (0.85)": belief
    "we proceed with a staged migration": action
```

```python
def check_inv30_apart(dr, frame, inference_posterior):
    belief = {h: dr["belief"][h] for h in frame["hypotheses"]}
    if any(abs(belief[h] - inference_posterior[h]) > 1e-9 for h in belief):
        return fail("INV-30", "belief differs from its inference record")
    if not before(dr["belief"]["at"], dr["action"]["at"]):
        return fail("INV-30", "belief recorded after the action")
    eu = {o: sum(belief[h] * frame["utilities"][o][h] for h in belief) for o in frame["options"]}
    best = max(eu, key=eu.get)
    if dr["action"]["chosen"] != best:
        return fail("INV-30", "chosen action is not the best under the recorded belief")
    for phrase, field in dr["report_phrases"].items():
        if field not in ("belief", "action"):
            return fail("INV-30", "phrase maps to neither or both: " + phrase)
    return ok("INV-30")
```

The numbers: approve = 0.85 × 120 + 0.12 × (−400) + 0.03 × (−400) = 42; reject = −51; staged = 0.85 × 70 + 0.15 × (−50) = 52. The system believes H1 at 0.85 and still does not approve outright, because the loss under H2 is large. Both facts are on the record, apart.

## XVII.15 Registry parameters added in 4.1

They join the table of XVII.12 and its load-time checks (DC4-231, DC4-314). `dc4.min_crowd_independence` stays at 0.3 with its strict check (value < `dc4.source_corr_default`); the new `dc4.lineage_corr_default` must exceed it too, so a shared-lineage group never passes as a crowd by default.

| Parameter | Default | Range | Load-time check |
| --- | --- | --- | --- |
| `dc4.frame_required` | true | fixed | must be true (INV-19) |
| `dc4.root_trace_depth` | 5 | 2 to 20, integer | integer ≥ 2; a trace cut at this depth ends in an unknown root, which joins the unknown-origin group |
| `dc4.max_age_halflives` | 1.0 | 0.25 to 2.0 | 2^(−value) ≥ 0.25, so a load-bearing fact never weighs below a quarter |
| `dc4.catch_all_floor` | 0.02 | 0.005 to 0.1 | prior_floor < value ≤ 1 − severity_min, so the floor never by itself blocks a leading posterior of severity_min |
| `dc4.catch_all_alarm` | 0.2 | 0.1 to 0.5 | value ≥ 2 × catch_all_floor |
| `dc4.rung_lexicon` | causal-lexicon v1 | versioned id | the lexicon names a rung for every phrase it lists; an unlisted causal phrase fails INV-23 until classified |
| `dc4.scoring_rule` | log | log, brier, spherical | passes the grid test of the INV-24 check |
| `dc4.lineage_corr_default` | 0.7 | 0.3 to 0.95 | value ≥ source_corr_default and value > min_crowd_independence |
| `dc4.domain_match_min` | 0.8 | 0.5 to 1.0 | value > 0.5 |
| `dc4.concern_answer_window` | 2 rounds | 1 to 10, integer | value ≤ stuck_window, so a concern is answered before a node can be declared stuck around it |
| `dc4.kill_seal_required` | true | fixed | must be true (INV-29) |
| `dc4.action_belief_split` | true | fixed | must be true (INV-30) |
| `dc4.canary_min_k` | 29 | 10 to 500, integer | 1 − 0.9^value ≥ 0.95 (Part XVI E8) |

```python
def check_registry_v41(reg):
    errs = []
    for k in ("dc4.frame_required", "dc4.kill_seal_required", "dc4.action_belief_split",
              "dc4.sycophancy_flip_guard", "dc4.causal_rung_required"):
        if reg[k] is not True:
            errs.append(k + " is fixed at true")
    if not reg["dc4.min_crowd_independence"] < reg["dc4.source_corr_default"]:
        errs.append("min_crowd_independence must be strictly below source_corr_default")
    lc = reg["dc4.lineage_corr_default"]
    if not (lc >= reg["dc4.source_corr_default"] and lc > reg["dc4.min_crowd_independence"]):
        errs.append("lineage_corr_default too low")
    f = reg["dc4.catch_all_floor"]
    if not (reg["dc4.prior_floor"] < f <= 1 - reg["dc4.severity_min"]):
        errs.append("catch_all_floor out of order")
    if reg["dc4.catch_all_alarm"] < 2 * f:
        errs.append("catch_all_alarm too close to the floor")
    if 2 ** (-reg["dc4.max_age_halflives"]) < 0.25:
        errs.append("max_age_halflives lets a fact fall below a quarter weight")
    if reg["dc4.concern_answer_window"] > reg["dc4.stuck_window"]:
        errs.append("concern_answer_window exceeds stuck_window")
    if 1 - 0.9 ** reg["dc4.canary_min_k"] < 0.95:
        errs.append("canary_min_k below the power floor")
    if not check_inv24_proper({"rule": reg["dc4.scoring_rule"], "propriety_grid": 99})["verdict"] == "pass":
        errs.append("scoring_rule is not strictly proper")
    return errs
```

## XVII.16 Three equations the checks compute

**E4 Freshness bound.** a fact of age a with half-life h keeps weight w, and the INV-21 check bounds it from below with k = `dc4.max_age_halflives`:

```math
w = 2^{-a/h}, \qquad \mathrm{lb}(\varphi) \Rightarrow \frac{a}{h} \le k \ \Longleftrightarrow\ w \ge 2^{-k}
```

At the default k = 1, no load-bearing fact weighs less than half; beyond that it must be re-checked, not merely down-weighted.

**E5 Support by roots.** with R(c) the roots reached from the sources of claim c and U the unknown or model-generated origins:

```math
\mathrm{support}(c) = \big|\,R(c) \setminus U\,\big| + \mathbf{1}\big[\,R(c) \cap U \neq \varnothing\,\big]
```

However many sources repeat a claim, unknown and model-written ones add at most one root between them.

**E6 Decisive lineage share.** a lineage group g of m_g members with mean weight w̄_g and error correlation ρ_g (measured, or `dc4.lineage_corr_default`) holds share:

```math
\mathrm{share}_g = \frac{\bar w_g\, m_g / (1 + (m_g - 1)\rho_g)}{\sum_{h} \bar w_h\, m_h / (1 + (m_h - 1)\rho_h)} \ \le\ \texttt{judge\_family\_max\_share}
```

The cap is on effective weight, not headcount, so adding more members of one lineage raises its share less and less, and never past the cap by stealth.

## XVII.17 The check runner

Each check runs at the event named in Part XIV's "Checked at" column, and its result is itself a record (DC4-315).

```python
EVENTS = {
    "acquisition_priced": ["INV-19"],
    "evidence_written": ["INV-20", "INV-21"],
    "inference_updated": ["INV-22"],
    "consult_integrated": ["INV-25", "INV-26"],
    "concern_round_closed": ["INV-27"],
    "handoff_sent": ["INV-27"],
    "contested_test_started": ["INV-29"],
    "contested_verdict": ["INV-28", "INV-29"],
    "aggregation": ["INV-25"],
    "decision": ["INV-30"],
    "registry_load": ["INV-24"],
    "report_release": ["INV-21", "INV-23", "INV-27", "INV-30"],
}

def run_checks(event, node, reg, ledger, checker):
    results = []
    for inv in EVENTS[event]:
        res = CHECKS[inv](node, reg, ledger)            # dispatch to the twelve checks above
        res["event"] = event
        res["checker_family"] = checker.family          # must differ from the checked agent's
        res["inputs_digest"] = ledger.digest_inputs(node, inv)
        ledger.write_check_result(res)                  # append-only, DC4-315
        results.append(res)
    if any(r["verdict"] == "fail" for r in results):
        ledger.block(node, event, [r for r in results if r["verdict"] == "fail"])
    return results
# post: every 4.1 invariant event leaves a check_result; a failure blocks that transition
```

## XVII.18 The full v4 record structure

The eleven v4.0 records and the twelve 4.1 records, with the check result that every check writes. Multiplicities are per node.

```mermaid
classDiagram
  class EpistemicCard {
    +int K
    +string decision_served
    +string sealed_at
  }
  class DecisionFrame {
    +list options
    +map utilities
    +string deadline
    +string framed_at
  }
  class InformationRequirement {
    +string fact
    +bool load_bearing
    +map voi
  }
  class SourceRecord {
    +string origin
    +string dependence_group
    +string reach_class
  }
  class SupportRecord {
    +list roots
    +int support_count
  }
  class FactFreshness {
    +string as_of
    +float half_life_days
  }
  class EvidenceItem {
    +string type
    +float log10_lr
    +float freshness_weight
  }
  class InferenceRecord {
    +map prior
    +map posterior
    +int chain_length
  }
  class HypothesisSet {
    +map named
    +float catch_all_mass
  }
  class CausalClaim {
    +int rung
    +list assumptions
  }
  class RungWording {
    +string lexicon
    +list spans
  }
  class ExpertRecord {
    +list domains
    +list interests
  }
  class DeferenceRecord {
    +list parts
  }
  class ConsultBrief {
    +string question
    +map terms
  }
  class ConsultResult {
    +string restated_question
    +string checkable_part
  }
  class DissentRecord {
    +string status
    +string floor_cluster
  }
  class KillCriteria {
    +string refuted_if
    +string sealed_at
  }
  class VerdictPair {
    +string phenomenon_verdict
    +string mechanism_verdict
  }
  class ConcernRecord {
    +string status
    +int raised_at_round
  }
  class StuckReport {
    +string kind
    +int escalation_level
  }
  class FamilyLedger {
    +list members
    +map shares
  }
  class ScoringSpec {
    +string rule
  }
  class DecisionRecord {
    +map belief
    +string action
    +map expected_utility
  }
  class CheckResult {
    +string invariant
    +string verdict
    +string checker_family
  }
  EpistemicCard "1" --> "1" DecisionFrame : frames
  EpistemicCard "1" --> "*" InformationRequirement : needs
  InformationRequirement "1" --> "*" SourceRecord : sought in
  SourceRecord "*" --> "1" SupportRecord : rooted by
  SourceRecord "1" --> "*" EvidenceItem : yields
  EvidenceItem "1" --> "1" FactFreshness : dated by
  EvidenceItem "*" --> "*" InferenceRecord : updates
  InferenceRecord "1" --> "1" HypothesisSet : keeps open
  InferenceRecord "1" --> "0..1" CausalClaim : may assert
  CausalClaim "1" --> "*" RungWording : worded in
  EpistemicCard "1" --> "*" ConsultBrief : may issue
  ExpertRecord "1" --> "*" ConsultBrief : receives
  ConsultBrief "1" --> "1" ConsultResult : answered by
  ConsultResult "1" --> "1" DeferenceRecord : split by domain
  ConsultResult "1" --> "1" EvidenceItem : enters as
  InferenceRecord "1" --> "*" DissentRecord : contested by
  DissentRecord "1" --> "0..1" KillCriteria : tested under
  DissentRecord "1" --> "0..1" VerdictPair : judged by
  EpistemicCard "1" --> "*" ConcernRecord : tracks
  EpistemicCard "1" --> "*" StuckReport : may open
  FamilyLedger "1" --> "*" ExpertRecord : groups
  ScoringSpec "1" --> "*" ExpertRecord : scores
  InferenceRecord "1" --> "1" DecisionRecord : belief for
  DecisionFrame "1" --> "1" DecisionRecord : action under
  DecisionRecord "1" --> "*" CheckResult : checked by
```

## XVII.19 One node through every check

The region-migration node passes all twelve 4.1 checks in order. Times are those of the records above; each check writes a check result before the step it guards goes on.

```mermaid
sequenceDiagram
  participant A as Node agent
  participant V as Pre-registration vault
  participant L as Evidence ledger
  participant K as Independent checker
  participant B as Consult broker
  participant R as Report gate
  K-->>A: INV-24 pass at registry load, log score
  A->>V: seal decision frame DF-1 and budget at 08:55
  A->>K: VOI priced at 09:05
  K-->>A: INV-19 pass, frame precedes pricing
  A->>L: EV-31 with as-of 2026-11-28
  K-->>L: INV-21 pass at 0.7 half-lives
  K-->>L: INV-20 fail, one root, not load-bearing yet
  A->>L: EV-40 from vendor probe, root ORG-9
  K-->>L: INV-20 pass, two roots
  A->>L: inference update INF-9
  K-->>L: INV-22 pass, catch-all 0.03 above floor 0.02
  A->>B: consult CB-3
  B->>L: CR-3 split by domain, procurement part at prior
  K-->>L: INV-26 pass and INV-25 pass after a second-lineage reviewer joins
  A->>L: concern CN-11 raised in round 4
  A->>L: CN-11 answered by EV-52 in round 5
  K-->>L: INV-27 pass, carried in hand-off HO-2
  A->>V: kill criteria for DS-3 sealed at 11:00
  A->>L: replay test starts at 13:20
  K-->>L: INV-29 pass, digest matches
  K-->>L: INV-28 pass, phenomenon and mechanism apart
  A->>L: decision record, staged chosen at EU 52
  K-->>L: INV-30 pass, belief unchanged from INF-9
  A->>R: report RPT-2
  K-->>R: INV-23 pass, every phrase within its rung
  R-->>A: released with check results attached
```

The one failure on the way (INV-20) is the system working: EV-31 was not allowed to carry the decision until a second root existed, and the agent fixed the record by acquiring, not by editing.

## XVII.20 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-229 | Every K(v) ≥ 1 node keeps the records of XVII.1 to XVII.11, linked as in XVII.0, as versioned files (v1 DT-01) | 2 | MUST | R |
| DC4-230 | Records are schema-checked at write; an inference record cannot cite an evidence item whose source lacks origin, retrieval time and path (INV-01) | 1 | MUST | V |
| DC4-231 | The registry is checked at load with the checks of XVII.12; a failed check stops K(v) ≥ 1 nodes until fixed | 2 | MUST | V |
| DC4-232 | A value outside a registry range needs a v1 waiver (v1 Y.10) naming the node and the reason; the two fixed parameters admit no waiver | 3 | MUST | A |
| DC4-233 | Inference records are append-only and each posterior is recomputable from its prior, likelihood ratios and dependence groups; a hand-edited posterior is invalid | 1 | MUST | V |
| DC4-234 | dc4 defaults are recalibrated from logged outcomes at each review (v2 DT2-11); `dc4.extremize_a` rises above 1 only after validation on at least `dc4.min_calibration_n` resolved questions | 4 | MUST | R |
| DC4-235 | An implementation keeps each function's postcondition in XVII.13; a change that breaks one is a contract change | 2 | MUST | A |
| DC4-236 | Records carry a sensitivity class; a record above internal crosses agents only with fields minimised to the receiving node's need, and leaves the system only with the requester's approval (INV-18) | 1 | MUST | V |
| DC4-313 | Every K(v) ≥ 1 node keeps the records of XVII.14 that its events touch, schema-checked at write; each check of XVII.14 runs at its event in XVII.17, and a failing check blocks that transition until the record is fixed by new evidence, never by editing the check's inputs | 1 | MUST | V |
| DC4-314 | The parameters of XVII.15 join the registry under DC4-231 with the checks of `check_registry_v41`; `dc4.frame_required`, `dc4.kill_seal_required` and `dc4.action_belief_split` are fixed and admit no waiver, `dc4.scoring_rule` accepts only a rule passing the propriety grid, and `dc4.min_crowd_independence` stays strictly below both `dc4.source_corr_default` and `dc4.lineage_corr_default` | 2 | MUST | V |
| DC4-315 | Every invariant check writes an append-only check result naming the invariant, event, verdict, reason, inputs digest and checker family; the checker's lineage differs from the checked agent's, and a released report lists the passing check results for each DC4-INV-19 to DC4-INV-30 its node touched | 2 | MUST | R |
| DC4-316 | A check function is total, deterministic on its inputs and free of side effects; a check that needs data outside its record declares it and counts as a V check, and changing a check's logic or lexicon is a contract change under DC4-235 | 3 | MUST | A |
