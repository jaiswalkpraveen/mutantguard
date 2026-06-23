# MutantGuard

> Mutation-guided test quality for backend business rules.

MutantGuard is a portfolio-stage project exploring a simple but important question:

> If a critical business rule is subtly broken, will our tests actually fail?

Most teams already have unit tests, API tests, integration tests, E2E tests, and coverage reports. Those are necessary, but they do not always prove that tests are strong enough to catch real business-rule defects. MutantGuard uses mutation testing as a quality signal: temporarily introduce a controlled defect, run the relevant tests, restore the source, and report whether the tests caught the defect.

This repository documents the problem, architecture, current proof of concept, limitations, and roadmap for building MutantGuard into an AI-assisted test-quality tool.

---

## Problem being solved

Backend systems often contain high-impact domain rules:

- account lifecycle transitions
- KYC status mapping
- fraud/risk restrictions
- payment or withdrawal rules
- eligibility checks
- authorization decisions
- compliance constraints

A test suite can be green while still missing important assertions.

Example:

```text
CI status: green
Coverage: high
API tests: passing
Unit tests: passing
```

But the unanswered question is:

```text
Would the tests fail if a compliance rule was accidentally changed?
Would they catch a closed account becoming active again?
Would they catch a verified user becoming unverified due to a bad mapping?
Would they catch a missing access restriction?
```

MutantGuard targets this gap.

---

## Why normal test automation is not enough

MutantGuard does **not** replace unit, API, integration, UI, or E2E tests. It measures whether those tests are strong enough.

| Test type | What it proves | What it may miss | How MutantGuard helps |
|---|---|---|---|
| Unit tests | A function or service behaves correctly for written scenarios | Assertions may be weak or incomplete | Mutates the unit-level rule and checks whether tests fail |
| API tests | GraphQL/REST flows work through service boundaries | Domain-level gaps can be hidden behind broad response checks | Mutates the underlying rule and verifies API tests detect behavior change |
| Integration tests | Components work together with DB/cache/services | Expensive, slower, and often not exhaustive for rule combinations | Prioritizes focused mutations before broad integration validation |
| UI/E2E tests | User journeys work end-to-end | Too high-level to diagnose exact backend rule gaps | Keeps E2E for workflow confidence, mutation testing for rule confidence |
| Coverage | Code was executed | Executed code may not be asserted meaningfully | Mutation score asks whether tests detect wrong behavior |

### Key distinction

Coverage asks:

```text
Did the test execute this code?
```

Mutation testing asks:

```text
Would the test fail if this code was wrong?
```

That second question is the core of MutantGuard.

---

## Mutation status meanings

| Status | Meaning | Interpretation |
|---|---|---|
| `KILLED` | Tests failed after the mutation | Good: the test suite caught the fake bug |
| `LIVED` | Tests still passed after the mutation | Risk: tests missed the fake bug |
| `NOT_VIABLE` | Mutation broke compilation or test setup | Noise: exclude from quality scoring |

In mutation testing, a test failure after mutation is a success signal.

---

## Workflow

```mermaid
flowchart TD
    A[Select critical business rule] --> B[Run baseline tests]
    B --> C{Baseline green?}
    C -- No --> C1[Fix existing test/build instability first]
    C -- Yes --> D[Apply temporary mutation]
    D --> E[Run focused tests again]
    E --> F[Restore original source]
    F --> G{Did tests fail?}
    G -- Yes --> H[KILLED: rule is protected]
    G -- No --> I[LIVED: test gap found]
    I --> J[Add or generate targeted test]
    J --> K[Re-run mutation]
    K --> L{Now killed?}
    L -- Yes --> M[Accept test improvement]
    L -- No --> N[Reject weak test and iterate]
```

---

## Architecture vision

```mermaid
flowchart LR
    subgraph Input
        A[Source code]
        B[Existing tests]
        C[Mutation config]
    end

    subgraph MutantGuard
        D[Rule scanner]
        E[Mutation runner]
        F[Test executor]
        G[Result classifier]
        H[Report generator]
        I[AI test suggester - future]
    end

    subgraph Output
        J[Mutation report]
        K[Surviving mutants]
        L[Test improvement suggestions]
        M[Before/after mutation score]
    end

    A --> D
    B --> F
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    H --> J
    H --> K
    I --> L
    H --> M
```

---

## Current proof of concept

The current internal POC is focused on **unit-level mutation testing for backend domain logic**.

The first tested scenario:

```text
Target: backend domain service lifecycle transition logic
Mutation: invert input validation condition
Test layer: focused Go unit tests
Result: KILLED
```

