# Model Upgrade Audit

[简体中文](README.zh-CN.md)

**Evolve your harness as models evolve.**

An agent skill for auditing and evolving prompts, skills, and harnesses as models improve.

A harness supplies the instructions, tools, execution loop, checks, and state around a model. A model upgrade can make a workaround obsolete. A runtime upgrade can change which instructions load, which tools a worker can use, or how jobs resume. This Skill reviews the configuration that actually governs the task so you can simplify outdated instructions, fix compatibility problems, and spot missing controls.

A prompt optimizer typically works on wording. Model Upgrade Audit also asks what each rule protects, whether it reaches the relevant execution paths, and what evidence would justify changing it. It can recommend keeping a rule, tightening its scope, replacing it, or adding a missing check.

## Install

1. Download `model-upgrade-audit-v0.2.1.zip` and its `.zip.sha256` file from the [v0.2.1 Release assets](https://github.com/HongyuChern/model-upgrade-audit/releases/tag/v0.2.1). From the download folder, run `shasum -a 256 -c model-upgrade-audit-v0.2.1.zip.sha256` or `sha256sum -c model-upgrade-audit-v0.2.1.zip.sha256`. Continue after the check succeeds.
2. Extract the ZIP and copy the entire `model-upgrade-audit/` folder into the host's project-level skills directory. Keep `references/` and `assets/` alongside `SKILL.md`.

| Host | Installed entry point relative to the project root | Invoke in the host |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/model-upgrade-audit/SKILL.md` | Type `$` and select `model-upgrade-audit` to insert `$model-upgrade-audit` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/model-upgrade-audit/SKILL.md` | Enter `/model-upgrade-audit` |

Start a fresh session from the project. If the Skill is missing, check for an extra folder level or a same-named installation. For another host, follow its Skill import workflow or provide `SKILL.md` and the relevant supporting files as context. The package follows the [Agent Skills format](https://agentskills.io/specification) and needs no separate runner, API key, or provider SDK. Host authentication, billing, and data policies still apply.

## Try an audit

Invoke the Skill and give it one decision to make. Start with a redacted excerpt and add runtime evidence only if it could change the recommendation.

> We changed models. Our instructions require reading the whole style guide before every edit, and the release gate independently checks links and quotes. Audit those two rules using only this excerpt. Give me the smallest proposed change and a regression check. Keep this read-only and make no external calls.

The audit can propose loading the relevant style-guide section on demand while retaining the release gate. Test an edit governed by a rule outside the obvious chapter to see whether the narrower instructions miss it. The excerpt supports a proposal. A live trace or paired trial would establish what workers load or what changes in practice.

## How it works

1. **Trace the active configuration.** Identify the instructions, tool settings, and limits the task actually sees. Include worker or resumed paths when the change affects them.
2. **Recover the purpose of each rule.** Look for workarounds, unnecessary repeated checks, and missing controls. Preserve requirements such as permission checks, independent correctness checks, and hard limits.
3. **Isolate the cause.** Separate interface failures from behavior changes. Compare harnesses on the same target model and runtime when testing the effect of a configuration change.
4. **Make a decision from evidence.** Report the rule location, proposed change, evidence, and regression check. Distinguish hypotheses and observed behavior from measured effects.

Request an audit after a model or runtime migration, when a Skill starts triggering on the wrong requests, or when considering a change to review steps, retries, or tool routing. The [report template](assets/audit-report.md) and [synthetic cases](evals/README.md) support repeatable reviews.

## Authorization and rollout

Start with a scoped audit and proposal. Prefer synthetic or redacted excerpts because prompt text may reach the model provider even when tools are idle. Edits, code execution, delegation, external tools or transfers, paid trials, and deployments need authorization covering their effects and limits. Enforce permissions at execution and treat live hot-reload as deployment.

Before rollout, decide when to stop or roll back, and exercise a compatible fallback or safe disable path with representative state and in-flight work. Account for effects already committed before replaying any job.

See [runtime diagnosis](references/runtime.md), [paired evaluation](references/evaluation.md), and [security and privacy](SECURITY.md).

## Project notes

Read the [design and primary references](docs/design.md), [changelog](CHANGELOG.md), or [release notes](RELEASE_NOTES.md). This is an independent project. The cited work informs the design. Performance depends on the configuration and tasks you evaluate.

The [MIT License](LICENSE) covers the original project materials. Linked works retain their own terms.
