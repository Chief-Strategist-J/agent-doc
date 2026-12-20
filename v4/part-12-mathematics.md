# DC4 Contract · Part XII · Mathematics of information, expertise and inference

Contract version 4.1.0 · 2026-12-18

**Twelve results carry v4's mathematics: why information value is not additive, when to leave a source, what dependent evidence is worth, how to weigh an expert, why crowds fix noise but not shared bias, how to pool probabilities, what an intervention means, where thresholds come from, how herds form, which scores cannot be gamed, and why no relay adds information about the truth.** Each is derived far enough to recompute from recorded inputs. v1 MA.1 to MA.10, v2 MA2.1 to MA2.8 and v3 MA3.1 to MA3.10 hold and are cited, not repeated. Rules DC4-173 to DC4-182, and DC4-293 to DC4-296 added in 4.1.

```mermaid
flowchart TD
  A1["MA4.1 EVPI, EVSI, non-submodularity"] --> ACQ["What to acquire"]
  A2["MA4.2 Marginal value theorem"] --> ACQ
  A3["MA4.3 n_eff and dependent pooling"] --> POOL["How much the evidence is worth"]
  A4["MA4.4 Beta reputation"] --> POOL
  A7["MA4.7 Log-odds pooling, extremising"] --> POOL
  A5["MA4.5 Diversity prediction"] --> CROWD["When many agents beat one"]
  A6["MA4.6 Correlated Condorcet"] --> CROWD
  A10["MA4.10 Cascades"] --> CROWD
  A8["MA4.8 Backdoor and do-calculus"] --> INF["What the evidence licenses"]
  A9["MA4.9 Two-error threshold"] --> INF
  A11["MA4.11 Proper scoring"] --> CAL["Honest confidence"]
  A12["MA4.12 Data processing inequality"] --> RELAY["Handoffs never add truth"]
```

## MA4.1 Value of information is not additive

**E1 EVPI and EVSI.** v1 MA.8 defines VOI. With actions a, state θ, observation y and utility U, the expected value of perfect and of sample information are:

```math
\mathrm{EVPI} = \mathbb{E}_{\theta}\Big[\max_a U(a,\theta)\Big] - \max_a \mathbb{E}_{\theta}\,U(a,\theta) \;\ge\; 0,
\qquad
\mathrm{EVSI}(y) = \mathbb{E}_{y}\Big[\max_a \mathbb{E}[U(a,\theta)\mid y]\Big] - \max_a \mathbb{E}\,U(a,\theta)
```

Non-negativity is Jensen's inequality: the maximum is convex, so the expected maximum is at least the maximum of expectations. EVSI ≤ EVPI because y is a garbling of θ: by the tower rule, E_y[max_a E[U | y]] ≤ E_y[E[max_a U | y]] = E_θ[max_a U]. More generally, the value of an observation is a convex function of the posterior it induces, which is the content of Blackwell's ordering of experiments.

**E2 Joint value of interacting facts.** Value is not submodular. Let θ = X xor Y with X and Y fair independent bits, and the agent must guess θ, scoring 1 if right. Alone, X tells nothing about θ, and neither does Y:

```math
\mathrm{VOI}(X) = \mathrm{VOI}(Y) = 0,
\qquad
\mathrm{VOI}(X,Y) = 1 - \tfrac{1}{2} = \tfrac{1}{2} \;>\; \mathrm{VOI}(X) + \mathrm{VOI}(Y)
```

The gain from Y grows once X is known, so a greedy rule that buys the single fact with the highest myopic VOI never buys either. Diagnosis (two symptoms that matter only together), security (two log lines innocent alone) and debugging (two interacting settings) have this shape (DC4-173, Part III).

## MA4.2 When to leave a source: the marginal value theorem

**E3 Marginal value theorem.** Charnov's marginal value theorem (1976) treats each source as a patch. Staying t in a patch yields cumulative value g(t), concave as the easy finds run out; moving to a new source costs switching time τ. The long-run rate and its maximum are:

```math
R(t) = \frac{g(t)}{\tau + t},
\qquad
R'(t^{*}) = 0 \;\Longleftrightarrow\; g'(t^{*}) = \frac{g(t^{*})}{\tau + t^{*}} = R^{*}
```

Leave when the marginal yield of the current source falls to the best average rate achievable across sources. Two corollaries follow: a larger τ (an expensive switch, such as a new expert or a gated database) means staying longer; a richer environment (higher R*) means leaving sooner. g is measured in VOI-weighted load-bearing facts, not in documents read, or the agent forages for volume (DC4-174).

## MA4.3 Dependent evidence and the effective number of sources

**E4 Effective number of sources.** Let n estimates each have variance σ² and pairwise correlation ρ. The variance of their mean, and the equivalent count of independent sources, are:

```math
\mathrm{Var}(\bar x) = \frac{\sigma^2}{n^2}\Big(n + n(n-1)\rho\Big) = \frac{\sigma^2}{n}\big(1 + (n-1)\rho\big) \equiv \frac{\sigma^2}{n_{\mathrm{eff}}},
\qquad
n_{\mathrm{eff}} = \frac{n}{1 + (n-1)\rho} \;\xrightarrow[n\to\infty]{}\; \frac{1}{\rho}
```

**E5 Pooled discriminability.** For likelihood ratios: if the n log-LR items are jointly Gaussian with common mean shift μ between hypotheses and covariance Σ = σ²((1 − ρ)I + ρ11ᵀ), the optimal combined discriminant is 1ᵀΣ⁻¹x, and by Sherman–Morrison 1ᵀΣ⁻¹1 = n / (σ²(1 + (n − 1)ρ)). The pooled discriminability is therefore n_eff times that of one item:

