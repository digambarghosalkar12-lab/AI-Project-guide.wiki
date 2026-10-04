# Validation, failure, and shadow evaluation

[Wiki home](README.md) · [Architecture](Architecture.md) · [Builder workflow](Builder-Workflow.md)

## Acceptance checks

| Check | Evidence to inspect |
| --- | --- |
| Global precedence | Working decisions conform to `GLOBAL-RULES.md` |
| Component independence | Purpose and boundaries understandable without unrelated material |
| Capability ownership | No Agent embedded in a Plugin |
| Skill scope | Instructions trimmed to the Plugin’s actual needs |
| Least privilege | Only required MCP actions and permissions exposed |
| Immutable masters | Guides/templates unchanged; working copies carry edits |
| Functional behaviour | Capability exercised against requirements, with results preserved |
| Hook ordering | Plugin, Skills, and MCPs verified before Hook generation |
| Context discipline | Minimal map; lazy loading; `PLAN.md` not automatically loaded at runtime |
| Continuation | Checkpoint supports resumption and retains unresolved issues |
| Secret handling | No secret values in Markdown, templates, checkpoints, or source control |

This table translates locked decisions into review questions; it does not substitute for the relevant Builder guide or its functional tests.

## Failure workflow

Record the attempted action and observed result. Preserve relevant evidence and uncertainty. Diagnose before attempting a correction. A retry needs a reason, such as a changed input or a corrected cause; do not repeat an unchanged action blindly.

Repeated unresolved failures stop automation and escalate to manual intervention. The available architecture does not specify a universal numeric retry limit. Report what was attempted, what remains unresolved, why progress stopped, and what decision or correction is required. Failed or uncertain work is never marked successful, including during registration or compaction.

## Shadow evaluation

![Real project input enters isolated evaluation; reports return for review without project modification.](../assets/articles/ai-native-framework/shadow.svg)

Both security and improvement evaluators may read, test, and report. They cannot modify the real project. Keep evaluation separate, record findings and test limitations, and submit candidate changes for review. Accepted changes follow the normal approved Builder lifecycle; a report does not itself authorise an edit or bypass validation.

For example, an evaluator may identify overly broad MCP access and propose a smaller permission set. It reports evidence from isolated tests. It does not silently change production permissions. The build workflow implements and verifies any accepted correction.
