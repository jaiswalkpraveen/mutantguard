# Roadmap

## Current stage

MutantGuard is currently a portfolio-stage concept with an internal proof-of-concept harness.

The current POC has proven:

- a mutation can be applied temporarily
- focused backend tests can be executed
- source can be restored
- result can be classified as `KILLED`, `LIVED`, or `NOT_VIABLE`

The next important milestone is to demonstrate a real test-quality improvement:

```text
LIVED mutant -> add targeted test -> same mutant becomes KILLED
```

## Version roadmap

| Version | Name | Scope | Success criteria |
|---|---|---|---|
| V0 | Manual harness | One hardcoded mutation | Mutation loop works end-to-end |
| V1 | Business-rule mutation set | 3-5 backend domain mutations | At least one meaningful `LIVED` mutant found |
| V2 | Config-driven runner | YAML/JSON mutation definitions | Add mutations without editing source code |
| V3 | Reporting | CLI table + Markdown report | Shareable output for engineering review |
| V4 | AI-assisted suggestions | Generate tests for `LIVED` mutants | AI tests accepted only if mutant becomes `KILLED` |
| V5 | Multi-language support | Go, TypeScript, Python, Java adapters | Same concept works across stacks |
| V6 | CI advisory mode | Run on selected PRs/packages | Non-blocking report in CI |
| V7 | Quality gate mode | Block critical modules only | Stable mutation suite protects high-risk logic |

## Near-term tasks

### V1: More backend business mutations

Add mutations such as:

- terminal state guard removal
- lifecycle state mapping change
- KYC status mapping change
- account status active/blocked mapping change
- previous-state restoration rule change

Goal:

```text
Find test gaps, not just prove existing tests are strong.
```

### V2: Config file

Example future config:

```yaml
mutations:
  - name: terminal-state-guard
    file: examples/account-domain/lifecycle_transition_service.go
    find: "if state.IsTerminal() {"
    replace: "if false {"
    test: "go test ./examples/account-domain -count=1"
```

### V3: Report format

Example report:

```text
Target: examples/account-domain
Baseline: PASS
Mutants: 10
Killed: 7
Lived: 2
Not viable: 1
Mutation score: 77.7%
```

### V4: AI-assisted test improvement

AI should not be used as a blind generator.

Acceptance rule:

```text
Generated test must pass normally AND kill the target mutant.
```

If it does not kill the mutant, reject it.

## Long-term vision

MutantGuard becomes an internal quality tool for backend teams:

- run locally during development
- run in CI advisory mode
- highlight weak test areas
- suggest targeted tests
- provide before/after quality evidence

The value is not more tests.

The value is stronger tests that prove they catch business-rule defects.
