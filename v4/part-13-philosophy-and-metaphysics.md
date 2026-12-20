# DC4 Contract · Part XIII · Philosophy and metaphysics of knowing, testimony and dissent

Contract version 4.1.0 · 2026-12-18

**An agent that gathers facts, trusts experts, weighs dissent and infers causes already acts on answers to old questions (what information is, when testimony may be believed, who is an expert, what a cause is, when belief is permitted); this part makes them explicit so each becomes a checkable behaviour.** v1 PH.1 to PH.12, v2 PH2.1 to PH2.9 and v3 PH3.1 to PH3.10 hold; v1 PH.6 (testimony ratio E6) and v2 PH2.4 (holism) are built on, not restated. Rules DC4-183 to DC4-192, and DC4-297 to DC4-300 added in 4.1.

## PH4.1 What information is

Shannon measured information as uncertainty removed, setting meaning aside. Dretske (*Knowledge and the Flow of Information*, 1981) made it semantic: a signal r carries the information that s is F only if P(F(s) | r, k) = 1 while P(F(s) | k) < 1, with k the receiver's background knowledge; knowledge is belief caused by such information. Floridi's veridicality thesis adds that semantic information is well-formed, meaningful and truthful data, so misinformation is not a kind of information.

**E1 Worth of a source.** A source R is worth the uncertainty about the state S it removes:

```math
H(S) = -\sum_{s} p(s)\log_2 p(s), \qquad I(S;R) = H(S) - H(S \mid R)
```

Content that does not co-vary with the truth has I(S;R) near 0 however long. Dretske's condition is a limit: the nearer P(F(s) | r, k) is to 1 for a kind of claim, the more load a channel carries.

**What it changes.** Retrieved content is data until vetted (Part IV). A source is graded by its past match with the truth for that kind of claim, never by volume or repetition; content found false counts as harm, not zero. Relaying adds no information (MA4.12), so no summary outranks its source (DC4-183).

## PH4.2 Testimony and epistemic dependence

Hume held that trust in testimony is earned by observed conformity between reports and facts and must be weighed against the improbability of what is reported: no testimony establishes a miracle unless its falsehood would be more miraculous than the fact. Reid held that a native principle of veracity in speakers and credulity in hearers makes testimony a basic source, trusted by default and defeated only by reasons. Hardwig ("Epistemic Dependence", 1985) showed the reductionist ideal cannot be met: laypeople and scientists rationally hold beliefs they cannot check, so rationality lies in choosing well whom to depend on.

**E2 Hume's maxim as a threshold.** With prior p for event E, and a witness reporting a true E with probability r and a false one with probability f, E becomes more likely than not only when:

```math
P(E \mid T) > \tfrac{1}{2} \iff \frac{f}{r} < \frac{p}{1-p}
```

For p = 0.001, f must be below r/1000: one reliable source cannot carry an extraordinary claim.

**E3 Relay decay.** If each of k relays passes the report on faithfully with probability q and otherwise emits one unrelated to the truth (rate b):

```math
r_k = q^k r + (1-q^k)\, b, \qquad f_k = q^k f + (1-q^k)\, b, \qquad \frac{r_k}{f_k} \xrightarrow[k\to\infty]{} 1
```

