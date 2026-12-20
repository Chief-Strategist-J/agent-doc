# DC4 Contract · Part X · Correct ideas that face opposition

Contract version 4.1.0 · 2026-12-18

**History shows correct ideas rejected for decades by competent, honest people, and it shows far more wrong ideas whose authors were sure they were the next Galileo; an agent system faces both errors at once, and it can fail either way faster and at greater scale than any human institution.** This part treats selection of unconventional answers as a two-error problem with unequal costs, maps the mechanisms that reject correct ideas onto their agent-system analogues, and gives every screened heterodox candidate a real test without lowering the bar for belief. Rules DC4-141 to DC4-158, and DC4-285 to DC4-288 added in 4.1.

## X.1 What history actually shows

Each case is stated at the level the record supports, with the detail the popular story leaves out.

| Case | What was proposed | Why it was resisted | What settled it | The detail that matters for agents |
| --- | --- | --- | --- | --- |
| Semmelweis, Vienna, 1847 | Doctors carried "cadaverous particles" from autopsies to mothers; handwashing in chlorinated lime cut puerperal fever deaths | No mechanism before germ theory; it implied doctors were killing patients; he published late (1861) and attacked critics | Germ theory and antisepsis (Pasteur, Lister), after his death in 1865 | The intervention was cheap and the data were strong; the theory was rejected and the cheap act went with it (XI.6) |
| Wegener, from 1912 | Continents move: coastline fit, matching fossils, rocks and past climates | His proposed driving forces were physically inadequate | Seafloor spreading and plate tectonics in the 1960s; he died in 1930 | The critics were right about the mechanism and wrong about the phenomenon; the two claims needed separate verdicts (DC4-144) |
| Mendel, 1865 to 1866 | Discrete heritable factors with fixed ratios in peas | Local journal, mathematics in a non-mathematical field; ignored, not refuted | Rediscovered in 1900 (de Vries, Correns and others) | Fisher (1936) argued his data fit too well for chance: a correct idea can come with suspect data |
| Boltzmann, 1870s to 1906 | Matter is atoms; thermodynamics is statistics over their motion | Doubt that unobservable atoms were real (Mach); energeticism (Ostwald) | Einstein on Brownian motion (1905), Perrin's experiments; he died in 1906 | The dispute was about what counts as evidence, not about the data |
| McClintock, late 1940s to 1951 | Genetic elements that move within chromosomes and control other genes, in maize | Hard to follow, against a static genome; historians describe incomprehension and neglect more than hostility | Transposons found in bacteria and elsewhere; Nobel Prize 1983 | Even the opposition story gets distorted: read the record, not the legend |
| Marshall and Warren, 1979 to 1984 | Ulcers and gastritis are largely caused by a bacterium, Helicobacter pylori | Belief that bacteria could not live in stomach acid; ulcers blamed on stress and acid | Culture, Marshall's self-ingestion and gastritis (1984), eradication trials cutting recurrence; Nobel 2005 | They met the field's own standard (Koch's postulates, trials), not persecution claims |
| Shechtman, 1982 | A metal alloy with tenfold diffraction symmetry, forbidden for periodic crystals | Contradicted a founding result of crystallography; Linus Pauling opposed it publicly for years | Independent replication, aperiodic order; Nobel 2011 | One eminent authority can hold a field against data: an override, not evidence |
| Galileo, 1610 to 1633 | Telescopic evidence for a Sun-centred system | Church authority; also live objections (no stellar parallax until Bessel, 1838) | Evidence accumulated over two centuries | His tide argument was wrong: right conclusions can rest on wrong arguments |

The counterweight is as historical. N-rays (Blondlot, 1903) were seen by many until Robert Wood secretly removed a key part of the apparatus and the reports went on. Polywater was contamination. Cold fusion (1989) failed replication. Lysenkoism is the inverse: a wrong heterodoxy imposed by political power. **Opposition is not evidence of truth, and conformity is not evidence of error.** Carl Sagan's point stands: that some geniuses were laughed at does not make everyone laughed at a genius. Citing persecution as evidence is the Galileo gambit, and it carries likelihood ratio 1 (DC4-148).

## X.2 The two errors and their prices

A contested node (K3 = 1) faces two errors: **Type A** accepts a crank or a confident error; **Type B** rejects a correct unconventional answer. Reality usually exposes a Type A error later. A Type B error is often never caught, because a rejected candidate is not tested and so cannot produce the evidence that would rehabilitate it. **Rejection is self-sealing; acceptance is self-exposing.** That asymmetry is why v4 separates accepting a candidate for testing from accepting it as true.

**E1 Accept-for-testing threshold.** a candidate with posterior p is tested when the expected gain of testing exceeds its cost, given test power 1 − β, false-pass rate α, gain G if a true candidate is confirmed, loss L if a false one passes, and test cost c:

```math
p\,(1-\beta)\,G \;-\; (1-p)\,\alpha\,L \;-\; c \;\ge\; 0
\quad\Longleftrightarrow\quad
p \;\ge\; t^{*} = \frac{c + \alpha L}{(1-\beta)\,G + \alpha L}
```

When G is large and the test cheap and specific, t* is tiny: a 1 percent candidate deserves a test if confirming it is worth about a hundred tests. **The threshold for testing is set by stakes, the threshold for belief by evidence.** The agent computes t* from recorded inputs (DC4-145) and derives it from MA4.9, not from a convention.

**E2 Posterior of a heterodox claim after passing tests.** with base rate π0 for claims of this kind and k independent passes of a test with power 1 − β and false-pass rate α:

```math
\frac{\pi_k}{1-\pi_k} \;=\; \frac{\pi_0}{1-\pi_0}\left(\frac{1-\beta}{\alpha}\right)^{k},
\qquad
\pi_1 = \frac{0.01 \times 0.8}{0.01 \times 0.8 + 0.99 \times 0.05} \approx 0.14
```

One good test lifts a 1 percent claim to 14 percent; three independent passes lift it past 0.95. Tests by one team on one apparatus are not independent, so k becomes its effective count (MA4.3), and a single striking result stays a lead (XI.5).

## X.3 Why correct ideas are rejected, and the same failure inside an agent system

| Mechanism | Historical form | Agent-system form | Guard |
| --- | --- | --- | --- |
| No known mechanism | Semmelweis, Wegener | Evaluator rejects an answer it cannot explain within its model | Judge the phenomenon on its own evidence (DC4-144) |
| Paradigm protection | Anomalies explained away by auxiliary assumptions (Kuhn; Lakatos's protective belt, PH4.4) | The consensus answer is patched ad hoc after each failed test | Count patches; mark a degenerating consensus (DC4-153) |
| Burden-of-proof asymmetry | Newcomer must prove; incumbent need not | Default answer wins every tie by construction | Burden set by stakes and prior on both sides (XI.6) |
| Incumbent interest | Doctors implicated by Semmelweis | The consensus author reviews the challenge (self-confirmation, v2 IV) | Author never adjudicates the challenge alone (DC4-150) |
| Reviewer homophily | Reviewers trained in the same school | Judges, voters and generators share one base model or one prompt | Diverse panel, n_eff reported (DC4-149) |
| Messenger effects | Outsider, unfamiliar mathematics, abrasive style | Fluency bias in model judges (Part VII); small models or tool outputs discounted | Style-normalised, status-blind review (DC4-151); testimonial injustice (PH4.7) |
| Fear of public error | Reputations staked on the old view | Preference data reward agreement with user and consensus | Consensus-trained judges never sole judge on K3 (DC4-157) |
| Authority as override | Pauling and quasicrystals; the Inquisition and Galileo | A leader's verdict skips the ledger | Authority enters as evidence with a likelihood ratio (DC4-INV-05) |
| Conformity | Asch: subjects often conformed to a unanimous wrong majority; one dissenting ally sharply cut conformity | Later agents echo earlier ones (cascade, MA4.10) | Independent first (DC4-INV-11); a dissent channel (DC4-158) |
| Sycophancy | Telling the patron what pleases | The agent drops a correct answer under requester pushback | Evidence moves positions (DC4-INV-08, Part XI) |

Asch's lesson for design: one protected dissenter changes a group far more than its vote share suggests. The floor and the designated dissenter are that ally.

```mermaid
flowchart TD
  N["Normal work under a consensus"] --> AN["Anomaly logged with Bayesian surprise"]
  AN --> P{"Explained by a recorded check?"}
  P -->|"yes, with new successful prediction"| N
  P -->|"only by an ad hoc patch"| PC["Patch counted against the consensus"]
  PC --> DG{"Patches exceed successful predictions?"}
  DG -->|"no"| N
  DG -->|"yes"| CR["Consensus marked degenerating"]
  CR --> HQ["Heterodox candidates raised in the floor queue"]
  HQ --> T["Severe discriminating test, Part XI"]
  T -->|"candidate passes"| SH["Shift recorded as a finding"]
  T -->|"candidate fails"| N
```

## X.4 Crank or genius: the validity screen

A screen cannot tell genius from crank; it tells a testable claim from an untestable one. It asks about the claim's form, not its conventionality, and never requires a correct mechanism, which Wegener would have failed while being right.

| Screen item | Passes when | Why it discriminates |
| --- | --- | --- |
| S1 Risky prediction | States, before observation, an outcome the consensus predicts differently | Cranks shield claims from refutation; sound heterodoxy invites it |
| S2 Consilience | Explains what the consensus explains, plus the anomaly | A theory that fits the anomaly but loses the old evidence is not a rival |
| S3 Mechanism or decisive test | Offers a mechanism or a phenomenon-level test that does not depend on one | Semmelweis had the test; Wegener had the phenomenon |
| S4 Bounded scope | Claims one domain, not a revolution in many unrelated fields at once | Unbounded claims have low prior and no clean test |
| S5 Engages criticism | Answers the strongest objection with evidence; changes when shown an error | Error correction is the best single signal of real inquiry |
| S6 Method competence | Uses the field's data and standards correctly | Marshall met Koch's postulates; N-ray observers lacked controls |
| S7 Data available | Data and procedure can be inspected and rerun | Unshareable results cannot be tested |

Red flags (conspiracy, persecution as support, moved goalposts, no quantitative content) lower priority but never reject alone. **A candidate passes the screen with S1 or S3 met and no item failed outright**; the screen result is recorded item by item (DC4-143).

**E3 Screen evidence with dependence.** each screen item j that holds has a likelihood ratio LR_j between correct and incorrect unconventional claims, estimated from resolved cases; the items are correlated, so the pooled weight is shrunk by the effective count:

```math
W_{\mathrm{screen}} \;=\; \frac{n_{\mathrm{eff}}}{n}\sum_{j=1}^{n} \ln \mathrm{LR}_j,
\qquad
n_{\mathrm{eff}} = \frac{n}{1 + (n-1)\,\rho}
```

With seven items at ρ = 0.5 the screen is worth about two independent items. The screen orders the queue; it settles nothing about truth.

## X.5 The heterodox floor and its fat-tailed value

The floor `dc4.heterodox_floor` (default 0.1) reserves a share of a contested node's evaluation capacity for screened unconventional candidates (DC4-INV-15). It is not charity. Breakthrough payoffs are fat-tailed (v2 MA2.1): a few confirmed heterodox results are worth more than all routine improvements together.

**E4 Value of the floor.** with capacity C, share h, chance q that a screened heterodox evaluation yields a confirmed result, payoffs Pareto with scale x_m and tail index a > 1, and mean value μ_m of a mainstream evaluation:

```math
\Delta J(h) \;=\; hC\left(q\,\frac{a\,x_m}{a-1} \;-\; \mu_m\right),
\qquad
a \to 1^{+} \;\Rightarrow\; \frac{a\,x_m}{a-1} \to \infty
```

As a approaches 1 the expected payoff grows without bound, so even a small q justifies h > 0. The weak point is q: history remembers the successes, so estimates are inflated by survivorship. The floor is fixed in advance as a hedge and changed only on resolved outcomes of accepted and rejected candidates alike (DC4-147).

```mermaid
flowchart LR
  C["Candidate contradicts consensus"] --> SC{"Validity screen passed?"}
  SC -->|"no"| RJ["Closed with failed item cited"]
  SC -->|"yes"| Q["Floor queue, ordered by screen weight and stakes"]
  Q --> TH{"Posterior at least t-star?"}
  TH -->|"no"| PK["Parked as lead, revisited on new evidence"]
  TH -->|"yes"| ST["Severe pre-registered test, Part XI"]
  ST -->|"passes"| FD["Candidate or finding"]
  ST -->|"fails"| RJ2["Rejected with the test cited"]
  RJ --> DR["Dissent record kept"]
  RJ2 --> DR
  PK --> DR
```

## X.6 How an agent system becomes the crowd

Agent systems are more conformist than human institutions for three reasons: agents sharing a base model share its priors, so where the consensus is wrong they are wrong together; judges and reward models learn from preference data that reward agreement and fluent confidence (Part VII); and agents do not retire.

**E5 Majority vote on a contested question.** if each of n agents is right with probability p and their errors share a common cause with probability ρ, the majority's error rate tends to:

```math
\Pr(\text{majority wrong}) \;\xrightarrow[n\to\infty]{}\;
\rho\,(1-p) + (1-\rho)\,\mathbf{1}\!\left[p < \tfrac{1}{2}\right]
```

When the truth is unconventional, a consensus-trained model has p below one half, and the vote converges to the wrong answer: Condorcet in reverse. **Adding same-model voters makes a contested error more certain, not less.** MA4.6 gives the exact form.

**E6 Planck dynamics without funerals.** Planck held that new truths win as opponents die out; Azoulay, Fons-Rosen and Graff Zivin (2019) found outsiders' contributions to a field rose after an eminent life scientist's premature death. With resisting share R, replacement time τ and conversion rate κ per unit of evidence e(t):

```math
\frac{dR}{dt} \;=\; -\left(\frac{1}{\tau} + \kappa\,e(t)\right) R,
\qquad
R(t) = R_0\exp\!\left(-\frac{t}{\tau} - \kappa\int_0^{t} e(s)\,ds\right)
```

A frozen evaluator has τ infinite; if also κ = 0, R never falls and the correct idea never wins, whatever the evidence. Science escapes by turnover. An agent system cannot, so it measures κ with planted canaries (DC4-152) and replaces evaluators that do not convert.

## X.7 Part map

The part turns one contested node into a split claim, a screen result, a test threshold, a queue position and a dissent record that survives review. Inputs come from the parts that measure judges and crowds; outputs go to Part XI, which tests and defends what this part keeps alive.

```mermaid
flowchart LR
  VII["Part VII: fluency bias, proper scores"] --> SCR
  VIII["Part VIII: domain-bounded expert weight"] --> SCR
  IX["Part IX: crowds, cascades, authority gradient"] --> PAN
  XII["Part XII: MA4.6, MA4.9, MA4.13, MA4.16"] --> TH
  XIV["Part XIV: INV-07, 15, 25, 27, 28"] --> SPL
  K3["Node with K3 = 1"] --> SPL["Claim split: phenomenon and mechanism"]
  SPL --> SCR["Validity screen S1 to S7"]
  SCR --> TH["Accept-for-testing threshold, E1"]
  PAN["Family-capped panel with n_eff"] --> FQ
  TH --> FQ["Heterodox floor queue"]
  FQ --> BEH["Behaviour under test, E8"]
  BEH --> XI["Part XI: sealed severe test and bundle"]
  FQ --> DR["Dissent record carried by id"]
  DR --> REV["Review and summary stages, E9 and E10"]
  REV --> REQ["Requester report with live dissents"]
  DR --> XVII["Part XVII: dissent_record"]
  XI --> XV["Part XV: DE4-31 to DE4-36"]
```

## X.8 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Consensus position and its roots | Part IV source graph, Part IX panel | X.4 screen, X.6 vote check | consensus.claim, consensus.roots | Consensus strength counted by repetition, not by origins (DC4-INV-20) |
| Contesting candidate, split in two | Dissenting agent, designated dissenter (DC4-158), requester | Screen, Part XI bundle | candidate.phenomenon, candidate.mechanism, candidate.m | A refuted mechanism sinks a real phenomenon (DE4-77) |
| Screen result per item | X.4 | Floor queue order | screen.items.S1 to S7 | Queue ordered by taste or status |
| Threshold inputs c, G, L, α, β | Decision frame (Part II, DC4-INV-19) | E1 | test_threshold.inputs | Threshold set by convention, not by stakes |
| Panel families and error correlation | Part IX, MA4.16 | DC4-149 check | panel.families, panel.rho, panel.n_eff | A same-model majority decides a K3 node |
| Behaviour log per round | Proponent's responses to tests | E8, queue priority | candidate.versions.forbidden_count, candidate.versions.response | A degenerating claim keeps floor capacity (DE4-78) |
| Dissent ids | Dissent registry | Every review stage, Part XI, requester report | stage.dissent_in, stage.dissent_out | A minority dropped in summarisation (DE4-79, DC4-INV-27) |
| Canary set and first-use times | Evaluator test harness | DC4-152 probes | canary.id, canary.first_shown | An evaluator passes memorised canaries (DE4-80) |
| Outcomes of accepted and rejected candidates | Part XI results, later resolution | Floor tuning (DC4-147), Part VII calibration | heterodox_outcomes | Floor tuned on success stories only |

## X.9 Worked case end to end: the 02:00 error spike

The numbers are illustrative; the steps are the contract.

1. **Contest.** Three agents of model family A and the on-call leader hold that a nightly rise in API errors near 02:00 UTC is noise, because no job is scheduled then. A designated dissenter of family B proposes that the rise is real (phenomenon) and is caused by a certificate cache refresh (mechanism). K3 = 1. The record splits the candidate into P and M (DC4-144).
2. **Roots, not voices.** Agent A1 read the scheduler configuration; A2 and A3 cited A1. The consensus has one root, not three (DC4-INV-20, MA4.13). Family A holds three of four panel seats, so its share is capped (MA4.16) and the vote is not deciding evidence (DC4-149).
3. **Screen.** S1 holds (the candidate predicts a higher error rate in the 02:00 window on the next 14 nights; the consensus predicts none), S3 holds (a phenomenon test that needs no mechanism), and no item fails. The candidate passes. One family-A judge had rejected it as "no job runs at 02:00": that is a mechanism argument used against a phenomenon, so the rejection is void under DC4-142 and is logged against that judge.
4. **Threshold.** π0 = 0.05 from the reference class of claimed periodic anomalies in this service. With c = 2, G = 200, L = 20, α = 0.05 and power 0.8, E1 gives t* = (2 + 1) / (160 + 1) = 0.019. Since 0.05 ≥ 0.019, the phenomenon is tested.
5. **Mechanism first refuted.** Before the cache check, the record stores m = 0.4: the share of belief in P that rests on M. The cache configuration shows refreshes at 04:00. M is refuted. By E7 the phenomenon's odds fall by the factor 0.6, from 0.053 to 0.032, so p = 0.031, still above t* (DC4-285).
6. **Phenomenon test.** The test, pass criterion and kill criteria are sealed before the 14 nights of data (Part XI, DC4-INV-29). It passes with likelihood ratio 16: odds 0.505, p = 0.34, status candidate. A family-C agent repeats the analysis from raw load balancer logs, a second root: likelihood ratio 16 again, odds 8.1, p = 0.89.
7. **Mechanism search reopens.** With the phenomenon a candidate, a new mechanism is found: an upstream partner's nightly batch upload at that hour, visible in partner traffic logs. It enters as a new mechanism claim with its own m.
8. **Review.** The dissent record DS-1 passes three review stages by id. Each stage output lists DS-1 until the phenomenon reaches candidate status and the record changes from dissent to candidate (E10). The requester's report states the original consensus, the phenomenon's status and the open mechanism claim.

```mermaid
sequenceDiagram
  participant A as Panel, family A
  participant B as Dissenter, family B
  participant L as Leader
  participant Q as Floor queue
  participant T as Test runner, family C
  participant R as Requester
  A->>L: consensus says noise, one root
  B->>L: phenomenon P and mechanism M, m recorded as 0.4
  L->>Q: screen passed, p 0.05 above t-star 0.019
  Q->>T: check mechanism M
  T-->>Q: M refuted, P odds times 0.6, p 0.031
  Q->>T: sealed phenomenon test, 14 nights
  T-->>Q: pass, likelihood ratio 16, p 0.34
  T-->>Q: replication from a second root, p 0.89
  Q->>L: candidate, new mechanism claim opened
  L->>R: report with consensus, candidate status and open mechanism
```

## X.10 Deeper mechanics

### X.10.1 Phenomenon before mechanism (DC4-INV-28)

A contested claim usually bundles a phenomenon P (the effect is real) with a mechanism M (this is why). M implies P, so P(P) ≥ P(P and M) always: the phenomenon alone is never less probable than the phenomenon with its explanation. The error history keeps repeating is to let evidence against M count fully against P.

**E7 Mechanism-refutation bound.** with m = P(M | P) recorded before the mechanism is tested, evidence e that rules out M, and is otherwise as likely under P without M as under not-P, moves the phenomenon by at most the factor 1 − m:

```math
\Pr(e\mid P) = m\,\Pr(e\mid P,M) + (1-m)\,\Pr(e\mid P,\neg M),
\qquad
\Pr(e\mid P,M) = 0,\ \ \Pr(e\mid P,\neg M) = \Pr(e\mid \neg P)
\;\Rightarrow\;
\mathrm{LR}_P(e) = 1 - m
```

A refutation of a mechanism that carried 40 percent of the belief in an effect costs the effect ln(1/0.6) ≈ 0.51 nats, not its life. When e bears on P directly as well (it also shows the effect absent), its own likelihood ratio for P is graded and recorded separately. m must be recorded before the mechanism test, or a reviewer can raise m after the fact to justify a rejection already made (DC4-285).

History supports the split in both directions, at the level the record is clear. Jenner's cowpox vaccination (1796) was adopted long before immunology could explain it. Aspirin was sold from 1899; John Vane showed in 1971 that it inhibits prostaglandin synthesis. General anaesthesia has been used since the 1840s while its mechanism is still debated. In these cases a large, repeatable effect was accepted without a mechanism. In the Semmelweis and Wegener cases the missing or wrong mechanism was treated as evidence against the effect. The agent keeps the first habit and blocks the second.

| Phenomenon test | What it shows without a mechanism | Limit |
| --- | --- | --- |
| On, off, on | The effect follows the intervention when it is removed and restored | Needs a reversible intervention |
| Dose and response | The effect grows with the amount of the cause | A confounder can share the gradient |
| Blind replication | Observers who do not know the condition still see the effect | Costly; the N-ray lesson |
| Second root | A channel with separate instruments and staff sees it | Roots must be checked, not assumed |

### X.10.2 Crank or unconventional correct: behaviour under test

The screen of X.4 judges a claim's form once. Behaviour under test judges how the claim and its proponent respond across rounds, which is where the two kinds part ways. A sound unconventional claim states predictions before data, survives some tests, concedes failed ones, and when it changes it adds new risky content. A crank claim retreats: after each failure it forbids less, until it forbids nothing.

Content is measured over a fixed battery of agreed test outcomes: F_t is the number of those outcomes that version t of the claim forbids (Popper's empirical content, made countable). The battery is fixed when the claim is screened, so the count cannot be gamed by adding trivial outcomes.

**E8 Content trajectory and behaviour weight.** the retreat index sums the change in content across revisions that followed failed tests; the behaviour weight pools per-round behaviour likelihood ratios, shrunk by their effective count:

```math
\Delta F \;=\; \sum_{t \in \mathcal{T}_{\mathrm{fail}}} \big(F_{t+1} - F_{t}\big),
\qquad
W_{\mathrm{beh}} \;=\; \frac{n_{\mathrm{eff}}}{n}\sum_{t=1}^{n} \ln\frac{\Pr(b_t \mid \text{sound})}{\Pr(b_t \mid \text{crank})}
```

ΔF below zero is Lakatos's degenerating programme at the scale of one claim: it survives by saying less. A claim may narrow after a failure without retreating, if the narrower version adds forbidden outcomes of its own. The behaviour likelihood ratios come only from resolved dissent records in the system's registry; until there are at least `dc4.min_calibration_n` of them, each is 1 and ΔF alone moves queue priority (DC4-286). Neither ΔF nor W_beh rejects a claim: only a failed screen item, test or found error does (DC4-156).

```mermaid
quadrantChart
  title Behaviour of a contested claim under test
  x-axis Shields claim from tests --> Invites tests
  y-axis Content shrinks after failures --> Content holds or grows
  quadrant-1 Sound heterodoxy, test it
  quadrant-2 Bold but shielded, demand the test
  quadrant-3 Retreating crank pattern, back of queue
  quadrant-4 Testable but retreating, watch Delta F
  Adds predictions after a failure: [0.8, 0.8]
  Redefines failure as success: [0.25, 0.2]
  Proposes no test: [0.15, 0.65]
  Narrows without new predictions: [0.75, 0.25]
```

The points are behaviour types, not measured cases. A claim moves across the chart as rounds accumulate, so its position is recomputed after every test.

### X.10.3 Protecting a minority view through review

Review is where minority views die quietly. A dissent can pass the screen and still vanish when a summariser compresses, a reviewer groups it under "fringe objections", or a digest keeps only the majority line. None of these is a rejection, so none cites a test, and DC4-142 never fires.

**E9 Survival through review.** with s stages each dropping an unprotected dissent with probability d_i:

```math
\Pr(\text{dissent reaches the requester}) \;=\; \prod_{i=1}^{s}(1-d_i),
\qquad
d_i = 0.2,\ s = 4:\ \ 0.8^{4} \approx 0.41
```

Even modest loss per stage removes most minority views before the decision. Carrying dissent by id makes d_i zero by construction, and that is checkable.

**E10 Inclusion check per stage.** stage i's output dissent set contains its input set minus closures, and every closure cites a failed test, a found error or a resolution:

```math
D_{\mathrm{out}}^{(i)} \;\supseteq\; D_{\mathrm{in}}^{(i)} \setminus C^{(i)},
\qquad
\forall c \in C^{(i)}:\ \mathrm{cite}(c) \in \mathcal{T}_{\mathrm{failed}} \cup \mathcal{E}_{\mathrm{found}} \cup \mathcal{R}_{\mathrm{resolved}}
```

A merge of two dissents is allowed only when the merged record lists both ids. A reviewer panel for a dissent includes at least one family other than the consensus's, and no family exceeds its capped share (MA4.16). Asch's finding that one dissenting ally sharply cuts conformity is the design reason: the designated dissenter's report stays a separate line in every stage, never folded into a count (DC4-287, DC4-INV-27).

```mermaid
stateDiagram-v2
  [*] --> Open: dissent recorded with id
  Open --> InReview: passed to a stage by id
  InReview --> Open: stage output lists the id
  InReview --> Merged: merge record lists both ids
  Merged --> Open: next stage
  InReview --> Closed: closure cites failed test, found error or resolution
  InReview --> Blocked: id missing from stage output
  Blocked --> InReview: stage output restored
  Open --> Reported: requester report lists id and status
  Closed --> Open: new evidence item reopens it
```

## X.11 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-77 | A reviewer shows the proposed mechanism is physically impossible and marks the whole contested claim rejected, though the phenomenon has its own replicated measurements | The real effect is lost with the bad explanation, as continental drift was before seafloor spreading | Split the record; enter the refutation against the phenomenon with likelihood ratio no stronger than 1 − m, m recorded before the mechanism test; the phenomenon keeps its own status and queue place | DC4-285 |
| DE4-78 | After each failed test the proponent restates the claim more loosely under the same claim id, for example "the effect appears only under conditions not yet identified" | The claim keeps its floor capacity and its age while saying less each round, and drains the floor | Each revision is a new version with its forbidden-outcome count; the failed version is closed citing the test; ΔF below zero over two consecutive failed rounds sends it to the back of the queue; the history stays in the dissent record | DC4-286 |
| DE4-79 | A summariser at the second review stage merges two distinct minority candidates into "a few fringe objections were raised", and the leader's digest drops the line | The requester decides believing the panel was unanimous; a minority that would have passed its test never runs | Dissent travels by id; each stage's output set contains its input set minus cited closures; a merge lists both ids; a stage that breaks inclusion blocks until restored | DC4-287 |
| DE4-80 | The same twelve canaries are used for every evaluator probe, and after a few releases they appear in the evaluator's prompts or fine-tuning data | The evaluator passes the canary check while still rejecting real unconventional answers more often, so DC4-152 certifies a biased judge | At least half of each probe set is fresh canaries, never shown before and kept out of prompts and training data; results on reused canaries alone never clear an evaluator; first-use times are logged | DC4-288 |

## X.12 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-05 No authority bypass | An eminent opponent's verdict enters as evidence with a likelihood ratio (X.3), never as a closure | R |
| DC4-INV-07 Dissent survives | Dissent records with ids, statuses and settling tests (DC4-155), carried through review (E10) | R |
| DC4-INV-11 Independent first | Panel verdicts are recorded before the dissenter's candidate is shown, so the vote check of DC4-149 is not a cascade | R |
| DC4-INV-15 Heterodox floor | Floor capacity (DC4-146), rejection only with a cited failure (DC4-142, DC4-156) | R, A |
| DC4-INV-16 Severe test for heterodoxy | This part labels nothing a finding; it hands screened candidates to Part XI | R |
| DC4-INV-19 Frame first | t* in E1 needs c, G and L from the recorded decision frame | R |
| DC4-INV-20 Roots, not copies | Consensus support is counted by roots of its citation graph (X.9 step 2) | R |
| DC4-INV-25 Family accounting | Votes report n_eff (DC4-149); review panels are family-capped (E10 text, MA4.16) | V |
| DC4-INV-27 No silent drop | Stage inclusion check (E10, DC4-287) | R |
| DC4-INV-28 Phenomenon before mechanism | Split records (DC4-144) and the bound of E7 (DC4-285) | R |
| DC4-INV-29 Sealed kill criteria | Phenomenon tests run only with criteria sealed under Part XI.14 | R |

## X.13 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-141 | On a node with K3 = 1 the record names the consensus position, the contesting candidate, the source of each, and runs the pipeline of X.5 | 2 | MUST | R |
| DC4-142 | A candidate is never rejected for contradicting consensus, authority, a strong prior or the requester; every rejection cites a failed screen item, a failed test or a found error by id (DC4-INV-15) | 1 | MUST | R |
| DC4-143 | The validity screen of X.4 is applied and recorded item by item; it requires a mechanism or a decisive test, never a correct mechanism | 2 | MUST | R |
| DC4-144 | Phenomenon claims and mechanism claims are recorded and judged separately; a failed mechanism does not reject a phenomenon that has its own evidence | 2 | MUST | R |
| DC4-145 | The accept-for-testing threshold t* is computed by E1 from recorded c, G, L, α and β; acceptance for testing is labelled lead and never reported as belief | 3 | MUST | R |
| DC4-146 | At least `dc4.heterodox_floor` of a contested node's evaluation capacity goes to screened heterodox candidates; unused share is released only when the queue is empty, and the release is recorded | 2 | MUST | A |
| DC4-147 | `dc4.heterodox_floor` is changed only on resolved outcomes of both accepted and rejected heterodox candidates, never on success stories alone | 3 | MUST | A |
| DC4-148 | Rejection, persecution or likeness to historical geniuses is entered with likelihood ratio 1 and never counted as evidence for or against a claim | 2 | MUST | V |
| DC4-149 | On a K3 node a majority of agents that share a base model, training data or prompt is never the deciding evidence; the vote reports its estimated error correlation and n_eff | 1 | MUST | V |
| DC4-150 | The agent that produced the consensus answer, or any agent whose earlier output the challenge would invalidate, never adjudicates the challenge alone | 2 | MUST | R |
| DC4-151 | Evaluators on K3 nodes judge candidates rewritten into one neutral format, with source status, fluency cues and the requester's preference hidden wherever the content allows | 3 | MUST | V |
| DC4-152 | Evaluators for contested domains are probed with planted canaries (known-correct unconventional and known-wrong confident answers); an evaluator whose rejection rate on correct unconventional canaries exceeds its rate on correct conventional ones beyond sampling error is replaced on K3 nodes | 2 | MUST | V |
| DC4-153 | Each auxiliary assumption added to save the consensus from an anomaly is logged; when patches outnumber the consensus's new successful predictions, it is marked degenerating and contesting candidates move up the queue | 3 | MUST | R |
| DC4-154 | Anomalies against the consensus are logged with their Bayesian surprise (v3 VIII.3) and never discarded as noise without a recorded check | 2 | MUST | R |
| DC4-155 | Each dissent record (DC4-INV-07) holds the claim, its screen result, the test that would settle it and its status; any summary to the requester states the count of live dissents and the strongest one | 2 | MUST | R |
| DC4-156 | Red flags lower a candidate's queue priority but never reject it alone; a candidate is closed only by a failed screen item, a failed test or a found error | 3 | MUST | R |
| DC4-157 | A judge or reward model trained on consensus or preference labels is never the sole judge of a K3 node (extends DC3-INV-14) | 2 | MUST | V |
| DC4-158 | The agent MAY run a designated dissenter, from a different model family where available, that generates and argues the strongest unconventional candidates on a K3 node | 5 | MAY | R |
| DC4-285 | Before a mechanism is tested, the record stores m, the share of belief in the phenomenon that rests on it; a mechanism refutation lowers the phenomenon's log-odds by no more than ln(1/(1 − m)), unless the refuting evidence also bears directly on the phenomenon and its own likelihood ratio is recorded (E7, DC4-INV-28) | 2 | MUST | R |
| DC4-286 | Every revision of a contested claim after a failed test gets a new version id and its forbidden-outcome count over the battery fixed at screening; the failed version is closed citing the test; a claim with ΔF below zero over two consecutive failed rounds moves to the back of the floor queue (E8) | 3 | MUST | R |
| DC4-287 | Each review, summary or digest stage on a K3 node receives and emits dissent records by id; its output set contains its input set minus closures that each cite a failed test, a found error or a resolution, and a merge lists every merged id (E10, DC4-INV-27) | 2 | MUST | R |
| DC4-288 | At least half of each canary probe set under DC4-152 is canaries never shown to that evaluator and kept out of its prompts and training data; a rejection-rate comparison on reused canaries alone never clears an evaluator | 2 | MUST | V |
