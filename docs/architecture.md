# Architecture

## Design principle

MutantGuard should be boring, deterministic, and auditable.

It should not blindly trust generated tests or AI output. Every accepted test improvement must prove value by killing a meaningful mutant.

## High-level architecture

```mermaid
flowchart LR
    A[Source code] --> B[Mutation selector]
    C[Existing tests] --> D[Test executor]
    E[Mutation config] --> B
    B --> F[Mutation applicator]
    F --> D
    D --> G[Result classifier]
    G --> H[Reporter]
    G --> I[AI test suggester]
    I --> J[Test candidate]
    J --> D
    H --> K[Markdown/HTML report]
```

## Core components

### 1. Mutation selector

Chooses meaningful mutation points.

Examples:

- invert validation condition
- change status mapping
- remove terminal-state guard
- alter allowed transition
- change eligibility result
- remove access restriction

### 2. Mutation applicator

Applies mutation safely:

1. read original file
2. verify exact target occurs once
3. write mutated version
4. run tests
5. restore original file

The source tree must be restored even when tests fail or panic.

### 3. Test executor

Runs the smallest relevant test command.

Example:

```bash
go test ./examples/account-domain -count=1
```

Why focused commands matter:

- faster feedback
- less flakiness
- easier diagnosis
- avoids unrelated integration setup

### 4. Result classifier

Classifies mutation result:

| Status | Rule |
|---|---|
| KILLED | Tests fail after mutation |
| LIVED | Tests pass after mutation |
| NOT_VIABLE | Compile/test setup fails due invalid mutation |

### 5. Reporter

Produces output for engineers and leads:

- mutation name
- target file/function
- test command
- result
- reason
- suggested test gap
- before/after score

### 6. AI test suggester - future

For `LIVED` mutants, AI can receive:

- original code
- mutation diff
- existing tests
- failure/survival result
- project test style

AI proposes a focused test, but MutantGuard accepts it only if it kills the mutant.

## Future plugin architecture

```mermaid
flowchart TD
    A[MutantGuard CLI] --> B[Language adapter]
    B --> C[Go adapter]
    B --> D[TypeScript adapter]
    B --> E[Python adapter]
    B --> F[Java adapter]

    C --> C1[go test]
    D --> D1[StrykerJS / Vitest / Jest]
    E --> E1[pytest / mutmut]
    F --> F1[PIT / Maven / Gradle]
```

## Safety requirements

- never leave source files mutated after execution
- fail fast if mutation target is ambiguous
- avoid generated code by default
- avoid slow integration commands in first phase
- produce transparent logs
- keep AI optional
- support local/internal LLM mode for private codebases

## Recommended first implementation path

1. hardcoded Go mutation harness
2. multiple domain-rule mutations
3. YAML/JSON mutation config
4. CLI report
5. AI suggestion mode
6. CI advisory mode
