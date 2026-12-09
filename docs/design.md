# Design and primary references

A harness supplies the instructions, tools, execution loop, checks, and state around a model. A change to the model or the environment can change what the harness needs to provide.

| Question | Approach |
| --- | --- |
| Does this instruction still help? | Trace the rule to the failure it addresses. Consider a narrower rule or removal after testing that failure. |
| What governs the actual task? | Check loading, precedence, model aliases, tool policy, and relevant worker or resumed paths. |
| Is this a compatibility problem? | Reproduce the interface rejection before attributing a behavior change to the model or prompt. |
| What should the comparison hold fixed? | Hold the target model and runtime fixed when comparing harnesses. Keep hard acceptance gates ahead of efficiency. |
| Can the change be reversed safely? | Exercise the fallback with representative state. Account for work already in flight or committed. |

## Sources

- **OpenAI.** Revisit old instructions as models change, and give agents access to the context and feedback they need on the active task. [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) · [Harness engineering](https://openai.com/index/harness-engineering/)
- **OpenAI.** Establish a baseline, make a change, and check it against defined outcomes using repeatable Skill evals. [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)
- **Anthropic.** Revisit verification rituals, rigid solution paths, and misleading resource signals as models improve. [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- **Anthropic.** Design the context available to an agent, and evaluate outcomes and trajectories with suitable graders. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- **Agent Skills.** Use a small entry point and load supporting resources when they are needed. [Specification](https://agentskills.io/specification) · [Best practices](https://agentskills.io/skill-creation/best-practices)

These links provide design background. The Skill and fixtures are maintained by this independent project and do not bundle or require the linked materials.
