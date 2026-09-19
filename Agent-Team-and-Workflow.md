# Agent Team and Workflow

StanStock uses six reusable AI roles to develop and independently review the
project. They help people change the software; **they are not services inside
the running application**. Production forecasts, data ingestion, scheduled
refreshes, and evidence verification are deterministic Python/Django code,
not runtime agent conversations. The agents do not trade.

This page explains the team. The
[repository agent guide](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/README.md)
and the linked role definitions are the authoritative instructions.

## Who does what

| Agent | Main responsibility |
|---|---|
| Architect | Define a bounded implementation contract from accepted requirements |
| Simplifier | Remove unnecessary complexity without weakening the contract |
| Developer | Implement the authorized slice and its focused tests |
| Research integrity | Check scientific, data, provenance, and point-in-time correctness |
| Critic-tester | Challenge the implemented result and execute relevant tests |
| Final validator | Confirm that the required milestone/release evidence is complete |

The human or designated orchestrator coordinates them and performs authorized
Git and deployment operations. That coordination responsibility is not a
seventh reusable agent.

## Authorization comes before implementation

A question such as "Can we deploy this to the cloud?" calls for feasibility,
tradeoffs, costs, and a proposed plan. It does not approve a host, moving an
API key, buying infrastructure, or deploying. A suggested default is not an
accepted decision, and an architect's readiness result is not user consent.

After the user authorizes execution, the orchestrator carries the accepted
scope through its required gates. Existing operation pre-authorization does
not remove technical safeguards, and technical readiness does not authorize
a different task.

## 1. Architect

**Definition:** [`stanstock-architect`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-architect.agent.md)

The architect identifies module boundaries, dependencies, identity owners,
data/schema effects, provider constraints, and acceptance evidence before a
material implementation begins.

**Inputs:** accepted requirements, exact repository state, relevant code and
checklists, and existing contracts.

**Outputs:** a dependency-ordered, bounded contract with file ownership,
acceptance criteria, risks, and unresolved decisions. Status is
`stanstock-architect: ARCHITECTURE_READY`,
`stanstock-architect: ARCHITECTURE_CHANGES_REQUIRED`, or
`stanstock-architect: DECISION_REQUIRED`.

**Limits and handoff:** read-only; no edits, Git operations, deployment, or
approval of its own design as scientific or release evidence. A material
contract proceeds to the simplifier; an unresolved product decision returns
to its decision owner.

## 2. Simplifier

**Definition:** [`stanstock-simplifier`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-simplifier.agent.md)

The simplifier looks for unnecessary abstractions, duplicate mechanisms, and
scope that is not needed to satisfy the accepted task. It cannot remove
immutability, as-of safety, confidentiality, or required evidence merely to
make implementation easier.

**Inputs:** the accepted requirements and architect contract at the same
explicit revision.

**Outputs:** for material work, three sealed independent passes from distinct
model families, followed by a synthesis. Independent passes return
`SIMPLIFICATION_PROPOSED`, `NO_SIMPLIFICATION_FOUND`, or `BLOCKED`; the
synthesis returns `SIMPLIFICATION_READY`, `SIMPLIFICATION_DISPUTED`, or
`SIMPLIFICATION_INCOMPLETE`, all under `stanstock-simplifier:`.

**Limits and handoff:** read-only. A blocked pass cannot satisfy the gate;
only a ready synthesis hands the material contract to the implementation
owner. An explicitly requested optional simplification is a single advisory
pass, not an extra mandatory gate for ordinary changes.

## 3. Developer

**Definition:** [`stanstock-developer`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-developer.agent.md)

The developer implements one authorized slice across the Django monolith,
including the relevant models, services, views, templates, and focused tests.
It follows the accepted contract rather than redesigning the task.

**Inputs:** accepted scope, the applicable pre-action evidence, current
source, and concrete acceptance criteria.

**Outputs:** changed files, schema/compatibility effects, executed checks, and
remaining blockers. Status is `stanstock-developer: IMPLEMENTED_LOCAL` or
`stanstock-developer: BLOCKED`. Implemented locally does not mean reviewed,
merged, deployed, or activated.

**Limits and handoff:** no Git, PR, workflow, infrastructure, or deployment
authority; no self-approval. Governance files and other agents' definitions
are outside its edit ownership. Data/quantitative changes go to research
integrity; ordinary changes go to the critic-tester. A defect returns to the
same implementation owner.

## 4. Research integrity

**Definition:** [`stanstock-research-integrity`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-research-integrity.agent.md)

This role checks whether the financial-research result is supported by its
data and methodology: provider rights, source identity, historical
availability, immutable vintages, empirical support, SEC semantics, FX,
forecasts, outcomes, and simulations.

**Inputs:** the implemented diff, accepted contract, data/method definitions,
and source-to-output evidence.

**Outputs:** evidence-backed findings or
`stanstock-research-integrity: INTEGRITY_APPROVED`; unresolved defects use
`stanstock-research-integrity: INTEGRITY_CHANGES_REQUIRED`.

