# Project: ikeya

## Read order

- Read [README.md](README.md) and the nearest folder-level `AGENTS.md`, if present.
- Before non-trivial changes, read the relevant functional docs and `.memory/memory.md`. Use [AI-HARNESS.md](AI-HARNESS.md) to find documentation and harness files.
- Follow [coding conventions](docs/development/coding-conventions.md) for implementation and validation.

## Development rules

- Keep keyboard logic in `src/`, the generic GA in `darwin/`, and CLI lifecycle in `cliffa/`, separate from scoring and optimization.
- Keep changes surgical and preserve unrelated worktree changes.
- Functional docs are the spec; update them in place for intentional observable changes.
- Commit only on explicit request. Do not run deployment or other operational commands.
- Never add secrets, real customer data, or payloads to code, docs, prompts, tests, or logs.

## Shared local memory

- Store reusable facts and decisions in `.memory/memory.md`; verify them against current code and instructions and remove stale facts.
- Read relevant `.memory/plans/` files before resuming work. Save plans as `.memory/plans/<topic>.md` and update them after feedback.
- Do not force-add `.memory/` files to Git.

## Response style

- Lead with the result. Use short bullets or steps and exact terms; skip filler and repetition.
- Questions are questions, not commands; ask when a decision or fact is missing.
- Normal prose for security warnings, irreversible actions, ordered procedures, code, or commit text.