```math
d'^{\,2}_{\mathrm{pooled}} = \mu^{2}\,\mathbf{1}^{\top}\Sigma^{-1}\mathbf{1} = n_{\mathrm{eff}}\, d'^{\,2}_{1},
\qquad
\ln \mathrm{LR}_{\mathrm{pooled}} \approx \frac{n_{\mathrm{eff}}}{n}\sum_{i=1}^{n} \ln \mathrm{LR}_i
```

At the default `dc4.source_corr_default` of 0.5, no number of sources is worth more than two independent ones. This is DC4-INV-02 in arithmetic, and why citation laundering works: one source becomes apparent many (DC4-175, Part IV).

## MA4.4 Beta reputation and expert weight

**E6 Beta reputation.** An expert's reliability r in one domain has prior `dc4.expert_prior` Beta(α0, β0). After s correct and f incorrect resolved claims, conjugacy gives:

```math
r \mid s,f \sim \mathrm{Beta}(\alpha_0 + s,\ \beta_0 + f),
\qquad
\mathbb{E}[r] = \frac{\alpha_0 + s}{\alpha_0+\beta_0+s+f},
\qquad
\mathrm{LR}_{\mathrm{verdict}} = \frac{\mathbb{E}[r]}{1-\mathbb{E}[r]}
```

The likelihood ratio uses the posterior mean because P(verdict correct | data) = ∫ r p(r | data) dr. With 9 of 10 right under Beta(1, 1): Beta(10, 2), mean 0.833, LR 5, weight ln 5 ≈ 1.61 nats; the mean clears `dc4.expert_min_reliability` (0.7), but the 5 percent quantile is 0.64, so ten resolved claims (`dc4.expert_min_track`) still leave real doubt: the weight is reported with its interval, and a high-stakes node may use the quantile in place of the mean. Where verdicts are asymmetric, sensitivity and specificity get separate Betas and LR⁺ = sens / (1 − spec). Each domain has its own Beta: a record in cardiology says nothing about tax law, and pooling domains is the halo error in arithmetic form (DC4-176, Part VIII).

## MA4.5 Diversity prediction: crowds fix noise, not shared bias

**E7 Diversity prediction.** For estimates s_i of θ with crowd mean c, write s_i − θ = (s_i − c) + (c − θ), square, and average over i. The cross term vanishes because the deviations from c sum to zero:

```math
(c-\theta)^2 \;=\; \frac{1}{n}\sum_{i}(s_i-\theta)^2 \;-\; \frac{1}{n}\sum_{i}(s_i-c)^2
```

**E8 Shared-bias floor.** Crowd error equals average error minus diversity (the equal-weight case of v3 MA3.9). The identity hides where diversity comes from. Model each error as shared bias b plus noise with variance σ² and pairwise correlation ρ:

```math
\mathbb{E}\big[(c-\theta)^2\big] \;=\; b^{2} + \sigma^{2}\Big(\rho + \frac{1-\rho}{n}\Big) \;\xrightarrow[n\to\infty]{}\; b^{2} + \rho\,\sigma^{2}
```

Averaging removes only the independent part of the noise. The shared bias b, which is exactly the consensus error of Part X, survives any crowd size. Hong and Page's "diversity trumps ability" result rests on strong conditions that have been disputed; v4 uses only the identity and this floor (DC4-177, Part IX).

## MA4.6 Condorcet with correlated voters

**E9 Independent Condorcet bound.** With n independent voters each right with probability p > 1/2, Hoeffding's inequality (v2 MA2.7) bounds the majority's error:

```math
\Pr(\text{majority wrong}) \;\le\; \exp\!\Big(-2n\big(p-\tfrac12\big)^{2}\Big)
```

**E10 Correlated Condorcet limit.** Now let voters share a latent competence: p_latent ~ Beta(a, b) with mean p, and given p_latent votes are independent. Pairwise vote correlation is ρ = 1 / (a + b + 1). By the law of large numbers the share of correct votes converges to p_latent, so:

```math
\lim_{n\to\infty}\Pr(\text{majority right}) \;=\; \Pr\big(p_{\mathrm{latent}} > \tfrac12\big) \;=\; 1 - I_{1/2}(a,b),
\qquad a = p\Big(\frac{1}{\rho}-1\Big),\ \ b = (1-p)\Big(\frac{1}{\rho}-1\Big)
```

where I is the regularised incomplete beta function. At p = 0.7, independent voters give 0.95 with n = 15, but at ρ = 0.2 the limit with infinitely many voters is 0.82, and at ρ = 0.1 it is 0.90. At p = 0.45 and ρ = 0.2 the limit is 0.41, while 101 independent voters would give 0.16: correlation hurts the majority when it is competent and cushions it when it is not, and in both cases the vote stops learning from extra voters. Same-model agents have high ρ by construction (DC4-177).

## MA4.7 Log-odds pooling and extremising

**E11 Log-odds pooling.** k experts share a prior π0 and hold conditionally independent private evidence e_i, each reporting p_i = P(H | e_i). Bayes' rule in log-odds gives the exact pooled posterior:

```math
\mathrm{logit}\,P(H\mid e_1,\dots,e_k) \;=\; \mathrm{logit}\,\pi_0 + \sum_{i=1}^{k}\big(\mathrm{logit}\,p_i - \mathrm{logit}\,\pi_0\big)
```

Three independent experts at 0.8 from π0 = 0.5 pool to logit 3 ln 4, or 0.985; the arithmetic mean, 0.8, discards two-thirds of the evidence. Had they seen the same evidence, 0.8 would be right. Writing the general pool as logit p̂ = logit π0 + a · mean_i(logit p_i − logit π0), the exponent a runs from 1 (fully shared evidence) to k (fully independent), and by MA4.3 the natural estimate is a ≈ n_eff. That is why `dc4.extremize_a` defaults to 1 and is raised only when the evidence overlap is estimated and validation on resolved questions agrees, as the forecasting-tournament literature found. Logarithmic pooling is also externally Bayesian (pooling then updating equals updating then pooling, Genest and Zidek), which linear pooling is not (DC4-178).

