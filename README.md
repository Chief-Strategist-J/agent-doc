# Agent Contracts

**Contracts that tell an AI agent how to work through problems it can't solve in one step.** Each rule can be checked against the records an agent keeps. Diagrams are Mermaid and equations are LaTeX, so a person can read them and an agent can parse them.

The Decomposition Contract comes in four versions. Each one builds on the earlier ones and repeats none of them, so read them in order.

| Version | What it covers | Size |
| --- | --- | --- |
| [Version 1 · Decomposition](v1/) | Reduce a problem to first principles, split it into parts you can check, solve them one by one or in parallel, and merge the results into one verified answer | Rules DC-01 to DC-165, 21 parts |
| [Version 2 · Hard problems](v2/) | When one decision can decide everything, repeated reasoning drifts toward an answer, one sub-problem becomes the bottleneck, the merge is harder than the parts, or a small error grows into a large one | Rules DC2-001 to DC2-150, 14 parts |
| [Version 3 · Creativity and combination](v3/) | Problems no known method solves: generate many candidates, select among them, and turn the search into one trusted answer | 210 rules, 16 parts |
| [Version 4 · Information, expertise, dissent and inference](v4/) | Getting the right information, drawing the right conclusion from it, bringing experts and general agents together, and not rejecting a correct answer because it is unconventional | 248 rules, 18 parts |

## How the versions fit together

```mermaid
flowchart LR
  V1["v1 Decomposition: split, solve, merge"] --> V2["v2 Hard problems: decisions, bottlenecks, hard merges, cascades"]
  V2 --> V3["v3 Creativity: generate, vary, select"]
  V3 --> V4["v4 Information, expertise, dissent, inference"]
```

Use the menu on the left to move between versions and parts, and the search box to find a rule by its id, such as `DC-67` or `DC4-INV-05`.

New here? [100 topics to share](topics.md) picks one idea from each part, with a link straight to it.
