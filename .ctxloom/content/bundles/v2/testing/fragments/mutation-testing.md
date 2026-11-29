---
tags:
  - testing
  - mutation
  - quality
content_hash: sha256:56641fd598c790c9aea6b09c02ce9d073d4b0c8c954f3440451581b1c99c66e0
---
# Mutation Testing

Validate test quality by verifying tests catch code mutations. High coverage + low mutation kill rate = false confidence.

## Workflow

Rust and Go: Cherenkov (`cherenkov`). It applies each mutant under the debugger (GDB for Rust, Delve for Go) and writes no source, so it needs no worktree or copy of the tree.

```bash
cherenkov plan .                                  # the mutants it would run
cherenkov run . -f 'src/parser.rs' --test-workspace false
```

- `-f <glob>` (repeatable) keeps the mutants of the files you changed; judge only what you changed.
- `--test-workspace false` judges each mutant by its own crate's tests (the default; a dependent's tests should not be what kills it).
- It reads `.cargo/mutants.toml` as cargo-mutants did, and `--verdicts .cherenkov/verdicts.jsonl` writes a diffable, committable verdict file.
- Prefer the project's own recipe (`just mutants ...` or its gate) when it has one.

## Target Kill Rates

| Code Type | Target |
|-----------|--------|
| Pure utilities, validators | 90%+ |
| Business logic, state machines | 85%+ |
| Orchestration, coordinators | 70%+ |
| Framework glue, adapters | 50%+ |

## Skip

- Generated code (`*.pb.rs`, `src/proto/`)
- Trivial delegation
- Framework boilerplate