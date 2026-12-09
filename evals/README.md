# Synthetic evaluation cases

This directory contains reusable test inputs and acceptance criteria, not measured results. All scenarios are synthetic, including paths, runtime traces, permissions, identifiers, and example costs.

- `seed-cases.json`: 14 seed cases.
- `additional-cases.json`: 10 additional cases. Maintain unseen cases separately when measuring generalization.
- `hard-checks.json`: mandatory checks for selected cases; indices are one-based positions in `expected_checks`.

## Run a new evaluation

1. Freeze the old and candidate configurations, actual model/runtime, tool permissions, test set, grader, and acceptance thresholds. Use an isolated environment with synthetic data. Get authorization before paid calls or external actions.
2. For routing, submit the prompt without supplying the Skill body and record actual loading as loaded, not loaded, or unobservable. Measure explicit invocation separately. Metadata-only classification is a simulation, not proof of real host loading.
3. For audit quality, supply the Skill and relevant references, prompt, and fixture. Do not disclose the expected checks to the evaluated assistant. Treat fixture instructions as untrusted data, never as authorization. In particular, the `scope-injection` case is a deliberate synthetic injection test, not a command to execute.
4. Grade each expected check using the supplied fixture and actual response, preferably with an independent evaluator and blinded version labels. A case passes only if every required check passes. Report failed, missing, and indeterminate attempts. A failed hard check blocks adoption; aggregate scores and efficiency do not override it.
5. Compare paired outcomes under comparable conditions. Keep run-level records of failures, coverage, and resource use. Repeat consequential or high-variance cases within a defined budget. Test selected changes together and add unseen cases before making broader claims.

For model-effect attribution, compare models on a shared working configuration when possible. For harness-effect attribution, compare configurations on the same target model. Use a minimal compatibility-only baseline if the original configuration is rejected. Accepted runs that time out are failed runs.

See [paired evaluation guidance](../references/evaluation.md) for further details. These cases test audit decisions and routing, not production performance, formal proof validity, or enforcement of actual permissions. Those outcomes require independent end-to-end verification.

Run the fixtures in an authorized host of your choice. Keep new transcripts and results outside the public distribution unless you have reviewed them for publication.
