# Custom Strategies

A `ValidationStrategy` decides what happens when a rule reports a violation. Rules never store or throw violations
themselves; they hand each violation to the strategy of the scope, and the strategy does the rest.

```kotlin
interface ValidationStrategy {
    fun failWith(violation: Violation)
}
```

KVerify ships two strategies, behind `validateCollecting` and `validateThrowing` (see
[Collecting and Throwing](Collecting-and-Throwing)). Implement `ValidationStrategy` when they do not fit.

## A strategy that logs

This strategy logs each violation and does nothing else. The examples on this page validate an `Order`:

```kotlin
data class Order(val total: Int, val items: List<String>)

fun ValidationScope.validate(order: Order) {
    forProperty(order::total).atLeast(10)
    forProperty(order::items).minSize(1)
}

class LoggingValidationStrategy : ValidationStrategy {
    override fun failWith(violation: Violation) {
        println("Validation failed: ${violation.reason}")
    }
}

ValidationScope(LoggingValidationStrategy(), EmptyValidationContext).validate(order)
```

For an order with a total of `5` and no items, the code prints:

```text
Validation failed: Must be at least 10
Validation failed: Size must be at least 1
```

## A strategy that ends the validation

Because a strategy is called once per violation and can throw, it can also change when the validation ends. This one
collects violations and throws a `ValidationException` as soon as it has `limit` of them:

```kotlin
class FirstNValidationStrategy(
    private val limit: Int,
) : ValidationStrategy {
    private val violations = mutableListOf<Violation>()

    override fun failWith(violation: Violation) {
        violations.add(violation)
        if (violations.size == limit) throw ValidationException(violations.toList())
    }
}

try {
    ValidationScope(FirstNValidationStrategy(limit = 2), EmptyValidationContext).validate(order)
} catch (exception: ValidationException) {
    println(exception.violations.size)
}
```

The code prints:

```text
2
```

A strategy works with every rule, built-in or your own, and with every scope function (`forProperty`, `each`, `failIf`),
without any other change.

## Next steps

- [ValidationScope](ValidationScope) — the scope that holds the strategy
- [Violation](Violation) — what a strategy receives