## MA4.8 Backdoor adjustment and the do-calculus

**E12 Truncated factorisation and backdoor.** In a causal model with graph G, an intervention do(x) deletes the mechanism of X and keeps every other factor (the truncated factorisation):

```math
P(v \mid do(x)) \;=\; \prod_{i:\,V_i \notin X} P(v_i \mid pa_i)\Big|_{X=x},
\qquad
P(y \mid do(x)) = \sum_{z} P(y \mid x,z)\,P(z)
```

**E13 Rules of the do-calculus.** The second form holds when Z meets the backdoor criterion: no element of Z descends from X, and Z blocks every path from X to Y that starts with an arrow into X. For the graph Z → X, Z → Y, X → Y it follows in one line from the truncated factorisation, and comparing it with P(y | x) = Σ_z P(y | x, z) P(z | x) shows the whole confounding bias lives in the difference between P(z) and P(z | x). Pearl's three rules generalise this. With G with arrows into X removed written G_X̄, and with arrows out of Z removed G_Z̲:

```math
\begin{aligned}
&\text{R1: } P(y\mid do(x),z,w) = P(y\mid do(x),w) &&\text{if } (Y \perp Z \mid X,W)_{G_{\overline{X}}}\\
&\text{R2: } P(y\mid do(x),do(z),w) = P(y\mid do(x),z,w) &&\text{if } (Y \perp Z \mid X,W)_{G_{\overline{X}\underline{Z}}}\\
&\text{R3: } P(y\mid do(x),do(z),w) = P(y\mid do(x),w) &&\text{if } (Y \perp Z \mid X,W)_{G_{\overline{X}\,\overline{Z(W)}}}
\end{aligned}
```

where Z(W) is the set of Z-nodes that are not ancestors of any W-node in G_X̄. The rules are complete (Shpitser and Pearl; Huang and Valtorta, 2006): if they cannot remove every do, the effect is not identifiable from observational data, and the agent must say so or run an experiment. Part VI's rules govern use.

## MA4.9 Two-error thresholds from losses

**E14 Bayes decision cutoff.** For hypotheses H1 and H0 with prior π = P(H1), loss L_FA for accepting H1 falsely and L_miss for rejecting it falsely, the expected loss of accepting given data x is L_FA P(H0 | x), of rejecting L_miss P(H1 | x). Accept when the second exceeds the first:

```math
\frac{P(x\mid H_1)}{P(x\mid H_0)} \;\ge\; k^{*} = \frac{1-\pi}{\pi}\cdot\frac{L_{FA}}{L_{\mathrm{miss}}}
\quad\Longleftrightarrow\quad
P(H_1\mid x) \;\ge\; \frac{L_{FA}}{L_{FA}+L_{\mathrm{miss}}}
```

By the Neyman–Pearson lemma the likelihood-ratio test is the most powerful at any false-alarm rate, so the only free choice is the cutoff, and losses and prior fix it. A convention such as p below 0.05 is someone else's loss ratio for another problem. Part X E1 (accept for testing) and Part XI E5 (act) are this result with the losses of those decisions (DC4-179).

## MA4.10 Information cascades

**E15 Cascade probabilities.** Following Bikhchandani, Hirshleifer and Welch (1992): agents act in sequence on a binary state, each with a private signal of accuracy q > 1/2 worth ℓ = ln(q / (1 − q)) in log-odds, and each sees earlier actions only. Ties are broken here by the agent's own signal. An action that reveals its signal carries weight ℓ. Once one action leads by two, the public log-odds 2ℓ exceed any single private signal, so every later agent imitates and reveals nothing:

```math
\Pr(\text{no cascade after } 2m \text{ agents}) = \big(2q(1-q)\big)^{m},
\qquad
\Pr(\text{wrong cascade}) = \frac{(1-q)^{2}}{q^{2}+(1-q)^{2}}
```

The second follows because each pair of agents starts a right cascade with probability q², a wrong one with (1 − q)², and resets otherwise. At q = 0.6 the whole sequence locks onto the wrong answer 31 percent of the time; at q = 0.7, 16 percent; and no later evidence enters, because later private signals are never revealed. The cure is structural: agents share their signals (log-odds with provenance), not their verdicts, so evidence accumulates instead of freezing, and judgments are formed before seeing others' (DC4-INV-11, DC4-180).

```mermaid
stateDiagram-v2
  [*] --> Balanced
  Balanced --> LeadOne: action follows own signal
  LeadOne --> Balanced: next action differs
  LeadOne --> Cascade: next action agrees, lead of two
  Cascade --> Cascade: later agents imitate, signals hidden
  Cascade --> Balanced: public release of private signals
```

## MA4.11 Proper scoring rules

**E16 Savage characterisation.** A score S(p, ω) for forecast p and outcome ω is strictly proper when the forecaster maximises expected score only by reporting its true belief q. Savage's characterisation, in the form of Gneiting and Raftery, is that S is proper exactly when, for a convex G:

```math
S(p,\omega) = G(p) + \big\langle \nabla G(p),\ \delta_\omega - p \big\rangle,
\qquad
\mathbb{E}_{\omega\sim q}\,S(p,\omega) = G(p) + \langle\nabla G(p),\, q-p\rangle \;\le\; G(q)
```