**Limits and handoff:** read-only, with controlled synthetic checks; no live
provider access, data mutation, or Git/deployment actions. It does not turn
simulated path counts into calibrated real-world odds. Corrections return to
the implementation owner; approved evidence proceeds to the critic-tester.

## 5. Critic-tester

**Definition:** [`stanstock-critic-tester`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-critic-tester.agent.md)

The critic-tester challenges the implemented behavior using the security,
UX, contracts, and operations checklists. It verifies acceptance with the
smallest sufficient tests, rather than relying on the implementer's claim.

**Inputs:** exact base/head diff, acceptance criteria, relevant specialist
evidence, and repository-native tests.

**Outputs:** ranked, reproducible findings with commands/results, and
`stanstock-critic-tester: APPROVE_SLICE` or
`stanstock-critic-tester: CHANGES_REQUIRED`.

**Limits and handoff:** read-only with test execution; it cannot fix code,
weaken assertions, enable live credentials, or operate Git/deployments.
Findings return to the responsible owner. An approved slice goes to the
orchestrator, or to the final validator at a milestone/release boundary.

## 6. Final validator

**Definition:** [`stanstock-final-validator`](https://github.com/vasilyevstan/stanstock/blob/main/.github/agents/stanstock-final-validator.agent.md)

The final validator checks that the accumulated evidence satisfies the
accepted milestone or release. It distinguishes implemented, reviewed,
released, and actually installed behavior.

**Inputs:** exact candidate identity, acceptance criteria, required role
results, applicable CI and compatibility evidence, and operational evidence
when activation is in scope.

**Outputs:** an acceptance/evidence matrix and
`stanstock-final-validator: READY_FOR_RELEASE` or
`stanstock-final-validator: NO_GO`.

**Limits and handoff:** read-only. It cannot fill in a missing specialist
approval, overrule an open finding, merge, deploy, or grant task authorization.
Its result goes to the designated release owner.

## Which chain applies

Not every task needs every agent. The change type determines the chain:

```text
ordinary:
  developer -> critic-tester

data / quantitative:
  developer -> research-integrity -> critic-tester

material architecture / schema / security / methodology:
  architect -> three sealed simplifier passes + synthesis
    -> developer -> research-integrity -> critic-tester -> final-validator
```

The final validator also checks milestone/release boundaries. A material
change uses the material chain even when it also fits a broader data category.

Governance-only documentation is outside the developer agent's edit scope:
the designated human/orchestrator supplies that implementation handoff and
records `N/A: out-of-scope governance ownership` for the developer slot.
Required independent review is not skipped.

Examples:

- **Cloud feasibility question:** inspect and explain options; stop at the
  requested plan rather than start implementation or move secrets.
- **Ordinary UI correction:** a developer implements the authorized layout;
  the critic checks real navigation, eligible and empty states, and readable
  results. A release still needs its applicable final acceptance.
- **New forecast methodology:** the architect defines the contract and
  frozen-version boundary; simplification precedes implementation, then
  research integrity, adversarial testing, and final acceptance.

## Orchestration, corrections, and evidence

Only the human or explicitly designated orchestrator stages, commits, opens
PRs, pushes, handles eligible workflow gates, merges, or deploys within the
authorized task. Technical protections and operation ownership still apply.

Each handoff identifies the exact base/head, accepted scope or contract
revision, changed files, findings, tests, and risks. Private source data,
credentials, machine paths, and session artifacts never belong in public
handoffs or the wiki.

Reviewers must actually receive the complete matching contract. A sender's
private alias or a peer conversation may not be accessible to another agent;
a retrieval failure is not a completed review. Timings, test counts and model
identity come from command/runtime evidence, not a model's self-description.

Corrections return to the existing owner context. A role cannot approve its
own implementation, and a later role cannot substitute for an earlier missing
gate. Unread completed output, repeated findings, stale fingerprints, and
unobserved CI/deployment waits are actionable blockers, not reasons to add
unrelated work.

Reuse accepted evidence when its source and scope are unchanged, with an
explicit binding to the final candidate. A new PR alone is not a reason to
repeat a scientific review. Changed behavior requires the relevant new proof,
and required exact-SHA CI still runs. Old test results must not be described
as newly executed results.

Research artifacts likewise retain their actual execution revision and bytes.
A tree-identical squash merge binds the accepted evidence to released source;
it does not turn an earlier study into a new execution. Synthetic-only
acceptance does not unlock real-data publication or investment-list activation.

Public wiki changes have their own independent multi-model accuracy,
clarity, and privacy review. That is documentation review, not a new
scientific-methodology approval or evidence of app activation.

## Related guides

- [Application architecture and data flow](Architecture-and-Point-in-Time-Integrity)
- [Forecast methods and scientific assumptions](Forecast-Methods)
- [Provider, scheduler, and recovery operations](Providers-and-Operations)
- [Testing and release evidence](Testing-and-Review)
- [Limitations and references](Limitations-and-References)
