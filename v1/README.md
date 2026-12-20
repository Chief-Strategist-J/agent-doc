# Decomposition Contract v1.0

A method contract for agents: how to take a problem too big to solve in one step, reduce it to first principles, cut it into parts that can each be solved and checked, solve them in order or in parallel, and merge the results into one verified answer. It governs how work is divided and recombined, never what the work is about. Subject contracts (Structure, Integration, Messaging and Infrastructure, Orchestration) keep their authority; this one loads last and the stricter rule wins.

Status: 1.0.0 (draft). Rule IDs DC-01 to DC-165.

Diagrams are Mermaid and equations are `math` blocks, so both render on GitHub.

## Files

| File | Part | Rules |
| --- | --- | --- |
| [00-decomposition-contract.md](./00-decomposition-contract.md) | Overview, header, load order | |
| [01-foundations-and-definitions.md](./01-foundations-and-definitions.md) | I · Foundations and definitions | DC-01 to DC-09 |
| [02-first-principles-reduction.md](./02-first-principles-reduction.md) | II · First-principles reduction | DC-10 to DC-19 |
| [03-decomposition-criteria-and-stopping.md](./03-decomposition-criteria-and-stopping.md) | III · Decomposition criteria and stopping | DC-20 to DC-34 |
| [04-interfaces-between-sub-problems.md](./04-interfaces-between-sub-problems.md) | IV · Interfaces between sub-problems | DC-35 to DC-44 |
| [05-dependency-graph-and-scheduling.md](./05-dependency-graph-and-scheduling.md) | V · Dependency graph and scheduling | DC-45 to DC-54 |
| [06-solving-and-verifying-each-piece.md](./06-solving-and-verifying-each-piece.md) | VI · Solving and verifying each piece | DC-55 to DC-66 |
| [07-merge-and-composition.md](./07-merge-and-composition.md) | VII · Merge and composition | DC-67 to DC-79 |
| [08-failure-backtracking-and-re-decomposition.md](./08-failure-backtracking-and-re-decomposition.md) | VIII · Failure, backtracking and re-decomposition | DC-80 to DC-89 |
| [09-multi-agent-delegation-and-handoff.md](./09-multi-agent-delegation-and-handoff.md) | IX · Multi-agent delegation and handoff | DC-90 to DC-104 |
| [10-epistemics-uncertainty-assumptions-and-evidence.md](./10-epistemics-uncertainty-assumptions-and-evidence.md) | X · Epistemics | DC-105 to DC-114 |
| [11-philosophy-and-metaphysics-of-decomposition.md](./11-philosophy-and-metaphysics-of-decomposition.md) | XI · Philosophy and metaphysics | DC-115 to DC-119 |
| [12-logic-and-meta-logic.md](./12-logic-and-meta-logic.md) | XII · Logic and meta-logic | DC-120 to DC-124 |
| [13-yaml-specifications.md](./13-yaml-specifications.md) | XIII · YAML specifications | DC-125 to DC-129 |
| [14-critical-pseudocode.md](./14-critical-pseudocode.md) | XIV · Critical pseudocode | DC-130 to DC-134 |
| [15-mathematics.md](./15-mathematics.md) | XV · Mathematics | DC-135 to DC-139 |
| [16-meta-mathematics.md](./16-meta-mathematics.md) | XVI · Meta-mathematics | DC-140 to DC-144 |
| [17-invariants.md](./17-invariants.md) | XVII · Invariants | DC-145 to DC-149 |
| [18-edge-cases.md](./18-edge-cases.md) | XVIII · Edge cases | DC-150 to DC-154 |
| [19-critical-questions.md](./19-critical-questions.md) | XIX · Critical questions | DC-155 to DC-157 |
| [20-patterns-and-anti-patterns.md](./20-patterns-and-anti-patterns.md) | XX · Patterns and anti-patterns | DC-158 to DC-160 |
| [21-production-techniques.md](./21-production-techniques.md) | XXI · Production techniques | DC-161 to DC-165 |