The inequality is the supporting-tangent property of convex G. G(p) = Σ p_i ln p_i gives the log score ln p_ω; G(p) = Σ p_i² − 1 gives the Brier score of v1 MA.9 up to sign. For more than two outcomes, the log score is the only proper score that depends on the probability given to the realised outcome alone (locality, Bernardo 1979). The linear score S = p_ω is improper: its expected value Σ q_i p_i is maximised by putting all mass on the most likely outcome, so it trains overconfidence. Selecting or rewarding agents with an improper score teaches them to lie about their confidence (DC4-181, Part VII).

## MA4.12 Relaying cannot add information about the truth

**E17 Data processing inequality.** Let truth T, a first agent's knowledge X and a relay's output Y form a Markov chain T → X → Y: the relay sees T only through X. Expand I(T; X, Y) by the chain rule both ways:

```math
I(T;X) + I(T;Y\mid X) \;=\; I(T;X,Y) \;=\; I(T;Y) + I(T;X\mid Y),
\qquad
I(T;Y\mid X) = 0 \;\Rightarrow\; I(T;Y) \le I(T;X)
```

**E18 Relay decay.** Equality holds only when Y is a sufficient statistic of X for T. Along a chain of k handoffs, information about the truth is non-increasing. For binary claims passed through hops that each flip with probability ε, the end-to-end flip rate and remaining capacity (v3 IX.1) are:

```math
\varepsilon_k = \frac{1 - (1-2\varepsilon)^{k}}{2},
\qquad
C_k = 1 - H_2(\varepsilon_k) \;\xrightarrow[k\to\infty]{}\; 0
```

At ε = 0.05, five hops give ε_5 ≈ 0.20 and capacity falls from 0.71 to about 0.27 bits. This is v1 IX.6's telephone game as a theorem. A summary, a consensus statement or a relay may be more confident than its source only by error; the only way to gain information is to go back to T or to a fresh observation of it (DC4-INV-01, DC4-182).

## MA4.13 Counting roots on a citation graph

Version 4.1 adds four results that the new invariants rest on: MA4.13 for DC4-INV-20, MA4.14 for DC4-INV-21, MA4.15 for DC4-INV-24 and DC4-INV-30, and MA4.16 for DC4-INV-25. Each states a result and the idea of its proof. Together they are this part's deeper mechanics; XII.4 shows how they compose.

Sources and reports form a directed graph: an edge u → v means v took the claim from u (cites, copies, summarises). MA4.3 corrects for dependence when only a correlation is known. When the graph itself is known, support can be counted exactly, by origins.

**E19 Roots of a claim.** condense every strongly connected component of the graph to one node; on the condensed graph, the roots of a report s are its ancestors, s included, with no parent, and a claim c reported by the set S(c) has root count:

```math
\mathrm{roots}(s) = \{\,u \in \mathrm{anc}^{*}(s) : \mathrm{indeg}(u) = 0\,\},
\qquad
R(c) = \Big|\bigcup_{s \in S(c)} \mathrm{roots}(s)\Big|
```

*Result and proof idea.* The condensation of any directed graph is acyclic (a standard result: a cycle among components would merge them into one component), so roots exist and are well defined even when sources cite each other in a loop. A loop with no outside parent is one root, and it is typed assertion unless a member holds an observation: circular reporting yields at most one origin. Tarjan's algorithm finds the components in O(V + E), and one pass in topological order propagates root sets as bit sets.

**E20 Root coverage is submodular.** the number of distinct roots covered by a set A of sources is a coverage function, so the marginal gain of a source never grows as more sources are held, and greedy acquisition is near-optimal:

```math
f(A) = \Big|\bigcup_{s \in A}\mathrm{roots}(s)\Big|,
\qquad
f(A\cup\{s\}) - f(A) \;\ge\; f(B\cup\{s\}) - f(B)\ \ \text{for } A \subseteq B,
\qquad
f\big(A^{(k)}_{\mathrm{greedy}}\big) \;\ge\; \Big(1-\tfrac{1}{e}\Big)\max_{|A|\le k} f(A)
```

*Proof idea.* The gain of s is the number of its roots not yet covered, |roots(s) minus the roots covered by A|, and that set can only shrink as A grows. For monotone submodular functions under a cardinality limit, greedy reaches 1 − 1/e of the optimum (Nemhauser, Wolsey and Fisher, 1978), and Feige (1998) showed that no polynomial-time method does better for maximum coverage unless P = NP. Contrast MA4.1: VOI is not submodular, but root coverage is, so "which source adds a new origin" is safe to answer greedily while "which fact is worth most" is not.

**E21 Copy invariance.** adding a report v whose parents are all existing nodes leaves the root count unchanged while the source count grows:

```math
G' = G + v,\ \ \mathrm{pa}(v) \neq \varnothing
\;\Rightarrow\;
R_{G'}(c) = R_G(c),
\qquad
|S_{G'}(c)| = |S_G(c)| + 1
```

*Proof idea.* v has a parent, so it is not a root, and its ancestors' roots are already in the union. This is DC4-INV-20 as arithmetic: a thousand copies add zero roots. The weak point is hidden edges. A node whose provenance cannot be resolved is counted as its own root but flagged, and flagged roots are pooled with `dc4.source_corr_default` by MA4.3, so an unknown copy cannot pass as an independent origin (DC4-293).

```mermaid
flowchart LR
  R1["R1: blog measurement, 26 months old"] --> P1["Copy page 1"]
  R1 --> P2["Copy page 2"]
  R1 --> P3["Copy page 3"]
  P3 --> P4["Copy of a copy"]
  P5["Page 5"] --> P6["Page 6"]
  P6 --> P5
  R2["R2: vendor documentation, 3 months old"] --> CL["Claim: limit is 1,000 requests per minute"]
  R3["R3: forum measurement, 1 month old"] --> CL
  P1 --> CL
  P2 --> CL
  P4 --> CL
  P6 --> CL
```

Nine pages, four roots: R1, R2, R3 and the component of pages 5 and 6, which cite only each other and hold no observation, so they form one assertion root.

