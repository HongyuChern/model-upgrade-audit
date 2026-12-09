# Model upgrade audit

**Decision** — Keep, propose a change, run a bounded trial, or defer. State the scope to which the decision applies.

**Effective baseline** — Relevant entry point, observed model and version, loaded configuration, and assumptions. Link evidence and name material unknowns.

| Location | Purpose and guarantee | Evidence and scope | Decision, change and check |
|---|---|---|---|
| | | Hypothesis / documented or traced fact / controlled effect | |

**Patch** — Exact replacement or diff, where warranted. Mark compatibility-only changes. Record proposed, tested, applied and verified status as applicable.

**Trial** — Baseline and candidate, paired fixtures, hard gates, quality tolerance, cost and stop limits. State what actually ran. For measured results include counts, failures, usage and missing data.

**Adoption and rollback** — Tested scope, adoption trigger, available fallback, compatible saved state and rollback trigger. Omit rollout details for a static answer with no deployment decision.