Meaning: when the validation rule was intentionally broken, the existing focused tests failed. That proves this specific rule is protected.

The next milestone is more important:

```text
Find a meaningful LIVED mutant -> add a focused test -> prove it becomes KILLED
```

That will show real test-quality improvement, not just tool execution.

---

## Tech stack

Current POC direction:

| Area | Current choice |
|---|---|
| Primary language | Go |
| Test runner | `go test` |
| First target layer | Unit-level domain/service tests |
| Mutation runner | Small local harness |
| Reporting | Markdown/CLI output planned |
| Diagrams | Mermaid |
| AI usage | Future phase only |

Future stack options:

| Area | Possible tools |
|---|---|
| Go mutation engine | Custom harness, Gremlins if compatible, future adapter interface |
| TypeScript mutation engine | StrykerJS |
| Python mutation engine | mutmut or Cosmic Ray |
| Java mutation engine | PIT |
| AI model | Local LLM, internal LLM gateway, or approved provider |
| CI mode | Advisory first, blocking only after maturity |

---

## Tools evaluated

Two existing Go mutation tools were evaluated during the POC.

| Tool | Result | Decision |
|---|---|---|
| Gremlins | Detected mutants, but reported all as `LIVED` even when manual verification showed at least one mutant should be `KILLED` | Not trusted for the current Go/repo setup |
| go-mutesting | Crashed in older Go tooling/type-checking path with the current Go toolchain | Not viable for the POC |

Because of that, the first POC uses a small local harness:

1. read source file
2. apply exact mutation temporarily
3. run focused tests
4. restore original source
5. classify result

This is intentionally simple. It proves the loop before investing in a reusable framework.

---

## What makes this different from AI test generation

Many AI testing tools focus on:

- generating tests from prompts
- increasing coverage
- self-healing UI tests
- summarizing failures
- creating API or E2E flows

MutantGuard focuses on a stricter acceptance rule:

> A generated test is useful only if it kills a meaningful mutant.

That means AI suggestions are not blindly trusted. They must prove they catch a controlled defect.

```mermaid
flowchart TD
    A[LLM proposes test] --> B[Run normal tests]
    B --> C{Tests pass?}
    C -- No --> D[Reject or repair]
    C -- Yes --> E[Run against surviving mutant]
    E --> F{Mutant killed?}
    F -- Yes --> G[Accept test]
    F -- No --> H[Reject weak test]
```

---

## Limitations

Current limitations:

- POC is not yet a general-purpose mutation framework.
- First harness is intentionally hardcoded.
- Equivalent mutants can create noise.
- Full integration/E2E mutation is slower and harder to isolate.
- AI test generation is not implemented yet.
- Public examples are sanitized and do not include company code.
- Mutation testing is a quality signal, not a guarantee of correctness.

Operational limitations:

- Needs deterministic tests.
- Needs stable test data.
- Needs careful mutation selection.
- Should start advisory, not blocking CI.

---

## Roadmap

| Version | Scope | Goal |
|---|---|---|
| V0 | One hardcoded mutation | Prove apply -> test -> restore -> classify loop |
| V1 | Multiple backend business-rule mutations | Find meaningful `LIVED` mutants and improve tests |
| V2 | YAML/JSON mutation config | Add mutations without changing code |
| V3 | CLI and Markdown/HTML reports | Make results shareable with engineering leads |
| V4 | AI-assisted test suggestion | Generate targeted tests for surviving mutants |
| V5 | Multi-language adapters | Go, TypeScript, Python, Java |
| V6 | CI advisory mode | Run on selected packages/PRs without blocking initially |
| V7 | Quality gate mode | Block only on agreed critical modules and stable rules |

---

## Example command vision

```bash
mutantguard scan --target ./examples/account-domain
mutantguard run --config mutantguard.yaml
mutantguard report --format markdown
mutantguard suggest-tests --mutants survived.json
```

Example report:

```text
Target: examples/account-domain
Baseline: PASS
Mutants: 12
Killed: 8
Lived: 3
Not viable: 1
Mutation score: 72.7%
Recommendation: add focused tests for lifecycle restoration and terminal-state policy
```

---

## Repository status

This repository is currently a **public portfolio and design repository**.

It intentionally contains:

- problem statement
- architecture
- diagrams
- sanitized examples
- roadmap

It intentionally does not contain:

- private company source code
- private business logic
- secrets
- internal endpoints
- proprietary test data

---

## Author

Praveen Jaiswal  
SDET exploring backend quality engineering, mutation testing, and AI-assisted test improvement.

GitHub: [jaiswalkpraveen](https://github.com/jaiswalkpraveen)
