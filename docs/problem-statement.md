# Problem Statement

## The core problem

Modern backend teams often have many tests, green CI, and acceptable coverage numbers. Still, production defects can happen because tests do not always assert the right business outcomes.

MutantGuard focuses on this question:

> If a critical business rule is subtly broken, will our tests actually fail?

This is especially important for domain-heavy systems such as:

- account management
- KYC and compliance
- fraud/risk checks
- payments
- withdrawal limits
- eligibility rules
- authorization and tenant isolation

## Why this matters

A backend service can have:

```text
Unit tests: passing
API tests: passing
Integration tests: passing
Coverage: high
CI: green
```

But still have weak assertions.

For example, a test might verify that a transition returns no error, but not assert the final account status, KYC status, audit state, or access restriction.

That means a mutation like this could survive:

```text
Expected: CLOSED account remains terminal
Broken: CLOSED account can become ACTIVE
```

If tests still pass after that change, the test suite is not protecting the rule.

## What MutantGuard solves

MutantGuard identifies weak or missing assertions by:

1. selecting a meaningful business-rule mutation
2. applying it temporarily
3. running the relevant tests
4. restoring the source code
5. reporting whether tests caught the defect

The output is actionable:

| Result | Meaning | Action |
|---|---|---|
| KILLED | Tests caught the fake defect | Rule is protected |
| LIVED | Tests missed the fake defect | Add or improve tests |
| NOT_VIABLE | Mutation is invalid/noisy | Exclude from score |

## What it does not solve

MutantGuard does not prove the entire system is correct.

It does not replace:

- normal unit testing
- API test automation
- integration testing
- UI/E2E testing
- contract testing
- exploratory testing
- observability

It complements them by measuring whether existing tests detect meaningful broken behavior.

## Why now

AI can generate tests quickly, but speed alone is not quality.

A generated test can:

- pass successfully
- increase coverage
- look realistic
- still fail to catch a real defect

MutantGuard introduces a stronger acceptance gate:

> A test improvement is accepted only if it kills a meaningful mutant.
