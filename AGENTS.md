# Project: ikeya

Keyboard layout optimizer. Evolves 30-slot layouts with `darwin`, an island-model genetic algorithm.

## Read order

- Read `README.md`, this file, and the nearest folder-level `AGENTS.md`.
- Read relevant docs under `docs/` and `.memory/memory.md` before non-trivial changes.
- Use [AI-HARNESS.md](AI-HARNESS.md) to find harness files and documentation entry points.
- Keep persistent context in `.memory/memory.md`, `.memory/plans/`, and existing project docs.

## Crates

- `darwin/`: generic island-model GA engine. It has no keyboard-domain knowledge.
- `cliffa/`: thin CLI wrapper. `AppHandle` signals shutdown.
- `src/`: keyboard-domain models, evaluator, constraints, modes, configuration, and GA wiring.

## Key types

- `KeysGenome = Vec<char>`: 30 slots; index is the physical slot, `` ` `` is `EMPTY_SLOT`.
- `Keys = FxHashMap<char, u8>`: character to slot index.
- `Layout`: wraps `Keys`; display is `"abcde,fghij,..."`, left slots 0-14 and right slots 15-29.
- `Keyboard`: effort groups and left-hand bigram pairs; right-hand costs use symmetry.
- `ScoreResult`: effort, split, switches, and fitness metrics.
- `LayoutEvaluator`: precomputes bigram effort and scores corpora.

## GA wiring

- `generate`, `mutate`, `NoopCrossover`, evaluator, and callback are injected into `GeneticAlgorithm`.
- `OptimizerState` holds `LayoutEvaluator`, `AppHandle`, `Arc<PlacementConstraints>`, and `mutation_count`.
- `OptimizationConfig` rejects unknown keys; `rolls` is not supported.
- Seeds from dumps or input files are repaired before GA execution; invalid genomes receive `-inf` fitness.

## Placement and scoring

- `OptimizationConfig` covers frozen, blocked, allowed, left/right, and same-side placements.
- `OptimizationConfig::compile()` creates `PlacementConstraints`; contradictions fail before generation.
- One matching solver handles generate, mutate, and repair. Repair seeds before GA runs.
- `Fitness = fitness_scale / (effort * penalty)`; higher is better.
- Penalty and metric definitions live in `docs/evaluation/` and placement rules in `docs/placement-rules.md`.

## Data

- `data/keyboard.json`: effort groups, bigram pair costs, and penalty coefficients.
- `data/layouts.csv`: layout groups, name, fitness, and metric columns.
- `data/synthesised`: fake-word corpus used during optimization.
- `ikeya.yaml`: top-level configuration deserialized into `Config`.

## Development rules

- Keep keyboard-domain logic out of `darwin/`; keep CLI lifecycle out of scoring and optimization.
- Preserve documented behavior and existing public contracts unless the change is intentional.
- Trace configuration, constraints, generation, mutation, seed repair, evaluator, output, and tests together.
- Invalid inputs fail explicitly; do not return silent success-shaped fallbacks.
- Follow [coding conventions](docs/development/coding-conventions.md) and [privacy rules](docs/development/privacy.md).
- Docs are the spec. Update existing functional docs for intentional observable behavior changes.
- Do not commit code unless the user explicitly requests a commit.
- Do not run deployment or other operational commands.
- Never add secrets, real customer data, or payloads to code, docs, prompts, tests, or logs.
- Keep changes surgical and preserve unrelated worktree changes.

## Shared local memory

- Read `.memory/memory.md` and relevant `.memory/plans/` files before continuing saved work.
- Store reusable, verified project facts and decisions in `.memory/memory.md`.
- Store task plans in `.memory/plans/<topic>.md`; update plans after feedback and remove stale facts.
- Do not store secrets or force-add `.memory/` files to Git.
- Verify saved facts against current code and instructions.

## Validation

- Use `.\scripts\test.ps1` for offline workspace documentation and target tests.
- Use `.\scripts\lint.ps1` only when auto-fixing is appropriate; it modifies files.
- Review lint/test diffs for unrelated changes.

## Response style

- Lead with the result.
- Use short bullets or steps. Use exact technical terms.
- No filler, intros, narration, or repetition.
- Questions are questions, not commands; ask when a decision or fact is missing.
- Normal prose for security warnings, irreversible actions, ordered procedures, code, or commit text.
