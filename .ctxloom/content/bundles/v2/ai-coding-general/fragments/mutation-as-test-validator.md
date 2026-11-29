---
tags:
  - ai
  - coding
  - best-practices
  - workflow
  - testing
  - mutation-testing
  - validation
content_hash: sha256:def8faf3f5002f356ea8d52c62598c85f288745769f4e1f9f19747f17ef8170e
---
# Mutation Testing as a Test Validator

Passing tests are not proof that tests are good. Mutation testing is the deterministic check.

LLMs produce plausible-looking tests at scale; "plausible" is not "meaningful." Mutation testing catches the failure modes: tautological assertions (`assert_eq!(result, calculate(5, 3))` always passes), missing edge cases at boundaries, and implementation-coupled tests that are brittle to refactor but blind to real bugs.

## Workflow Integration

After the TDD round-trip:

1. LLM writes tests
2. You review tests
3. LLM implements
4. **Run mutation testing**
5. Analyze survivors: which behaviors are not actually tested?
6. Add tests that kill survivors, or accept the gap explicitly

## Tools

- Rust and Go: `cherenkov` (debugger-driven; no worktree)
- Java: `pitest`
- Python: `mutmut`, `cosmic-ray`
- JS/TS: `stryker`

## Target Kill Rates

| Code shape | Target |
|---|---|
| Pure utility functions | 80-90%+ |
| Business logic | 80-90% |
| Framework glue delegating to tested core | 60-70% |
| Logging-only paths | survivors acceptable |

Teams with 80-90% code coverage routinely discover 30% mutation kill rates on first adoption. Coverage measures execution; mutation testing measures verification.

## Anti-Patterns

- Treating high code coverage as test quality.
- Killing a surviving mutant by adding `assert!(true)` adjacent to the line. Score goes up; signal goes to zero.