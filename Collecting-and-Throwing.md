# Collecting and Throwing

KVerify ships two ways to run a validation. Each is a function that creates a scope and runs your block in it. They
differ in what happens when a rule reports a violation.

## Collecting

`validateCollecting` keeps every violation and never stops early. A failed rule does not prevent the following rules from
running. It returns the violations as a `List<Violation>`; an empty list means that the value is valid.

```kotlin
data class Order(val total: Int, val items: List<String>)

fun ValidationScope.validate(order: Order) {
    forProperty(order::total).atLeast(10)
    forProperty(order::items).minSize(1)
}

val violations = validateCollecting { validate(order) }

violations.forEach { println(it.reason) }
```

For an order with a total of `5` and no items, the code prints:

```text
Must be at least 10
Size must be at least 1
```

Use `validateCollecting` when you want to report all problems at once: forms, API request validation, DTO validation.

Under the hood it uses `CollectingValidationStrategy`, which adds every violation to a `MutableCollection` you give it.
If you need the violations in a collection of your own (a `Set`, for example), create the scope yourself:

```kotlin
val violations = linkedSetOf<Violation>()

ValidationScope(
    validationStrategy = CollectingValidationStrategy(violations),
    validationContext = EmptyValidationContext,
).validate(order)
```

## Throwing

`validateThrowing` stops at the first violation and throws a `ViolationException` that holds it. Rules after the failed
one do not run.

```kotlin
try {
    validateThrowing { validate(order) }
} catch (exception: ViolationException) {
    println(exception.violation.reason)
}
```

The code prints:

```text
Must be at least 10
```

`ViolationException` is a subtype of `ValidationException`, which holds a list of violations in `violations`. A
`ViolationException` always holds exactly one. Catch `ValidationException` when the code may be validated by a strategy
that reports several:

```kotlin
try {
    validateThrowing { validate(order) }
} catch (exception: ValidationException) {
    println(exception.violations.size)
}
```

The code prints:

```text
1
```

If every rule passes, `validateThrowing` returns the value of the block, so it can be used inline:

```kotlin
val age =
    validateThrowing {
        forProperty(user::age).atLeast(18)
        user.age
    }
```

Use `validateThrowing` when a single violation means the operation cannot proceed: business logic, use cases, internal
invariants.

## Next steps

- [Reusable Validations](Reusable-Validations) — write the validation once and run it with either function
- [Custom Strategies](Custom-Strategies) — decide yourself what happens to a violation