## MA4.14 Half-life decay of evidence weight

Part IV weights a fact by exp(−ln 2 × age / half-life). This section derives where that factor comes from, what it should multiply, and when it is only an approximation.

**E22 Survival and current posterior.** model a fact as redrawn from its base rate π at the events of a Poisson process with rate λ. An observation made at age a with posterior p_then about the state then gives, about the state now:

```math
s(a) = e^{-\lambda a} = 2^{-a/h},\ \ h = \frac{\ln 2}{\lambda};
\qquad
p_{\mathrm{now}} = s(a)\,p_{\mathrm{then}} + \big(1-s(a)\big)\,\pi,
\qquad
\mathrm{LR}_{\mathrm{now}} = \frac{p_{\mathrm{now}}/(1-p_{\mathrm{now}})}{\pi/(1-\pi)}
```

*Result and proof idea.* s(a) is the chance of no redraw since the observation; with probability 1 − s the state is a fresh draw at the base rate. For large ages, a first-order expansion of the logit about π gives ln LR_now ≈ s(a)(p_then − π)/(π(1 − π)): the log weight decays at the same rate as s, so Part IV's factor is the tail form of E22. Near age zero it is not: E22 mixes probabilities, not log-odds. At one half-life even a perfect observation (p_then = 1) is worth at most LR_now = (1 + π)/π, which is 3 at π = 0.5. This is the arithmetic behind DC4-INV-21: past one half-life no single observation can carry a strong conclusion.

**E23 An uncertain half-life decays more slowly.** when the rate itself is uncertain, λ ~ Gamma(k, θ), the survival is a mixture of exponentials:

```math
\bar s(a) = \mathbb{E}\big[e^{-\lambda a}\big] = (1+\theta a)^{-k} \;\ge\; e^{-k\theta a}
```

*Proof idea.* The Laplace transform of the Gamma distribution gives the closed form; the inequality is Jensen's, since e^(−λa) is convex in λ. Mixed survival has a heavy tail. Using the mean rate kθ therefore undercounts survival: it is the conservative choice, and DC4-294 takes it.

**E24 When to re-check.** with L_stale the loss if a changed fact is used and c_check the cost of a fresh observation, re-checking pays once the chance of change makes the expected loss equal the check's cost:

```math
\big(1 - s(a^{*})\big)\,L_{\mathrm{stale}} = c_{\mathrm{check}}
\;\Longleftrightarrow\;
a^{*} = h\,\log_2\frac{L_{\mathrm{stale}}}{L_{\mathrm{stale}} - c_{\mathrm{check}}}
```

With a six-month half-life, c_check = 20 and L_stale = 100, a* ≈ 1.9 months. E24 can bring a re-check earlier than DC4-INV-21 requires, never later: past one half-life a load-bearing fact is re-checked whatever E24 says. The age a is measured from the root observation, never from a copy's publication date (DC4-294).

## MA4.15 Scoring rules as mixtures of decisions

MA4.11 characterised proper scores by convex functions. For binary events there is a second characterisation that ties scoring to decisions, and it is the formal reason to keep belief and action apart.

**E25 Schervish representation.** a decision maker with threshold t acts when the forecast exceeds t, losing 1 − t on a miss and t on a false alarm. Schervish (1989) showed that every proper scoring rule for a binary event, in loss form and up to terms that do not depend on the forecast, is a mixture of these elementary losses over a non-negative measure ν:

```math
S(p,1) = \int_0^1 (1-t)\,\mathbf{1}[p \le t]\,d\nu(t),
\quad
S(p,0) = \int_0^1 t\,\mathbf{1}[p > t]\,d\nu(t),
\qquad
\text{Brier: } d\nu = 2\,dt,
\quad
\text{log: } d\nu = \frac{dt}{t(1-t)}
```

*Result and proof idea.* Each elementary loss is proper: under true probability q, acting is optimal exactly when q > t, so reporting q is optimal for every t. Mixtures of proper losses are proper. Conversely, with H(q) the expected loss at an honest report, dν = −H''(t) dt; for Brier H(q) = q(1 − q) gives 2 dt, and for the log score H is the binary entropy, giving dt/(t(1 − t)). The integrals reproduce (1 − p)², p², −ln p and −ln(1 − p) directly. The rule is strictly proper exactly when ν gives positive mass to every open interval. The log score weights extreme thresholds heavily, which is why it punishes confident errors hardest.

**E26 The price of shading a belief toward an action.** reporting p instead of the true belief q costs, in expected score, the regret of every decision maker whose threshold lies between them:

```math
\mathbb{E}_{q}\,S(p) - \mathbb{E}_{q}\,S(q) \;=\; \int_{\min(p,q)}^{\max(p,q)} |q-t|\,d\nu(t) \;>\; 0
\quad (p \ne q,\ \nu \text{ of full support}),
\qquad
\text{Brier: } (p-q)^{2}
```

*Proof idea.* For t outside the interval between p and q, both reports lead to the same act. For t inside it, the shaded report flips the act, and the expected loss difference of that flip is |q − t|. Integrate over ν. An agent that believes 0.6 and reports 0.8 to push a decision owner past a threshold of 0.75 pays 0.04 under Brier and about 0.105 nats under the log score. So the system scores beliefs with a strictly proper rule, and the decision owner's threshold t* = L_FA / (L_FA + L_miss) (MA4.9) is applied to the honest belief afterwards. Choosing ν to put weight near the thresholds the system actually uses makes the score measure what matters, and full support keeps it strictly proper (DC4-295).

## MA4.16 Family-capped aggregation

MA4.6 showed that votes sharing a latent cause stop learning from extra voters. Agents that share a base model or training lineage form such a family. DC4-INV-25 caps a family's share of decisive weight at c; this section shows the cap is well defined, when it can be met, and what it buys.

