# Directory and context model

[Wiki home](README.md) · [Architecture](Architecture.md) · [Builder workflow](Builder-Workflow.md)

## Logical organisation

The following is illustrative. Only the named governing/map/plan/template files reflect names in the available architecture summary; the remaining folder names are explanatory choices, not a required filesystem schema. This article repository documents the framework and does not install this example tree.

```text
project/
├── GLOBAL-RULES.md           # Framework’s highest-precedence rules
├── PROJECT.md                # Minimal map
├── PLAN.md                   # Design/build-time material
├── agents/                   # Independent Agent components
├── plugins/                  # Separate Plugin components
│   └── example-plugin/
│       ├── skills/           # Trimmed capability instructions
│       ├── mcp/              # Required actions and access only
│       └── hooks/            # Built after verification
├── builders/
│   └── example-builder/
│       ├── GUIDE.md          # Immutable master
│       ├── templates/        # Immutable masters
│       └── STATE.template.yaml # Immutable state template
├── working/                  # Editable template/state copies
└── checkpoints/              # Minimal continuation records
```

Do not infer that nesting a file makes it part of active context. Do not interpret the example as allowing Agents inside Plugins. Keep secrets outside Markdown, templates, checkpoints, and source control.

## Load by purpose

| Material | Loading role |
| --- | --- |
| Global rules | Governing constraints |
| Project map | Locate relevant components |
| Component context | Load when that component is needed |
| Builder guide and working copy | Relevant construction task |
| Continuation checkpoint | Resume the current position |
| `PLAN.md` | Design/build context; no automatic production-runtime loading |
| Unrelated guides, Skills, and history | Do not preload merely because they exist |

![Minimum context loading, durable state, and checkpoint/compaction around 70 percent usage.](../assets/articles/ai-native-framework/context.svg)

## Durable continuation

At approximately 70% context usage: checkpoint → compact → reload minimum continuation context → resume. Preserve the information needed to continue correctly, not the entire conversation.

A useful checkpoint can record the objective, active component, locked decisions, completed work, check results and evidence locations, unresolved failures, approval position, and next action. These are suggested contents, not a newly mandated state schema. Work in copies of the applicable state template. Never replace an unresolved result with an optimistic completion label during compaction.
