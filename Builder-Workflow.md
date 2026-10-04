# Builder workflow

[Wiki home](README.md) · [Context model](Directory-and-Context.md) · [Validation rules](Validation-and-Failure.md)

## Locked sequence

Global Rules → Guide → Working Template/State → Discussion → Checkpoint → Approval → Generate → Validate → Functional Test → Register → Compact → Resume

![Builder sequence and recursive construction of one Skill/MCP capability at a time.](../assets/articles/ai-native-framework/builder.svg)

| Stage | Operational meaning |
| --- | --- |
| Global Rules | Establish the governing boundaries |
| Guide | Load the relevant Builder guide |
| Working Template/State | Copy immutable sources; edit only working copies |
| Discussion | Resolve requirements and capability scope |
| Checkpoint | Preserve the agreed position for review and continuation |
| Approval | Obtain the approval required by the Builder flow before generation |
| Generate | Produce the scoped capability |
| Validate | Check requirements and architecture conformance |
| Functional Test | Exercise actual behaviour and permission boundaries |
| Register | Record the verified capability; never register uncertainty as success |
| Compact | Reduce context after preserving continuation state |
| Resume | Reload only what the next step needs |

Master `GUIDE.md`, templates, and `STATE.template.yaml` are read-only. Requirements or implementation decisions belong in working copies, not edits to master material.

## Recursive Plugin construction

1. Establish the Plugin’s bounded requirements.
2. Select one Skill/MCP capability unit.
3. Consult existing Skills as reference; create a trimmed Plugin-specific Skill.
4. Expose only the MCP actions and permissions required for that unit.
5. Generate, validate, and functionally test it through the Builder lifecycle.
6. Preserve the result and return to the parent Plugin scope before selecting the next unit.
7. Verify the assembled Plugin and its Skills/MCPs.
8. Generate Hooks only after these prerequisites are verified. Validate and test the resulting automation before treating it as complete.

Agents remain independent throughout. This recursion is not a mechanism for nesting an Agent inside a Plugin.

## Worked example (illustrative)

A document-reading Plugin needs a Skill that retrieves one selected document. Start with that read capability and narrow access. Verify an allowed read and the handling of disallowed access. Preserve the results before expanding scope. Do not add write permissions merely because a future feature might use them. The example requires no particular provider, model, or named MCP service.