Each hop pulls the ratio toward 1 (v1 IX.6's telephone game, in evidence terms).

```mermaid
flowchart TD
  T["Testimony received"] --> L{"Load-bearing for the decision?"}
  L -- no --> R["Reid default: accept, typed testimony, low weight"]
  L -- yes --> H{"Reliability record for this kind of claim?"}
  H -- no --> A["Acquire a record or a second channel first"]
  H -- yes --> D["Hume: weight r over f, shrink by relay distance E3"]
  D --> X{"Prior below the source error ratio, E2?"}
  X -- yes --> S["Independent corroboration required"]
  X -- no --> U["Use with provenance, DC4-INV-01"]
```

**What it changes.** Reid's default holds only for claims that move no decision; load-bearing testimony gets Hume's treatment, with a reliability record and relay distance (DC4-INV-01, DC4-184). Dependence is recorded, so it can be audited when a trusted source fails.

## PH4.3 Expertise, the novice and the two experts

Goldman ("Experts: Which Ones Should You Trust?", 2001) asked how a novice can choose between disagreeing experts in a domain the novice cannot judge. He listed five sources: (A) the experts' arguments, (B) agreement of other putative experts, (C) appraisals by meta-experts, credentials included, (D) evidence of interests and biases, (E) track records. Track records work because they turn esoteric skill, judgeable only by experts, into exoteric outcomes a novice can check. On (B), agreement counts only with some independence: followers of one guru add nothing.

**E4 Agreement without independence.** If follower F's verdict depends on the truth H only through guru G's:

```math
F \perp H \mid G \;\Longrightarrow\; P(H \mid G, F) = P(H \mid G), \qquad \mathrm{LR}_F = 1
```

Agents sharing a base model, corpus or retrieved source are followers of one guru for many errors. Collins and Evans (*Rethinking Expertise*, 2007) separate interactional expertise (talking a domain) from contributory (doing it); a generalist model often has only the first.

**What it changes.** A generalist weighing an expert (Part VIII) records which of Goldman's sources it used: track record weighs most, credentials set a prior, agreement counts by independent judges, interests discount the ratio, arguments count where exoteric. Fluency is never contributory expertise (DC4-185).

## PH4.4 Paradigms, programmes and protective belts

Kuhn (*The Structure of Scientific Revolutions*, 1962): normal science solves puzzles inside a paradigm that fixes what counts as a problem and an answer; anomalies are tolerated until crisis, and rival paradigms may be partly incommensurable. Lakatos recast theories as research programmes: a hard core held fixed by decision and a protective belt of auxiliary hypotheses that absorbs refutations. A programme is progressive when its changes predict novel facts, some corroborated, and degenerating when it only accommodates facts after the event. Feyerabend (*Against Method*, 1975) argued that every methodological rule has been broken by some advance, and defended proliferation of rivals.

**E5 Progress score of a programme.** The contract's bookkeeping for Lakatos (not his formula), over a review window: N_c novel predictions corroborated, N_f failed, A_post auxiliaries added after the fact:

```math
\Pi(P) = N_c - N_f - \lambda\, A_{\mathrm{post}}, \qquad \lambda \ge 1
```

A falling Π marks degeneration, whether the programme is the consensus or the rival.

**What it changes.** In a contested node (K3 = 1) consensus and rival are judged by trajectory, not current anomaly count, which a young programme always loses (DC4-186). Feyerabend's lesson becomes reserved evaluation capacity (DC4-INV-15, Part X), never acceptance untested (DC4-INV-16).

## PH4.5 Abduction and the best explanation

Peirce gave abduction its form: a surprising fact C is observed; if A were true, C would be a matter of course; hence there is reason to suspect A. He held it to be the only reasoning that introduces new ideas, placed before deduction and induction test them (v1 L.4). Lipton (*Inference to the Best Explanation*) separated the likeliest explanation from the loveliest (scope, mechanism, unification) and argued that loveliness guides likeliness, informing priors and likelihoods. Van Fraassen's bad-lot objection stands: the best explanation considered may be false because the true one was never listed.

**E6 Bad-lot bound.** With considered hypotheses H₁ to Hₙ and catch-all H₀:

```math
P(H^{*} \mid E) \;\le\; 1 - P(H_0 \mid E) - \sum_{i \ne *} P(H_i \mid E)
```

**What it changes.** Loveliness may choose which hypotheses to generate and which test to run; acceptance runs through likelihoods (Part V). A "best explanation" names the lot it beat and the catch-all mass (DC4-187).

## PH4.6 What a cause is

Hume found only constant conjunction, yet also gave a counterfactual definition. Lewis ("Causation", 1973) built on it: e depends on c if the closest worlds without c lack e; pre-emption and overdetermination trouble this, since a backup cause may produce e anyway. Woodward (*Making Things Happen*, 2003) defined causes by manipulation: X causes Y when an intervention on X would change Y, and good generalisations stay invariant under interventions. Pearl formalised interventions and counterfactuals in structural models and ordered causal claims as association, intervention, counterfactual.

**E7 Probability of necessity.** At rung 3, given x and y observed, the chance y would not have happened under x' (Pearl's PN):

```math
\mathrm{PN} = P\big(Y_{x'} = y' \mid X = x,\; Y = y\big)
```

Without further assumptions, rung-2 data give only bounds on PN.

**What it changes.** Regularity is rung 1, manipulability rung 2, structural counterfactuals rung 3, and every causal claim states its rung (DC4-INV-04, Part VI). A failed but-for test is not reported as "x did not cause y" until pre-emption and overdetermination are checked (DC4-188).

## PH4.7 Epistemic injustice

Fricker (*Epistemic Injustice*, 2007) named testimonial injustice, a credibility deficit given to a speaker from identity prejudice, and hermeneutical injustice, a gap in shared concepts that leaves an experience unintelligible. Her remedy, testimonial justice, is to notice prejudice acting on a credibility judgment and correct for it; Medina and others add credibility excess. In agent systems deficits fall on outsiders, unusual formats, non-native phrasing and new agents; excesses go to fluent, credentialed or high-rank voices (the messenger effect of Part X). A hermeneutical gap appears when a schema has no slot for a report, so it is filed as noise.

**E8 Credibility gap of a source group g.**

```math
\Delta_g = \mathbb{E}[\,\text{accuracy} \mid g\,] - \mathbb{E}[\,\text{credibility assigned} \mid g\,]
```

Above 0 is a deficit, below 0 an excess; honest weighting drives both toward 0 as claims resolve.

**What it changes.** Credibility rests only on reliability evidence; origin, style, language, fluency and rank are excluded unless shown to predict accuracy, and Δ_g is audited from the confidence log (DC4-INV-14, DC4-189). A report fitting no category is kept, not discarded.

