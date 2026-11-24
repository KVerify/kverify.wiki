# Custom Rules

A rule in KVerify is an extension function on `ValueValidationScope<T>` that calls `failIf` or `failWith`. The built-in
rules are all written this way, so your own rules need no base class and no registration.

## A rule with a message

The smallest rule checks a condition and reports a `ViolationReason`:

```kotlin
fun ValueValidationScope<String>.noSpaces() {
    failIf(value.contains(' ')) {
        ViolationReason("Must not contain spaces")
    }
}
```

It is used like a built-in rule:

```kotlin
val violations =
    validateCollecting {
        forProperty(account::username).noSpaces()
    }

violations.forEach { println(it.reason) }
```

For the username `john doe`, the code prints:

```text
Must not contain spaces
```

`failIf` takes the condition as a `Boolean`, then a lambda that builds the violation. The lambda runs only when the
condition holds. What happens to the violation is up to the strategy of the scope: collected in `validateCollecting`,
thrown in `validateThrowing` (see [Collecting and Throwing](Collecting-and-Throwing)).

## A rule with a violation of your own

`ViolationReason` holds a message and nothing else. A rule whose failure carries data, or the path of the value, reports a
violation class of your own (see [Violation](Violation)):

```kotlin
class InvalidEmailViolation(
    val actual: String,
    override val validationPath: List<ValidationPathSegment>,
) : ViolationWithPath {
    override val reason: String = "'$actual' is not a valid email address"
}

fun ValueValidationScope<String>.validEmail() {
    failIf(!value.contains('@')) {
        InvalidEmailViolation(
            actual = value,
            validationPath = validationContext.toValidationPath(),
        )
    }
}
```

`validationContext.toValidationPath()` is the path that `forProperty`, `each` and the rest have built up to this value. A
caller can now react to this failure by type, or read its `actual` value:

```kotlin
violations.filterIsInstance<InvalidEmailViolation>().forEach { println(it.actual) }
```

## The receiver decides where the rule applies

The type in `ValueValidationScope<T>` is the type of the value. A rule for `String` can be called on a `String`
property and not on an `Int`:

```kotlin
fun ValueValidationScope<Int>.even() {
    if (value % 2 == 0) return

    failWith(ViolationReason("Must be even"))
}
```

`failWith` reports a violation you have already built.

A rule can take any `T` that suits it:

```kotlin
fun <T : Number> ValueValidationScope<T>.positive() {
    failIf(value.toDouble() <= 0.0) {
        ViolationReason("Must be positive")
    }
}
```

A `ValueValidationScope<String>` can be passed where a `ValueValidationScope<CharSequence>` is expected, so a rule written
for `CharSequence` works for `String` too. This is how the built-in string rules work.

## Taking a reason

The built-in rules let the caller replace the default message. Do the same by taking an optional `reason`:

```kotlin
fun ValueValidationScope<String>.noSpaces(reason: String? = null) {
    failIf(value.contains(' ')) {
        ViolationReason(reason ?: "Must not contain spaces")
    }
}
```

## A rule that reads the context

A rule can read data that the caller put into the context, without receiving it as a parameter: the request ID, a
locale, a feature flag. [Custom Element](Custom-Element) shows a complete example.

## Which one to write

| Write                                  | When                                                                                                       |
|----------------------------------------|------------------------------------------------------------------------------------------------------------|
| Extension on `ValueValidationScope<T>` | The rule is about one value of a type and is called like a built-in                                        |
| Extension on `ValidationScope`         | You validate a whole object or group several related checks ([Reusable Validations](Reusable-Validations)) |
| A `Violation` class of your own        | The caller needs the data of the failure, or to react to it by type ([Violation](Violation))               |
| A `ValidationContext.Element`          | A rule needs data from the call site that is not a parameter ([Custom Element](Custom-Element))            |

## Next steps

- [Violation](Violation) — types of failure
- [Custom Paths](Custom-Paths) — the path a violation carries
- [Built-in Rules](Built-in-Rules) — what already exists
