# Model Upgrade Audit

[简体中文](#简体中文) · [English](#english)

## 简体中文

**Evolve your harness as models evolve.**

一个用于审计和迭代 Prompt、Skills 与 Agent Harness 的 Agent Skill，让它们随模型能力一起演化。

Harness 包含模型运行时所用的指令、工具、执行循环、检查和状态。模型升级后，为弥补旧能力而加的规则可能已经多余。运行环境变化后，实际加载的指令、工作代理可用的工具或任务恢复方式也可能改变。这个 Skill 从任务实际使用的配置入手，找出可精简的旧规则、需要修复的兼容问题，以及遗漏的控制。

普通 Prompt 优化通常从措辞入手。Model Upgrade Audit 还会追查每条规则保护了什么、哪些执行路径实际收到它，以及什么证据足以支持修改。审计可以建议保留、缩小适用范围、替换规则，或增补缺失的检查。

### 安装

1. 在 [v0.2.1 Release 的附件区](https://github.com/HongyuChern/model-upgrade-audit/releases/tag/v0.2.1) 下载 `model-upgrade-audit-v0.2.1.zip` 及对应的 `.zip.sha256` 文件。在下载目录运行 `shasum -a 256 -c model-upgrade-audit-v0.2.1.zip.sha256` 或 `sha256sum -c model-upgrade-audit-v0.2.1.zip.sha256`，校验通过后继续。
2. 解压 ZIP，将完整的 `model-upgrade-audit/` 目录复制到宿主的项目级 Skill 目录。让 `references/`、`assets/` 与 `SKILL.md` 保持同级。

| 宿主 | 安装后入口文件相对于项目根目录的路径 | 在宿主中调用 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/model-upgrade-audit/SKILL.md` | 输入 `$`，选择 `model-upgrade-audit` 以插入 `$model-upgrade-audit` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/model-upgrade-audit/SKILL.md` | 输入 `/model-upgrade-audit` |

从项目中新开会话。若找不到 Skill，检查是否多套了一层目录，或已有同名安装。其他宿主可按自己的流程导入，也可将 `SKILL.md` 和相关参考文件作为上下文提供。本包采用 [Agent Skills 格式](https://agentskills.io/specification)，无需单独的运行器、API Key 或厂商 SDK。登录、费用和数据政策遵循宿主规定。

### 试一次审计

调用 Skill 时，先给出一个具体的判断问题。可以从脱敏片段开始，在运行证据可能改变结论时再补充。

> 我们换了模型。原指令要求每次编辑前通读整份风格指南，发布前另有一道独立检查核对链接和引文。请仅根据这个片段审计这两条规则，给出最小修改建议以及一项回归检查。保持只读，不调用外部服务。

审计可以建议按需读取风格指南中的相关章节，同时保留发布检查。可选一次受其他章节条款约束的编辑，测试按需读取是否会漏掉要求。仅凭片段可以提方案，实际加载情况与变更效果还需要运行记录或对照试验。

### 工作机制

1. **追查实际生效的配置。** 找出任务真正收到的指令、工具设置和限制。若变更影响工作代理或恢复中的任务，也核对这些执行路径。
2. **追溯每条规则的用途。** 查找旧模型的补偿措施、重复检查和缺失的控制。保留权限校验、独立正确性验证和硬性上限等要求。
3. **定位变化原因。** 分开处理接口故障与行为变化。要评估配置变更的影响，在同一目标模型与运行环境上比较两套 Harness。
4. **依据证据作出判断。** 给出规则位置、修改建议、依据和回归检查。区分假设、观察到的行为和实际测得的效果。

在模型或运行环境迁移后、Skill 开始误触发时，或考虑调整评审、重试机制或工具路由时，可以主动请求审计。可用[审计报告模板](assets/audit-report.md)和[合成用例](evals/README.md)复查决策。

### 授权与上线

先在限定范围内审计并给出建议。优先使用合成或脱敏材料，因为即使工具闲置，输入也可能发往模型服务。编辑、执行代码、委派、调用外部工具或传输数据、付费评测和部署都需要涵盖其影响和限额的授权。权限须在执行层落实，会热加载到线上服务的改动按部署处理。

上线前明确停止和回滚条件，用有代表性的状态及在途任务演练回退或安全停用。重新执行任务前，先厘清已经提交的操作及其影响。

参阅[运行诊断](references/runtime.md)、[对照评测](references/evaluation.md)和[安全与隐私](SECURITY.md)。

### 项目资料

参阅[设计与一手资料](docs/design.md)、[版本记录](CHANGELOG.md)或[发行说明](RELEASE_NOTES.md)。这是一个独立开源项目。引用资料用于说明设计依据。实际效果取决于使用者评测的配置和任务。

项目原创材料采用 [MIT 许可证](LICENSE)。链接指向的作品遵循各自条款。

---

## English

**Evolve your harness as models evolve.**

An agent skill for auditing and evolving prompts, skills, and harnesses as models improve.

A harness supplies the instructions, tools, execution loop, checks, and state around a model. A model upgrade can make a workaround obsolete. A runtime upgrade can change which instructions load, which tools a worker can use, or how jobs resume. This Skill reviews the configuration that actually governs the task so you can simplify outdated instructions, fix compatibility problems, and spot missing controls.

A prompt optimizer typically works on wording. Model Upgrade Audit also asks what each rule protects, whether it reaches the relevant execution paths, and what evidence would justify changing it. It can recommend keeping a rule, tightening its scope, replacing it, or adding a missing check.

### Install

1. Download `model-upgrade-audit-v0.2.1.zip` and its `.zip.sha256` file from the [v0.2.1 Release assets](https://github.com/HongyuChern/model-upgrade-audit/releases/tag/v0.2.1). From the download folder, run `shasum -a 256 -c model-upgrade-audit-v0.2.1.zip.sha256` or `sha256sum -c model-upgrade-audit-v0.2.1.zip.sha256`. Continue after the check succeeds.
2. Extract the ZIP and copy the entire `model-upgrade-audit/` folder into the host's project-level skills directory. Keep `references/` and `assets/` alongside `SKILL.md`.

| Host | Installed entry point relative to the project root | Invoke in the host |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/model-upgrade-audit/SKILL.md` | Type `$` and select `model-upgrade-audit` to insert `$model-upgrade-audit` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/model-upgrade-audit/SKILL.md` | Enter `/model-upgrade-audit` |

Start a fresh session from the project. If the Skill is missing, check for an extra folder level or a same-named installation. For another host, follow its Skill import workflow or provide `SKILL.md` and the relevant supporting files as context. The package follows the [Agent Skills format](https://agentskills.io/specification) and needs no separate runner, API key, or provider SDK. Host authentication, billing, and data policies still apply.

### Try an audit

Invoke the Skill and give it one decision to make. Start with a redacted excerpt and add runtime evidence only if it could change the recommendation.

> We changed models. Our instructions require reading the whole style guide before every edit, and the release gate independently checks links and quotes. Audit those two rules using only this excerpt. Give me the smallest proposed change and a regression check. Keep this read-only and make no external calls.

The audit can propose loading the relevant style-guide section on demand while retaining the release gate. Test an edit governed by a rule outside the obvious chapter to see whether the narrower instructions miss it. The excerpt supports a proposal. A live trace or paired trial would establish what workers load or what changes in practice.

### How it works

1. **Trace the active configuration.** Identify the instructions, tool settings, and limits the task actually sees. Include worker or resumed paths when the change affects them.
2. **Recover the purpose of each rule.** Look for workarounds, unnecessary repeated checks, and missing controls. Preserve requirements such as permission checks, independent correctness checks, and hard limits.
3. **Isolate the cause.** Separate interface failures from behavior changes. Compare harnesses on the same target model and runtime when testing the effect of a configuration change.
4. **Make a decision from evidence.** Report the rule location, proposed change, evidence, and regression check. Distinguish hypotheses and observed behavior from measured effects.

Request an audit after a model or runtime migration, when a Skill starts triggering on the wrong requests, or when considering a change to review steps, retries, or tool routing. The [report template](assets/audit-report.md) and [synthetic cases](evals/README.md) support repeatable reviews.

### Authorization and rollout

Start with a scoped audit and proposal. Prefer synthetic or redacted excerpts because prompt text may reach the model provider even when tools are idle. Edits, code execution, delegation, external tools or transfers, paid trials, and deployments need authorization covering their effects and limits. Enforce permissions at execution and treat live hot-reload as deployment.

Before rollout, decide when to stop or roll back, and exercise a compatible fallback or safe disable path with representative state and in-flight work. Account for effects already committed before replaying any job.

See [runtime diagnosis](references/runtime.md), [paired evaluation](references/evaluation.md), and [security and privacy](SECURITY.md).

### Project notes

Read the [design and primary references](docs/design.md), [changelog](CHANGELOG.md), or [release notes](RELEASE_NOTES.md). This is an independent project. The cited work informs the design. Performance depends on the configuration and tasks you evaluate.

The [MIT License](LICENSE) covers the original project materials. Linked works retain their own terms.