## PH4.8 The value of dissent

Mill (*On Liberty*, 1859, chapter II) gave four grounds for dissent: the silenced opinion may be true (silencing assumes infallibility); it may hold part of the truth; an uncontested truth is held as prejudice; and its meaning decays into dead dogma. He who knows only his own side of the case knows little of that.

**E9 Deletion is irreversible.** A hypothesis removed from the record has probability 0, and no evidence restores it:

```math
P(H) = 0 \;\Longrightarrow\; P(H \mid E) = \frac{P(E \mid H)\,P(H)}{P(E)} = 0 \quad \forall E
```

The floor `dc4.prior_floor` and DC4-INV-07 keep a minority view alive until evidence, not attrition, resolves it.

**What it changes.** A consensus becomes load-bearing only after a test against its strongest rival in that rival's best form; otherwise it is reported as untested (DC4-190).

## PH4.9 Underdetermination, identifiability and the unknowable

Beyond v2 PH2.4's holism, some questions cannot be settled by obtainable data, some by none. Quine held that rival theories can fit all possible evidence; Laudan and Leplin (1991) replied that empirical equivalence is relative to auxiliaries and instruments, which change. The contract keeps both by classing questions.

**E10 Identifiability, and bounds when it fails.** θ is identifiable when distinct values give distinct data distributions. Otherwise the answer is a set: for a binary outcome seen only on a share P(obs), Manski's worst-case bounds are:

```math
\theta_1 \ne \theta_2 \Rightarrow P_{\theta_1} \ne P_{\theta_2}; \qquad
P(Y{=}1 \mid \mathrm{obs})\,P(\mathrm{obs}) \le P(Y{=}1) \le P(Y{=}1 \mid \mathrm{obs})\,P(\mathrm{obs}) + P(\neg\mathrm{obs})
```

More data of the same kind narrows nothing; only new kinds of data or new assumptions do.

```mermaid
flowchart TD
  Q["Open load-bearing question"] --> O{"Answerable by data obtainable within budget?"}
  O -- yes --> C1["Class 1 obtainable: acquire under Part III"]
  O -- no --> U{"Separable by a new instrument or test?"}
  U -- yes --> C2["Class 2 underdetermined now: design the test"]
  U -- no --> I{"Identifiable in an accepted model class?"}
  I -- no --> C3["Class 3 non-identifiable: report bounds or set"]
  I -- yes --> D{"Decidable by any procedure?"}
  D -- no --> C4["Class 4 undecidable: report unknowable, decide under the set"]
  D -- yes --> C2
```

Class 4 is real: halting is undecidable in general, and facts whose traces were destroyed are unknowable by any agent.

**What it changes.** Each open load-bearing question carries its class; classes 3 and 4 get no acquisition budget and are reported as bounds or a set, the decision made robust across it (DC4-191).

## PH4.10 The ethics of belief

Clifford ("The Ethics of Belief", 1877) held it wrong always, everywhere and for anyone to believe anything on insufficient evidence; his shipowner who stifled doubts was guilty even had the ship come home. James ("The Will to Believe", 1896) replied that when an option is live, forced and momentous and cannot be settled intellectually, our passional nature may lawfully decide, and that "believe truth" and "shun error" are two commands whose balance is a choice.

**E11 Merging of opinions (Blackwell–Dubins, 1962).** If priors P and Q are mutually absolutely continuous, their posteriors on shared data merge almost surely:

```math
P \ll Q \,\wedge\, Q \ll P \;\Longrightarrow\; \sup_{A}\big|P(A \mid \mathcal{F}_n) - Q(A \mid \mathcal{F}_n)\big| \xrightarrow{\text{a.s.}} 0
```

Open minds converge on evidence; a side that assigned zero never does (E9), which grounds DC4-INV-08.

**E12 James's threshold for acting.** On a forced option, with gain U if H is true and loss L if false:

```math
p\,U > (1-p)\,L \iff p > \frac{L}{L+U}
```

This licenses acceptance for testing, not belief: Part X's two-error threshold.

**What it changes.** The agent keeps belief (a finding, needing a severe test, DC4-INV-16), acceptance for action or testing (explicit, reversible where possible, labelled a lead) and suspension apart. Clifford governs what it asserts; James governs what it may try when it must act (DC4-192).

## PH4.11 Credence, utility and the act

Ramsey ("Truth and Probability", 1926) and de Finetti measured degree of belief by the bets a person would accept. Savage (*The Foundations of Statistics*, 1954) proved that preferences over acts that satisfy his axioms are represented by a probability over states and a utility over consequences, with acts ranked by expected utility. Two consequences bind the agent. Belief and value are separate inputs: one credence with two loss functions gives two acts, and one act can come from many credences. A credence that cannot be separated from the act it served tells nothing to a reader with other losses, such as the requester or a later node.

