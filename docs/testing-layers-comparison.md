# How MutantGuard Differs from Unit, API, Integration, UI, and E2E Tests

MutantGuard is not another test layer. It is a **test-quality measurement technique**.

It checks whether existing tests are strong enough to detect broken business logic.

## Comparison

| Layer | Primary purpose | Strength | Weakness | MutantGuard role |
|---|---|---|---|---|
| Unit tests | Validate small functions/services | Fast, deterministic, precise | Only as strong as written assertions | Mutate unit-level rules and check assertion strength |
| API tests | Validate REST/GraphQL behavior | Validates service boundary | Can miss domain internals; often broad assertions | Mutate business rule and see whether API tests detect outcome change |
| Integration tests | Validate DB/cache/service interaction | Catches wiring and persistence issues | Slower, more setup, less exhaustive | Use after unit-level mutation identifies high-risk rules |
| UI tests | Validate frontend behavior | User-facing confidence | Poor signal for backend domain rule precision | Keep for journeys, not domain-rule proof |
| E2E tests | Validate full workflow | High confidence in critical flows | Slow, flaky, hard to diagnose | Not replaced; used for final journey validation |
| Coverage | Shows code executed | Useful baseline metric | Does not prove correctness | Mutation score gives stronger quality signal |

## Example

A unit test may execute this code:

```go
player.AccountStatus = Closed
```

Coverage says the line was executed.

But if the implementation changes to:

```go
player.AccountStatus = Active
```

coverage may stay the same.

Only a strong assertion catches the defect:

```go
require.Equal(t, Closed, player.AccountStatus)
```

Mutation testing exposes whether that assertion exists.

## Where MutantGuard fits

```mermaid
flowchart TD
    A[Business rule] --> B[Unit/API/Integration/E2E tests]
    B --> C[Tests pass]
    C --> D{But are assertions strong?}
    D --> E[MutantGuard applies fake defect]
    E --> F[Run tests again]
    F --> G{Tests fail?}
    G -- Yes --> H[Rule protected]
    G -- No --> I[Test gap found]
```

## Best first target

The best first target is not full E2E.

The best first target is usually:

- pure domain logic
- deterministic service code
- fast unit tests
- critical business rules
- no DB/cache/network dependency

After that, mutation testing can expand to:

- API-level tests
- integration tests
- contract tests
- selected CI advisory checks
