---
source_sha256: 25dd4b9e9a3d198e8d259838027a7a0b9412b03fa5689df4b606228c07142798
---
# Mutation Testing
Validate test quality: verify tests catch code mutations. High coverage + low mutation kill rate = false confidence.

## Workflow
Rust and Go: Cherenkov, which applies mutants under the debugger (GDB, Delve) and writes no source: no worktree needed.
```bash
cherenkov plan .
cherenkov run . -f 'src/parser.rs' --test-workspace false
```
- `-f <glob>`: only the files you changed. `--test-workspace false`: each mutant judged by its own crate's tests.
- Reads `.cargo/mutants.toml`; `--verdicts .cherenkov/verdicts.jsonl` writes a committable verdict file.
- Prefer the project's own recipe (`just mutants ...`) when it has one.

## Target Kill Rates
- Pure utilities, validators: 90%+
- Business logic, state machines: 85%+
- Orchestration, coordinators: 70%+
- Framework glue, adapters: 50%+

## Skip
- Generated code (`*.pb.rs`, `src/proto/`)
- Trivial delegation
- Framework boilerplate