**E13 Coherence (de Finetti's Dutch book).** If an agent's prices for unit bets on A and on not-A sum to 1 + δ with δ > 0, a bookie who sells it both bets gains δ whatever happens:

```math
\text{gain}_{\text{bookie}} = \big(q(A) + q(\neg A)\big) - \big(\mathbb{1}_A + \mathbb{1}_{\neg A}\big) = \delta \quad \text{in every state}
```

Incoherent credences are exploitable for sure, so the ledger's check that the hypothesis set, catch-all included, sums to 1 is a coherence check, not bookkeeping.

**E14 Good's theorem (Good, "On the principle of total evidence", 1967).** For a fixed decision problem, cost-free evidence X never lowers expected utility:

```math
\mathbb{E}_X\Big[\max_{a}\ \mathbb{E}\big[u(a,S) \mid X\big]\Big] \;\ge\; \max_{a}\ \mathbb{E}\big[u(a,S)\big]
```

Equality holds exactly when no outcome of X changes the best act. The theorem is stated for a decision problem: without acts, states and utilities the value of information is undefined, which grounds DC4-INV-19, and evidence that cannot change the act is worth zero to that decision however true it is.

Fantl and McGrath, and Stanley (*Knowledge and Practical Interests*, 2005), argued that whether one knows can depend on what is at stake (pragmatic encroachment). Whatever its merit for the word "knows", the contract does not let stakes move credence. A credence lowered because errors are costly counts the loss twice: once in the probability and once in the threshold.

**E15 Stakes enter once.** With credence p, loss L for acting wrongly and loss U for failing to act when one should:

```math
a^{*} = \mathbb{1}\Big[\,p > \tfrac{L}{L+U}\,\Big], \qquad \frac{\partial p}{\partial L} = \frac{\partial p}{\partial U} = 0
```

Stakes move the threshold and never the credence (DC4-INV-30); otherwise the confidence log (DC4-INV-14) scores the loss function instead of belief.

A strictly proper score (MA4.11 E16) is the bridge between the two: under it, the report that maximises expected score is the credence itself, so the scored number cannot drift toward the act. The linear score rewards reports of 0 or 1, which is reporting the act (DC4-INV-24).

```mermaid
flowchart LR
  EV["Evidence and prior"] --> P["Credence p"]
  FR["Frame: acts, losses L and U, deadline"] --> TH["Threshold L over L plus U"]
  P --> ACT{"p above threshold?"}
  TH --> ACT
  ACT -- yes --> A1["Act, labelled lead if not believed"]
  ACT -- no --> A0["Hold or acquire"]
  P --> LOG["Confidence log, strictly proper score"]
  FR -. "no edge: losses never feed p" .-> P
```

**What it changes.** The frame is recorded before acquisition, the record keeps credence, act and losses as three fields, the credence is computed with no loss term, and scores are strictly proper (DC4-297).

## PH4.12 Origins, copies and time

Reichenbach (*The Direction of Time*, 1956) stated the common cause principle: when two events are correlated and neither causes the other, a common cause screens them off. Two reports that agree because they share an origin are screened off by that origin: given it, the second report says nothing new about the truth. Evidence is therefore individuated by origin, the observation or measurement event, not by document.

**E16 Screening off by a root.** If reports R₁ and R₂ depend on the truth T only through a common origin O:

```math
P(R_1, R_2 \mid O) = P(R_1 \mid O)\,P(R_2 \mid O), \qquad T \perp \{R_1, R_2\} \mid O \;\Rightarrow\; P(T \mid O, R_1, R_2) = P(T \mid O)
```

A claim's support is the number of origins with independent access to the fact (DC4-INV-20). A root is an event: a lab measurement, a sighting, a log write. Two documents citing one dataset share a root; two laboratories calibrated against one faulty standard share a root at the measurement level. The transmission view of testimony holds that testimony passes warrant on but cannot create it; Lackey (*Learning from Words*, 2008) argued that it can sometimes generate knowledge the speaker lacks. The contract needs only what both sides grant: a relay that adds no observation adds no root.

Facts are about states at times. McCarthy and Hayes (1969) named the frame problem: saying what an action changes is easy, licensing the inference that everything else stayed the same is hard, and AI systems handle it with a default of persistence. The persistence of a fact after its as-of time is thus an assumption the agent makes, not something it observed. The half-life prices that assumption; a logged event that could change the state ends the default outright (DC4-298).

**E17 Oldest load-bearing age.** Under Part IV's decay, a fact carrying log-likelihood ratio w when fresh keeps w·2^(−Δ/h) at age Δ with half-life h. If the decision needs at least w_min from it:

```math
w\,2^{-\Delta/h} \;\ge\; w_{\min} \iff \Delta \;\le\; h\,\log_2\!\frac{w}{w_{\min}}
```

DC4-INV-21's cut at Δ = h is the case w = 2·w_min: a fact must carry twice the weight the decision needs to survive one half-life unchecked. Δ runs from the as-of time, when the state held, never from retrieval.

**What it changes.** Roots are traced to events, copies add nothing, and a fact's age is counted from the state it describes, with logged events able to end it early.

## PH4.13 The unlisted, the rung and the real

Shimony's tempered personalism asked that every seriously proposed hypothesis receive a prior high enough to allow its acceptance, and kept a catch-all for the rest. Stanford (*Exceeding Our Grasp*, 2006) pressed the problem of unconceived alternatives: past scientists repeatedly failed to conceive rivals that later evidence favoured. The hypothesis set an agent holds is a sample of the possible, not the possible.

**E18 Catch-all against the leader.** In odds form, with the reference probability of E as the stand-in for the catch-all's likelihood, which no model supplies:

```math
\frac{P(H_0 \mid E)}{P(H^{*} \mid E)} = \frac{P(E \mid H_0)}{P(E \mid H^{*})}\cdot\frac{P(H_0)}{P(H^{*})}, \qquad P(E \mid H_0) \approx P_{\mathrm{ref}}(E)
```

When the leading hypothesis predicts E worse than the base rate does, the catch-all gains on it. With P(H₀) = 0 the ratio is frozen at 0 (E9), so the open set is the condition for being surprised (DC4-INV-22).

Causal claims are modal: they say what would happen under interventions not performed (Woodward). An association says nothing beyond the observed world. Words carry the commitment: "drives", "because" and "would have" assert interventional or counterfactual content. Wording above the evidence rung asserts something unobserved; wording below it withholds something established. Both misreport (DC4-INV-23).

Bogen and Woodward ("Saving the Phenomena", 1988) separated data, the particular records, from phenomena, the stable features the data are evidence for; theories explain phenomena. Hacking (*Representing and Intervening*, 1983) argued that using an entity to intervene on other things is evidence of its reality independent of any theory of it. Both support judging whether an effect is real apart from whether its proposed explanation is right (DC4-INV-28). Part X's cases show the cost of merging the two.

**E19 What a failed mechanism takes away.**

```math
P(\Phi) = P(\Phi \mid M)\,P(M) + P(\Phi \mid \neg M)\,P(\neg M) \;\xrightarrow{\;P(M)\to 0\;}\; P(\Phi \mid \neg M)
```

Refuting mechanism M leaves P(Φ | not-M), which stays high when the evidence for phenomenon Φ did not run through M (replications, direct measurement). Only the share of belief that rested on M is lost.

```mermaid
quadrantChart
  title "Phenomenon evidence and mechanism evidence are judged apart"
  x-axis "Weak phenomenon evidence" --> "Strong phenomenon evidence"
  y-axis "Weak mechanism" --> "Strong mechanism"
  quadrant-1 "Finding with explanation"
  quadrant-2 "Story without effect: test the effect"
  quadrant-3 "Untested or noise"
  quadrant-4 "Real effect, mechanism open"
  "Replicated regression, refuted cause": [0.82, 0.15]
  "Elegant model, one run": [0.2, 0.85]
  "Single anecdote": [0.12, 0.2]
  "Replicated effect, tested cause": [0.85, 0.8]
```

**What it changes.** The catch-all is part of every hypothesis set, wording is held to the rung in both directions, and phenomenon and mechanism keep separate records.

## PH4.14 Many tokens, one voice: lineage, trespass, silence and refutation

Peirce distinguished types from tokens. A thousand answers sampled from one model at one prompt are tokens of one type of judgment: they differ in noise and share the type's systematic errors. The independence that matters for aggregation is independence of errors, so judges are counted by type (family, training lineage), not by token (DC4-INV-25).

**E20 Effective number of families.** With W_f the decisive weight of family f, the inverse Herfindahl count, and the floor a share cap c_fam guarantees:

```math
n_{\mathrm{fam}} = \frac{\big(\sum_{f} |W_f|\big)^2}{\sum_{f} W_f^2}, \qquad \frac{|W_f|}{\sum_g |W_g|} \le c_{\mathrm{fam}}\ \ \forall f \;\Rightarrow\; n_{\mathrm{fam}} \ge \frac{1}{c_{\mathrm{fam}}}
```

The bound holds because the squared shares sum to at most c_fam when no share exceeds it: a cap of 0.5 guarantees at least two effective families.

Ballantyne ("Epistemic Trespassing", *Mind*, 2019) described experts who judge questions in fields where they lack competence; their home-field credibility does not transfer. Zagzebski (*Epistemic Authority*, 2012) defended a pre-emption thesis, on which an authority's belief may replace one's own reasons. The contract rejects pre-emption (DC4-INV-05) and bounds deference by domain: reliability belongs to a pair of person and question class, not to a person (DC4-INV-26).

Grice ("Logic and Conversation", 1975) gave the maxim of quantity: make your contribution as informative as is required. A reader assumes a cooperative summary, so a summary that lists answered concerns and omits an open one implicates that none remains. Omission in a summary asserts by implicature (DC4-INV-27, DC4-300).

Popper held that a theory is scientific only if some possible observation would refute it, and that what counts as refutation must be agreed before the test; otherwise a defender can always save the theory by reading the result again or adding an auxiliary, the move he called a conventionalist twist or stratagem. Sealed kill criteria make refutation a function of the data that a third party can apply (DC4-INV-29).

**E21 Severity of a criterion chosen after the data.** If the claimant may choose among criteria C after seeing the data, the claim fails only if it fails all of them:

```math
P\big(\text{fail} \mid \neg H\big) = P\Big(\bigcap_{c \in C} \text{fail}_c \;\Big|\; \neg H\Big) \;\le\; \min_{c \in C} P\big(\text{fail}_c \mid \neg H\big)
```

Choosing after the data gives at best the severity of the weakest criterion on the menu; sealing restores the severity of the one chosen.

```mermaid
stateDiagram-v2
  [*] --> Raised
  Raised --> Background: not load-bearing, logged
  Raised --> Open: load-bearing
  Open --> Answered: cited item verified to address it
  Open --> Escalated: raised twice or deadline near
  Escalated --> Answered: cited item
  Escalated --> OpenAtDecision: deadline reached
  OpenAtDecision --> Answered: later item
  Answered --> Open: citation found not to address it
  Answered --> [*]
```

No transition leads to deletion: every hand-off carries the Open, Escalated and OpenAtDecision concerns by id.

## XIII.15 Part map

PH4.11 to PH4.14 are this part's deeper mechanics; the map shows what each section takes in and what it hands on.

```mermaid
flowchart LR
  subgraph In["From other parts"]
    II["II decision frame"]
    IV["IV sources, roots, as-of times"]
    V["V ledger and hypothesis set"]
    VI["VI rung of evidence"]
    VII["VII scoring"]
    VIII["VIII expert domain records"]
    IX["IX crowds and concerns"]
    XI["X and XI contested claims, kill criteria"]
  end
  subgraph Here["Part XIII"]
    A["PH4.1 to 4.3 information, testimony, expertise"]
    B["PH4.4 to 4.6 programmes, abduction, cause"]
    C["PH4.7 to 4.10 credibility, dissent, unknowable, belief"]
    D["PH4.11 credence, utility, act"]
    E["PH4.12 origins and time"]
    F["PH4.13 unlisted, rung, real"]
    G["PH4.14 lineage, trespass, silence, refutation"]
  end
  subgraph Out["To other parts"]
    XIV["XIV invariants INV-19 to 30"]
    XV["XV edge cases"]
    XVII["XVII record fields"]
    XVIII["XVIII questions"]
  end
  II --> D
  VII --> D
  IV --> A
  IV --> E
  V --> F
  VI --> B
  VI --> F
  VIII --> A
  VIII --> G
  IX --> G
  XI --> B
  XI --> G
  C --> D
  A --> E
  D --> XIV
  E --> XIV
  F --> XIV
  G --> XIV
  C --> XV
  G --> XV
  D --> XVII
  F --> XVIII
  R["Rules DC4-183 to 192 and DC4-297 to 300"] --- Here
```

## XIII.16 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Decision frame: acts, losses, deadline | II | PH4.11 threshold E15; III value of information | frame.acts, frame.losses, frame.deadline | Credence and act merge; value of information is undefined (E14) |
| Credence with its inputs | V ledger | PH4.11; VII scoring | inference.posterior, inference.inputs | Stakes leak into belief (DE4-89) |
| Act chosen and its threshold | III, XI | Report; decision record | decision.act, decision.threshold | A precaution is read as a verdict downstream (DE4-95) |
| Root set of each claim | IV | PH4.12 E16; DC4-INV-20 | claim.roots | Copies counted as confirmations |
| As-of time and logged events | IV | PH4.12 E17; DC4-298 | fact.asof, fact.expired_by | A stale fact bears load (DE4-90) |
| Hypothesis set with catch-all | V | PH4.13 E18; DC4-299 | hypotheses, catch_all.p | The world is treated as closed (E9) |
| Evidence rung and wording rung | VI | PH4.13; report check | claim.rung, claim.wording_rung | The requester acts on an effect not shown, or ignores one shown |
| Phenomenon and mechanism records | X | PH4.13 E19 | phenomenon.status, mechanism.status | A real effect is discarded with its explanation |
| Family and lineage tags | IX, XVI | PH4.14 E20 | judge.family, judge.lineage | One lineage's error decides alone |
| Expert domain records | VIII | PH4.3; PH4.14 | expert.domain, expert.domain_version | Trespass weighted as expertise |
| Concern ledger | IX | PH4.14; every summary | concern.id, concern.status | An open concern is implied closed (DE4-92) |
| Sealed kill criteria | XI, XVIII vault | PH4.14 E21 | test.kill_criteria, test.sealed_at | Any result is read as consistent |
| Question class (PH4.9) | This part | III budget; report | requirement.class | Budget spent on the unknowable |

Field names are indicative; Part XVII holds the schemas.

## XIII.17 Worked case end to end

A node asks whether to quarantine batch 41 of battery packs after field complaints. The owner is the operations lead; the deadline is 72 hours. The card has K1 = 1 (no fresh test), K4 = 1 (cause inferred) and K5 = 1 (complaints may be copies).

1. **Frame first (DC4-INV-19).** Acts: quarantine (a false quarantine costs L = 2 units) or ship (shipping a defective batch costs U = 10). By E15 the threshold is 2/12 = 0.167. The frame is sealed before any search. Firmware faults would need a different act (a rollback), so they open a second decision with its own frame rather than stretching this one.
2. **Roots (DC4-INV-20).** The prior from the supplier record in the case file is 0.05, logit −2.944. Six complaints trace to two roots: five copy one forum thread, one is a warranty claim. With likelihood ratio 3 per root, the log-odds become −2.944 + 2 ln 3 = −0.747, so P(H1 defective cells) = 0.32. Counting six sources would give −2.944 + 6 ln 3 = 3.648, P = 0.97.
3. **Time (DC4-INV-21, DC4-298).** A lab report favouring the cells (ratio 1/4) is 120 days old with a 30-day half-life, weight 2^(−4) = 0.0625, worth −0.087 in log-odds. A firmware release logged 10 days ago ends its persistence outright, so it counts 0 and a re-test is ordered.
4. **Open set (DC4-INV-22).** H1 defective cells 0.32, H2 installer error 0.30, H3 firmware fault 0.30, catch-all 0.08, summing to 1 (E13).
5. **Families (DC4-INV-25).** Three reviewer agents of one family back H1; a log-analysis tool of another family backs H3. By E20 that is two effective families in disagreement, not a three-to-one majority.
6. **Domain (DC4-INV-26).** A battery chemist with 40 resolved chemistry claims gives ratio 2 for H1 on cell evidence; the remark that firmware cannot matter is outside the record and gets generalist weight. H1's odds go from 0.32/0.68 = 0.47 to 0.95, so P(H1) = 0.49, the others renormalised.
7. **Concern (DC4-INV-27).** A generalist's note that complaints cluster at one installer stays open by id and goes to the owner.
8. **Sealed test (DC4-INV-29).** Twenty retained cells under the standard cycle test: H1 refuted if at most 1 fails, supported if 4 or more fail, 2 or 3 inconclusive with 20 more cells. Sealed before the cells are pulled.
9. **Act and belief apart (DC4-INV-30).** P(H1) = 0.49 exceeds 0.167, so the batch is quarantined, while H1 stays a lead, not a finding. The report reads: quarantine now; P(defective cells) = 0.49; installer concern open; test verdict due in 48 hours.

```mermaid
sequenceDiagram
  participant O as "Owner"
  participant L as "Leader"
  participant K as "Ledger and checker"
  participant R as "Reviewers family A"
  participant T as "Log tool family B"
  participant X as "Chemist"
  participant B as "Lab"
  O->>L: Quarantine batch 41? Deadline 72 h
  L->>K: Frame with L 2, U 10, threshold 0.167
  K-->>L: Frame sealed before first query
  L->>K: Six complaints, two roots, prior 0.05
  K-->>L: P of H1 is 0.32, not 0.97
  L->>K: Lab report as-of 120 days
  K-->>L: Expired by logged firmware release, weight 0
  L->>R: Independent verdicts
  R-->>K: Three tokens for H1, one family
  L->>T: Log analysis
  T-->>K: Firmware pattern, family B
  L->>X: Briefed consult on cell chemistry
  X-->>K: Ratio 2 for H1, firmware remark outside domain
  L->>B: Kill criteria sealed, then 20 cells pulled
  L->>O: Quarantine at 0.49, H1 a lead, installer concern open
```

## XIII.18 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-89 | The cost of a wrong "safe" verdict on a release rises, and agents lower their stated probability that it is safe from 0.9 to 0.7 with no new evidence | The confidence log mixes stakes with belief and calibration audits score the loss function; the threshold also rose, so stakes count twice and a safe release is held | Recompute the credence with losses fixed; a credence that moves when only losses move is void; stakes change only the threshold of E15 (DC4-INV-30, DC4-INV-24) | DC4-297 |
| DE4-90 | A vetted fact about a service's rate limit is 10 days old with half-life 90 days (weight 0.93), but the ledger logged a major release of that service 3 days ago | Time-based freshness passes the fact; the release changed the limit; jobs are sized to a limit that no longer holds | The logged event ends the persistence default (PH4.12): the fact expires at the event and is re-checked before it bears load (DC4-INV-21) | DC4-298 |
| DE4-91 | A reviewer proposes H4; the tool carves its prior out of the catch-all and sets the catch-all to 0 because "everything is now listed" | The set closes silently; no later evidence can favour an unlisted cause (E9); normalisation hides the misfit | H4 takes mass from the catch-all only, which keeps at least `dc4.prior_floor`; the carve-out is logged with masses before and after (DC4-INV-22) | DC4-299 |
| DE4-92 | A hand-off summary reads "Concerns addressed: sample size, weekend data" and says nothing of a third concern, vendor lock-in, never answered | By the maxim of quantity the reader infers no concern is open; the decision ships with an open load-bearing concern | Summaries list open concerns by id, or state "open concerns: none" only after the checker confirms the ledger has none (DC4-INV-27) | DC4-300 |

## XIII.19 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-04 Rung stated | PH4.6 places regularity, manipulation and counterfactual on rungs 1 to 3 (DC4-188) | R, V |
| DC4-INV-07 Dissent survives | PH4.8 E9: deletion is irreversible, so no hypothesis leaves but by a cited test (DC4-190) | R |
| DC4-INV-08 Evidence moves positions | E11: open minds merge on evidence; a zero prior never moves | R |
| DC4-INV-15 Heterodox floor | PH4.4 judges programmes by trajectory; PH4.7 bases credibility on reliability only (DC4-186, DC4-189) | R, A |
| DC4-INV-16 Severe test for heterodoxy | PH4.10 keeps belief, which needs a severe test, apart from acceptance for testing (DC4-192) | R |
| DC4-INV-19 Frame first | PH4.11 E14: value of information exists only relative to a decision problem | R |
| DC4-INV-20 Roots, not copies | PH4.12 E16: an origin screens off its copies | R |
| DC4-INV-21 Freshness bound | PH4.12 E17 and event expiry (DC4-298) | R |
| DC4-INV-22 Open hypothesis set | PH4.13 E18 and carve-out discipline (DC4-299) | R |
| DC4-INV-23 Rung honesty | PH4.13: wording carries a modal commitment, held to the rung in both directions | A |
| DC4-INV-24 Proper scoring only | PH4.11: a strictly proper score keeps the report equal to the credence | V |
| DC4-INV-25 Family accounting | PH4.14 E20: judges counted by type, not token | R |
| DC4-INV-26 Domain-bounded deference | PH4.14: reliability belongs to person and question class | R |
| DC4-INV-27 No silent drop | PH4.14: omission asserts by implicature (DC4-300) | R |
| DC4-INV-28 Phenomenon before mechanism | PH4.13 E19 | R |
| DC4-INV-29 Sealed kill criteria | PH4.14 E21 | R |
| DC4-INV-30 Act and believe apart | PH4.11 E15 (DC4-297) | V |

## XIII.20 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-183 | Content supports a load-bearing fact only after vetting; a source's weight comes from its truth record for the kind of claim, never volume or repetition; no summary outranks its source | 2 | MUST | A |
| DC4-184 | Default trust MAY be given only to testimony that moves no decision; load-bearing testimony carries a reliability record and relay distance, its ratio shrunk by E3 | 2 | MUST | R |
| DC4-185 | A generalist weighing an expert it cannot check records which of Goldman's sources it used; credentials set only a prior, agreement counts by independent judges, fluency never counts | 3 | MUST | R |
| DC4-186 | In a contested node every live programme, the consensus included, carries its progress score inputs (E5); none is judged on anomaly count alone | 3 | MUST | R |
| DC4-187 | A best explanation names the hypotheses it was compared with and the catch-all mass (E6); explanatory appeal never replaces likelihoods in acceptance | 2 | MUST | R |
| DC4-188 | A causal claim names its rung; a negative causal claim from a failed but-for test is checked for pre-emption and overdetermination before it is reported | 2 | MUST | V |
| DC4-189 | Credibility depends only on reliability evidence; features with no shown link to accuracy are excluded; each group's gap (E8) is audited every review period | 2 | MUST | A |
| DC4-190 | A consensus is load-bearing only after a recorded test against its strongest rival, else reported untested; no hypothesis leaves the record but by a cited test or error | 2 | MUST | R |
| DC4-191 | Every open load-bearing question is classed (PH4.9); no acquisition budget is spent on non-identifiable or undecidable questions, which are reported with bounds or as a set | 3 | MUST | R |
| DC4-192 | Reports keep belief, acceptance for testing or action, and suspension apart; acting on an accepted but unbelieved hypothesis is explicit, reversible where possible, and labelled a lead | 2 | MUST | R |
| DC4-297 | A stated credence is computed from evidence and prior alone; the act threshold is recorded beside it from the frame's losses; a verifier re-runs the credence with the losses changed, and a credence that moves is void (DC4-INV-30) | 2 | MUST | V |
| DC4-298 | A fact whose state a logged event could change (a release, a policy or price change, a change of office holder) expires at that event whatever its half-life, and is re-checked before it bears load (DC4-INV-21) | 2 | MUST | R |
| DC4-299 | A hypothesis added to a set takes its prior from the catch-all, never from listed hypotheses without a cited item; the catch-all keeps at least `dc4.prior_floor`; masses before and after are logged (DC4-INV-22) | 3 | MUST | R |
| DC4-300 | Every summary, hand-off and report lists the open load-bearing concerns by id, or states that none are open only after the checker confirms it; silence about concerns never stands for none (DC4-INV-27) | 2 | MUST | R |
