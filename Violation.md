# Violation

A `Violation` represents a single validation failure. It is the unit of failed validation in KVerify: every failed rule
reports exactly one.

The interface is minimal by design:

```kotlin
interface Violation {
    val reason: String
}
```

`Violation` is in `kverify-core`, in the package `io.github.kverify.core`.

## ViolationReason

For a one-off violation that carries only a message, use `ViolationReason`:

```kotlin
validateCollecting {
    failIf(account.username.isBlank()) {
        ViolationReason("Username must not be blank")
    }
}
```

`ViolationReason` has a `reason` and nothing else, so it is the quickest violation to write and a good fit for a custom
rule where the message is all you need. It compares by `reason`:

```kotlin
ViolationReason("x") == ViolationReason("x") // true
```

## Custom violation types

When a failure carries more than a message — the actual value, the limit that was broken, a code your API can act
on — implement `Violation` yourself:

```kotlin
class PasswordTooShortViolation(
    val actualLength: Int,
    val minimumLength: Int,
) : Violation {
    override val reason: String =
        "Password must be at least $minimumLength characters, but got $actualLength"
}
```

A class like this is also how you keep failures apart by type. Handling them by type is more reliable than parsing
messages:

```kotlin
for (violation in violations) {
    val message =
        when (violation) {
            is NotBlankViolation -> "Fill in the field"
            is MinLengthViolation -> "Use at least ${violation.minLength} characters"
            is PasswordTooShortViolation -> "Try a longer password (minimum: ${violation.minimumLength})"
            else -> violation.reason
        }

    println(message)
}
```

Typed violations are one of KVerify's strengths: use them wherever the caller needs to react to one failure differently
from another.

## ViolationWithPath

`ViolationWithPath` is a `Violation` that also holds the path of the value that failed:

```kotlin
interface ViolationWithPath : Violation {
    val validationPath: List<ValidationPathSegment>
}
```

All the violations of the [built-in rules](Built-in-Rules) implement it. Because it is an interface of `kverify-core`, your
own violations can implement it too, and then they can be read together with the built-in ones:

```kotlin
class PasswordTooShortViolation(
    val actualLength: Int,
    val minimumLength: Int,
    override val validationPath: List<ValidationPathSegment>,
) : ViolationWithPath {
    override val reason: String =
        "Password must be at least $minimumLength characters, but got $actualLength"
}
```

Inside a rule, the path of the value that is being validated is `validationContext.toValidationPath()`:

```kotlin
fun ValueValidationScope<String>.minPasswordLength(minimumLength: Int) {
    val actualLength = value.length

    failIf(actualLength < minimumLength) {
        PasswordTooShortViolation(
            actualLength = actualLength,
            minimumLength = minimumLength,
            validationPath = validationContext.toValidationPath(),
        )
    }
}
```

To read the paths of all the violations, filter by the interface:

```kotlin
violations
    .filterIsInstance<ViolationWithPath>()
    .forEach { println("${it.validationPath}: ${it.reason}") }
```

For an account with a blank username and a three-character password, validated with `notBlank`, `minLength(8)` and
`minPasswordLength(8)`, the code prints:

```text
[NamePathSegment(username)]: Must not be blank
[NamePathSegment(password)]: Length must be at least 8
[NamePathSegment(password)]: Password must be at least 8 characters, but got 3
```

A violation that does not implement `ViolationWithPath` is simply left out by `filterIsInstance`. If path information
is not relevant to your use case, implementing `Violation` is perfectly fine.

## Next steps

- [Custom Paths](Custom-Paths) — how path information is built and read
- [Custom Rules](Custom-Rules) — write rules that report your violations
