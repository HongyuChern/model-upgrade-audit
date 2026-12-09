# Pair a change with the failure it affects

**Choose the experiment.** A single prompt change can start with one representative success case and the smallest case that exercises its intended protection. For a rollout, add hard historical failures, neighboring tasks, and unseen cases. Freeze the cases and the grader before reviewing results. Confirm the old behavior actually reaches the task and the acceptance check can catch the failure.

| Question | Matched runs |
|---|---|
| Did the harness change help on the target? | Compare the target with the existing harness and the candidate. Use a named compatibility-only baseline if an interface rejection prevents a comparable run. Record the original failure and minimal delta. An accepted run that times out is a failed run, not grounds to redefine the baseline. |
| Did migration affect behavior? | Source versus target under the same working harness and comparable host conditions. Historical data from a different host are context. Retired or unobservable source models leave this effect unresolved. |
| Is a shared configuration portable? | Check the candidate on each required model/host. Report coverage and evidence separately. |

Hold task inputs, tool and permission surface, actual model, effort, deadlines, cache conditions and grader comparable unless one is the intended variable. Use fresh isolated runs and paired IDs, vary order when feasible. Change one coherent mechanism, then recheck the combined candidate. Freeze thresholds and repeat high-variance or consequential cases within budget. An incomplete or missing trial does not meet an acceptance gate.

**Score the result.** Check mandatory constraints first, then usable outcome quality, followed by efficiency. Use actual artifacts and deterministic or independent ground truth where available. An author should not see a hidden grader or grade their own proof. Keep failed runs, hard regressions, missing metrics, and the paired wins and losses in view. A tighter budget or faster trial can be worse if it generates unusable results.

**Measure the full cost.** Include turns, tool calls, reviewers, retries, cache classes, elapsed time and spend per attempted and successful task where observable. Reasoning tokens are ordinarily a subset of reported output, depending on provider. Label estimates, absent fields and noncomparable cache treatment. Record timeout and incomplete artifacts in the denominator.

**Decide.** Describe the tested scope and any unresolved holdouts or drift. A failed hard gate blocks adoption. Use the predeclared quality tolerance. With no tolerance or insufficient evidence, give the observed facts and a bounded decision or experiment. Stop at the declared budget. Reserve an available rollback path and explicit regression triggers before deployment.

When evaluating a Skill, enroll ordinary requests before routing. Record loaded, not loaded, or unobservable for each attempt, including near misses. Track explicit use separately. Compare audit quality on the same fixtures against the old or absent Skill with the instructions supplied. Metadata simulations and API text replays are proxies. Claims about downstream outcomes require testing the recommended change itself.
