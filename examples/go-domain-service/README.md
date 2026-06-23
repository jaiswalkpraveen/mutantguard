# Sanitized Go Domain Service Example

This example is intentionally generic. It does not contain private company code.

It demonstrates the type of backend rule MutantGuard is designed to evaluate.

## Example domain

Imagine a backend account service with lifecycle states:

```text
UNVERIFIED
VERIFIED
SUSPENDED
DORMANT
CLOSED
```

Business rules:

1. `CLOSED` is terminal.
2. `SUSPENDED` users cannot be active.
3. `VERIFIED` users should map to verified KYC status.
4. A reactivation flow may restore the previous valid state.

## Normal unit test

A normal unit test might check one happy path:

```go
func TestVerifyUser(t *testing.T) {
    user := NewUser(Unverified)

    result, err := service.ApplyTransition(user, VerifyUser)

    require.NoError(t, err)
    require.Equal(t, Verified, result.ToState)
}
```

This is useful, but it only proves the written scenario.

## Mutation example

A mutation intentionally breaks the rule:

```diff
- if err := validateTransitionInputs(user, trigger); err != nil {
+ if err := validateTransitionInputs(user, trigger); err == nil {
      return nil, err
  }
```

Then MutantGuard runs:

```bash
go test ./examples/account-domain -count=1
```

## Result interpretation

| Result | Meaning |
|---|---|
| KILLED | Unit tests failed. The rule is protected. |
| LIVED | Unit tests passed. The rule may be under-tested. |
| NOT_VIABLE | Mutation broke compilation or setup. Ignore. |

## Why this is useful

Without mutation testing, the team sees:

```text
Unit tests pass.
```

With mutation testing, the team sees:

```text
Unit tests catch this specific broken business rule.
```

That is a stronger quality signal.

## Future AI-assisted loop

If a mutant lives, AI can propose a test:

```text
Given: source code + mutation diff + existing tests
Ask: write a focused test that fails for the mutant but passes for original code
Accept only if: the mutant becomes KILLED
```

This keeps AI accountable.
