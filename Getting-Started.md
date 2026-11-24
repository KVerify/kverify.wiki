# Getting Started

This page walks you through your first validation with KVerify. If you haven't added the dependency yet,
see [Installation](Installation).

## Your first validation

A validation is a block of code that runs inside a `ValidationScope`. You can open a scope with `validateCollecting`,
take the value you want to check with `forProperty`, and call a rule on it:

```kotlin
import io.github.kverify.core.forProperty
import io.github.kverify.core.validateCollecting
import io.github.kverify.ruleset.atLeast

data class User(
    val name: String,
    val age: Int,
)

fun main() {
    val user = User(name = "", age = 17)

    val violations =
        validateCollecting {
            forProperty(user::age).atLeast(18)
        }

    violations.forEach(::println)
}
```

The code prints:

```text
AtLeastViolation(min=18, validationPath=[NamePathSegment(age)], reason=Must be at least 18)
```

`validateCollecting` runs every rule and returns the violations as a `List<Violation>`. An empty list means that the
value is valid. `forProperty` takes a property reference such as `user::age`, so each violation can report where it was
found: `[NamePathSegment(age)]`.

## Several rules on one value

Rules are extension functions on the scope that `forProperty` returns, and they return `Unit`. To apply several rules
to the same value, call them inside `run`/`apply`:

```kotlin
import io.github.kverify.ruleset.minLength
import io.github.kverify.ruleset.notBlank

validateCollecting {
    forProperty(user::name).run {
        notBlank()
        minLength(3)
    }
}
```

For a blank name, the violations are:

```text
NotBlankViolation(validationPath=[NamePathSegment(name)], reason=Must not be blank)
MinLengthViolation(minLength=3, validationPath=[NamePathSegment(name)], reason=Length must be at least 3)
```

## Your own message

Every built-in rule takes an optional `reason`. When it is omitted, a default message is used:

```kotlin
forProperty(user::age).atLeast(18, reason = "User must be at least 18 years old")
```

```text
AtLeastViolation(min=18, validationPath=[NamePathSegment(age)], reason=User must be at least 18 years old)
```

## Where things live

| Package                     | Contains                                                                                     |
|-----------------------------|----------------------------------------------------------------------------------------------|
| `io.github.kverify.core`    | Everything in `kverify-core`: scopes, strategies, violations, contexts, paths and exceptions |
| `io.github.kverify.ruleset` | Everything in `kverify-rule-set`: the built-in rules and their violations                    |

## Next steps

- [Nullable Values](Nullable-Values) — validate a value that can be `null`
- [Custom Rules](Custom-Rules) — write a rule that is not built in
- [Custom Paths](Custom-Paths) — give a value a name of your own in the path
- [Built-in Rules](Built-in-Rules) — the full list of rules
