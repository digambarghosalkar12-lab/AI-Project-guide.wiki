# Architecture and terminology

[Wiki home](README.md) · [Directory model](Directory-and-Context.md) · [Builder workflow](Builder-Workflow.md)

| Term | Responsibility | Boundary |
| --- | --- | --- |
| Project | Overall work and component map | `PROJECT.md` stays minimal |
| Component | Independently understandable unit | Does not require unrelated context to explain itself |
| Agent | Independent top-level capability | Never embedded in a Plugin |
| Plugin | Separate top-level capability concept | Construction follows Plugin → Skill → MCP |
| Skill | Instructions for a specific capability | Trim to the Plugin’s actual requirements |
| MCP | Interface exposing needed actions | Only required actions and permissions |
| Hook | Automation around verified behaviour | Generated after Plugin, Skills, and MCPs are verified |
| Builder | Guided component construction workflow | Uses immutable sources and editable working copies |
| Checkpoint | Minimal durable continuation record | Preserve evidence, uncertainty, and next position |
| Shadow evaluator | Security or improvement evaluation | Read, test, report; cannot modify the real project |

![Independent Agents and the Plugin to Skill to MCP hierarchy, with Hooks built last.](../assets/articles/ai-native-framework/capabilities.svg)

## Locked invariants

- `GLOBAL-RULES.md` governs all framework work.
- Agents and Plugins are separate top-level concepts. A capability relationship does not authorise embedding an Agent inside a Plugin.
- Existing Skills are reference material only. Build trimmed Plugin-specific Skills.
- Build one Skill/MCP capability unit at a time; do not expand permissions for hypothetical future needs.
- No particular vendor, model, or MCP service is mandatory.
- Security and improvement evaluators have no authority to change the real project.

See [validation rules](Validation-and-Failure.md) for what these boundaries mean at acceptance time.