**E27 The capped weights.** let family f hold raw weight W_f (the sum of its members' weights after MA4.3 pooling inside the family). The capped weights are W'_f = min(W_f, T*), where T* is the positive root of:

```math
\varphi(T) \;=\; \sum_{f} \min(W_f,\,T) \;-\; \frac{T}{c} \;=\; 0,
\qquad
W'_f = \min(W_f,\,T^{*}),
\qquad
s_f = \frac{W'_f}{\sum_g W'_g} = \frac{c\,\min(W_f,T^{*})}{T^{*}} \le c
```

*Result and proof idea.* φ is concave and piecewise linear with φ(0) = 0. Its slope near zero is F₊ − 1/c, where F₊ is the number of families with positive weight, and its slope beyond the largest W_f is −1/c. If F₊ > 1/c, φ rises and then falls, so it has exactly one positive root. Families below T* keep their weight; every family above it is cut to the same weight T*, and inside a capped family member weights scale by T*/W_f. If F₊ = 1/c the only solution gives every family share c.

**E28 Feasibility and the effective number of families.** a cap c can be met only with enough families, and once met it guarantees a floor on diversity, measured by the inverse Herfindahl index:

```math
\text{feasible} \iff F_{+} \ge \Big\lceil \tfrac{1}{c} \Big\rceil,
\qquad
F_{\mathrm{eff}} = \frac{1}{\sum_f s_f^{2}} \;\ge\; \frac{1}{c}
```

*Proof idea.* Shares sum to 1 and each is at most c, so at least 1/c families must hold weight. For the bound, Σ s_f² ≤ (max s_f) Σ s_f ≤ c. With c = 0.4, at least three families are needed, and the capped panel behaves like at least 2.5 equal families however unequal the raw weights.

**E29 Clones gain nothing past the cap.** adding members, or weight, to a family already at the cap leaves every share unchanged:

```math
W_f \ge T^{*} \;\Rightarrow\; \frac{\partial T^{*}}{\partial W_f} = 0,
\qquad
\frac{\partial s_g}{\partial W_f} = 0 \ \ \text{for every family } g
```

*Proof idea.* For T ≤ W_f the term min(W_f, T) equals T and does not depend on W_f, so φ near T* is unchanged. An adversary, or a careless designer, who adds copies of one model to a panel moves its share up to c and no further. Below the cap a family's weight still counts, so the cap does not punish the minority families it exists to protect (DC4-296).

## XII.1 Part map

```mermaid
flowchart TD
  IV["Part IV: source graph, freshness"] --> M13["MA4.13 roots on the condensed graph"]
  IV --> M14["MA4.14 half-life decay"]
  VII["Part VII: calibration and scoring"] --> M15["MA4.15 Schervish mixtures"]
  IX["Part IX: panels and crowds"] --> M16["MA4.16 family cap"]
  M3["MA4.3 n_eff"] --> M13
  M3 --> M16
  M6["MA4.6 correlated Condorcet"] --> M16
  M9["MA4.9 two-error thresholds"] --> M15
  M11["MA4.11 proper scoring"] --> M15
  M13 --> W["Claim weight, E30"]
  M14 --> W
  W --> AGG["Family-capped pooled judgement, E31"]
  M16 --> AGG
  AGG --> DEC["Decision at threshold t-star"]
  M15 --> DEC
  DEC --> XIV["Part XIV: INV-20, 21, 24, 25, 30"]
  DEC --> XVII["Part XVII: records and registry"]
  M13 --> X["Parts X and XI: consensus counted by roots"]
```

## XII.2 Inputs, outputs and hand-offs

| Item | Comes from | Goes to | Record field | Failure if missing |
| --- | --- | --- | --- | --- |
| Citation edges with provenance status | Part IV provenance chain | E19 to E21 | source.parents, source.provenance_resolved | Copies counted as origins (DC4-INV-20) |
| Root observation time and domain half-life | Part IV freshness map | E22 to E24 | root.observed_at, domain.half_life | A fresh copy of an old fact gets fresh weight (DE4-85) |
| Uncertainty of the half-life | Domain map | E23 | domain.rate_shape, domain.rate_scale | Survival overstated or understated without notice |
| Scoring rule and its ν | Part VII calibration tracker | E25, E26 | scoring.rule, scoring.nu | Improper or threshold-only scores reward shading (DE4-88) |
| Decision thresholds in use | Decision frames (DC4-INV-19) | ν choice, decision | frame.threshold | Belief bent to reach an action (DC4-INV-30) |
| Judge family and lineage | Agent registry | E27 to E29 | judge.family | A same-family majority decides (DC4-INV-25) |
| Family cap c | Registry `dc4.family_cap` (Part XVII) | E27, E28 | node.family_cap | Cap missing or infeasible, silently exceeded (DE4-87) |

```mermaid
classDiagram
  class Source {
    id
    parents
    provenance_resolved
    published_at
  }
  class Root {
    component_ids
    kind observation or assertion
    observed_at
    lr_then
  }
  class ClaimWeight {
    root_count
    flagged_roots
    ln_lr_now
  }
  class Judgement {
    judge_id
    family
    credence
    action_recommended
  }
  class FamilyPool {
    family
    raw_weight
    capped_weight
    share
  }
  Source --> Root : resolves to
  Root --> ClaimWeight : decayed by E22
  Judgement --> FamilyPool : pooled within family
  FamilyPool --> ClaimWeight : capped by E27
```

## XII.3 Worked case end to end: a rate limit found on nine pages

Illustrative numbers. A node must set a client throttle and needs the claim "the vendor's API limit is 1,000 requests per minute" at p ≥ 0.9 to use it. The prior is π = 0.3, and API limits in this domain have a six-month half-life.

1. **Naive count.** Nine pages repeat the claim. Counting each page with its own likelihood ratio (the blog and its four descendants at 4, vendor documentation at 20, forum at 3, pages 5 and 6 at 1) gives 11.0 nats and p above 0.9999.
2. **Roots (E19).** Condensing the graph of MA4.13 leaves four roots: R1 the blog measurement (likelihood ratio 4 at the time), R2 the vendor documentation (20), R3 a forum measurement (3), and the assertion root of pages 5 and 6 (likelihood ratio 1, no observation). Roots without decay give ln 240 = 5.48 nats and p = 0.990.
3. **Decay (E22), from root ages.** R1 is 26 months old: s = 0.050, p_then = 0.632, p_now = 0.316, LR_now = 1.08. R2 is 3 months old: s = 0.707, LR_now = 6.03. R3 is 1 month old: s = 0.891, LR_now = 2.67. Total 2.86 nats, odds 7.46, p = 0.882: below 0.9, and R1 is past its half-life, so it cannot be load-bearing in any case (DC4-INV-21).
4. **Re-check.** A fresh observation is cheap: the agent reads the limit from the API's own response header today, a fifth root R5 with likelihood ratio 10 and age 0. With R5, p = 0.987.
5. **Judges (E27).** Five judges give credences that the throttle should use 1,000: three of family A at 0.95, 0.95 and 0.94, one of family B at 0.80, one of family C at 0.85. With equal raw weights 3, 1, 1 and c = 0.4, E27 gives T* = 4/3: family A's share falls from 0.6 to 0.4, B and C rise to 0.3 each, and F_eff rises from 2.27 to 2.94. Pooling log-odds about π with a = 1 gives p = 0.913 uncapped and 0.890 capped. The family-A judges had all read the copies of R1, so their agreement was one root wearing three hats.
6. **Scores (E26).** The family-B judge later admits a credence of 0.6, reported as 0.8 to "help the throttle get set". Under the log score that costs 0.105 nats in expectation, and the shading is logged against the judge (DC4-295).
7. **Decision.** With R5 the claim stands at p = 0.987 on four observation roots, the throttle is set, and the record holds the root count, each root's age and decay, the family shares and the scores.

```mermaid
sequenceDiagram
  participant G as Source graph
  participant F as Freshness
  participant J as Judge panel
  participant N as Node
  G->>N: nine pages, four roots after condensation
  N->>F: decay each root from its own observation time
  F-->>N: p 0.882, R1 past half-life
  N->>G: fresh observation from the API header
  G-->>N: fifth root, p 0.987
  N->>J: request credences
  J-->>N: family A three, B one, C one
  N->>N: cap family A at 0.4, F_eff 2.94
  N->>N: score credences with the log score
  N-->>G: throttle set, weights and shares recorded
```

## XII.4 Deeper mechanics: composing the four results

The four results are not independent steps that can run in any order. Two orderings are forced.

**E30 Claim weight from decayed roots.** the weight of a claim is a sum over its roots, each decayed from its own observation time with its own domain's half-life, with flagged roots shrunk by their effective count:

```math
\ln \mathrm{LR}(c) \;=\; \sum_{r \in \mathrm{roots}_{\mathrm{ok}}(c)} \ln \mathrm{LR}_{\mathrm{now}}\big(r;\ a_r,\ h_{d(r)}\big)
\;+\; \frac{n_{\mathrm{eff}}}{n}\sum_{r \in \mathrm{roots}_{\mathrm{flag}}(c)} \ln \mathrm{LR}_{\mathrm{now}}\big(r;\ a_r,\ h_{d(r)}\big)
```

Decay is applied per root, before the sum, so it commutes with taking the union of root sets: whichever copies are found first, the claim weight is the same. Applying decay to each copy's publication date breaks this, because a recent copy would revive an old observation.

**E31 Family-capped pooled judgement.** judgements are pooled in log-odds about a common prior π0 (MA4.7), first within each family to ℓ_f, then across families with the capped shares of E27:

```math
\mathrm{logit}\,\hat p \;=\; \mathrm{logit}\,\pi_0 \;+\; a\sum_{f} s_f\,\big(\ell_f - \mathrm{logit}\,\pi_0\big),
\qquad
s_f \le c,\ \ \sum_f s_f = 1
```

Root deduplication comes before family capping. Two judges from different families who both rest on the same root are not two lines of evidence about that root, so the evidence they rely on is counted once in E30 before the family cap decides how much their opinions weigh. The cap governs judgement, the root count governs evidence, and confusing the two lets a single root enter twice, once as evidence and once as votes. The extremising exponent a stays 1 unless MA4.7's conditions hold.

```mermaid
flowchart LR
  S["Reports and citations"] --> C["Condense cycles, find roots, E19"]
  C --> FL{"Provenance resolved?"}
  FL -->|"yes"| D["Decay each root from its observation time, E22"]
  FL -->|"no"| SH["Flag root, shrink by n_eff, MA4.3"]
  SH --> D
  D --> W["Claim weight, E30"]
  J["Judgements with family tags"] --> PF["Pool inside each family"]
  PF --> CAP["Cap family shares, E27"]
  CAP --> FE{"Enough families, E28?"}
  FE -->|"no"| ESC["Not decisive, recruit or escalate"]
  FE -->|"yes"| P["Pooled judgement, E31"]
  W --> P
  P --> T["Act at threshold t-star on the honest credence"]
  T --> SC["Score credences with a strictly proper rule, E25"]
```

## XII.5 Local edge cases

| ID | Situation | Failure if mishandled | Required behaviour | Rule |
| --- | --- | --- | --- | --- |
| DE4-85 | A news article published today reports a measurement taken three years ago, and the source record takes its age from the article | The observation gets nearly full weight though it is six half-lives old, and it becomes load-bearing | Age is measured from the root observation, found by walking the citation graph; if the observation time cannot be found, the copy's date is an upper bound on freshness and the fact is flagged for re-check | DC4-294 |
| DE4-86 | Two blogs cite each other for a claim and nothing else, so the citation graph has a cycle and no node in it has in-degree zero | Naive root finding returns no roots and calls the claim unsupported, or counts both blogs as two independent origins | Condense the cycle to one node; a component with no outside parent is one root, typed assertion unless a member holds an observation | DC4-293 |
| DE4-87 | A panel has judges from only two model families and the cap c is 0.4, which needs at least three | The normaliser loops, or silently rescales so one family holds 0.6, and the result is reported as family-capped | Report the cap as infeasible by E28; the aggregate is not decisive; recruit a third family or escalate with the uncapped shares shown | DC4-296 |
| DE4-88 | An agent's credence is 0.7, the decision owner acts at 0.85, and the agent reports 0.9 because the leader wants action; the system scores agents by whether their report fell on the right side of 0.5 | The threshold-only score rewards the shading, and the action is taken on a belief nobody holds | Score with a strictly proper rule of full support; keep credence and recommended action in separate fields; measure shading as the gap between reported and logged credence and charge it by E26 | DC4-295 |

## XII.6 Invariants this part enforces

| Invariant | How this part keeps it | Check |
| --- | --- | --- |
| DC4-INV-02 Counted once | E30 sums over roots, not copies; flagged roots shrink by n_eff | R |
| DC4-INV-11 Independent first | E31 pools inside families from independently recorded judgements | R |
| DC4-INV-14 Confidence is logged | E26 needs logged credences to measure shading | R |
| DC4-INV-20 Roots, not copies | E19 to E21 and DC4-293 | R |
| DC4-INV-21 Freshness bound | E22 bound at one half-life, E23 conservative rate, E24 re-check, DC4-294 | R |
| DC4-INV-24 Proper scoring only | E25 strict propriety by full support of ν, DC4-295 | V |
| DC4-INV-25 Family accounting | E27 to E29 and DC4-296 | R |
| DC4-INV-30 Act and believe apart | E26 prices shading; threshold applied to the honest credence | R |

## XII.7 Rules

| ID | Rule | Level | Mode | Check |
| --- | --- | --- | --- | --- |
| DC4-173 | Where facts may interact, acquisition evaluates VOI of pairs before declaring any fact worthless; myopic VOI alone never drops a fact whose value could be joint (MA4.1) | 3 | MUST | R |
| DC4-174 | A source is left when its marginal VOI-weighted yield falls to the node's best average rate across sources; both rates are recorded (MA4.2) | 4 | MUST | R |
| DC4-175 | Every pooling of evidence or estimates reports n alongside n_eff, with ρ estimated or set to `dc4.source_corr_default`, and scales pooled log-likelihood ratios by n_eff/n (MA4.3) | 1 | MUST | R |
| DC4-176 | Expert weights come from domain-specific Beta posteriors; a verdict carries weight only when the expert has at least `dc4.expert_min_track` resolved claims in the domain and posterior mean reliability at least `dc4.expert_min_reliability` (MA4.4) | 2 | MUST | R |
| DC4-177 | A crowd or vote reports average error, diversity and estimated error correlation, and its accuracy claim never exceeds the shared-bias floor of MA4.5 or the correlated limit of MA4.6; above `dc4.min_crowd_independence` it is not called a crowd judgment | 2 | MUST | V |
| DC4-178 | Probabilities are pooled in log-odds relative to a recorded common prior; `dc4.extremize_a` exceeds 1 only when estimated n_eff and resolved-question validation support it (MA4.7) | 2 | MUST | R |
| DC4-179 | Test and decision thresholds are derived from recorded priors, losses and error rates (MA4.9); a conventional significance level alone is never the justification | 2 | MUST | R |
| DC4-180 | Agents in sequence share private signals as log-odds with provenance, not verdicts alone; a sequence where later agents saw only verdicts is checked for a cascade and re-elicited independently (MA4.10) | 2 | MUST | R |
| DC4-181 | Forecasts and confidences are scored only by strictly proper rules; an improper score never rewards, ranks or selects agents (MA4.11) | 2 | MUST | V |
| DC4-182 | No relay, summary or handoff states more confidence about the truth than its source supports; a load-bearing fact that passed through more than one relay is re-acquired from its primary source before a critical decision (MA4.12) | 1 | MUST | V |
| DC4-293 | Support for a load-bearing claim is reported as its root count on the citation graph after condensing cycles (E19); a node with unresolved provenance counts as a root flagged unresolved, and flagged roots are pooled with `dc4.source_corr_default` (MA4.13, DC4-INV-20) | 2 | MUST | R |
| DC4-294 | Evidence weight at age a is computed by E22 from the root observation's time and the domain half-life, never from a copy's date; where the half-life is uncertain the mean decay rate is used (E23); a fact past one half-life is re-checked before it is load-bearing (MA4.14, DC4-INV-21) | 2 | MUST | R |
| DC4-295 | Credences are scored with a strictly proper rule whose Schervish measure ν has full support, weighted toward the decision thresholds the system uses where they are known; credence and recommended action are recorded in separate fields, and the gap between a reported and a logged credence is charged by E26 (MA4.15, DC4-INV-24, DC4-INV-30) | 2 | MUST | V |
| DC4-296 | Judgements are pooled within each model family first, then across families with shares capped at `dc4.family_cap` by E27; the node records F₊ and F_eff, and when F₊ is below ⌈1/c⌉ the aggregate is reported as not decisive and the node recruits another family or escalates (MA4.16, DC4-INV-25) | 2 | MUST | R |
