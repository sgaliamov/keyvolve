# AI harness

This map describes the repository's AI-specific and reusable documentation entry points.

## Repository layout

```
<repository root>
├── AGENTS.md                               repository instructions and project context
├── AI-HARNESS.md                           this harness map
├── README.md                               project entry point and commands
├── TASKS.md                                current tasks and bugs
├── .github/
│   ├── copilot-instructions.md             Copilot entry point
│   └── agents/                             role-specific agent instructions
├── docs/
│   ├── development/
│   │   ├── coding-conventions.md           Rust and repository conventions
│   │   └── privacy.md                      privacy and data-handling rules
│   ├── evaluation/                         scoring and penalty documentation
│   ├── modes/                              CLI mode documentation
│   └── placement-rules.md                  optimization constraint specification
├── .memory/
│   ├── memory.md                           verified reusable project facts
│   └── plans/                              durable task plans
├── darwin/
│   └── generic island-model GA crate
├── cliffa/
│   └── CLI wrapper and shutdown lifecycle
├── src/
│   └── keyboard domain and CLI modes
└── scripts/
    ├── run.ps1                              build and run modes
    ├── test.ps1                             offline workspace tests
    ├── lint.ps1                             Cargo fix, Clippy, and rustfmt
    └── submodules.ps1                       submodule maintenance
```
