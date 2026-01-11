Collects all violations into a mutable collection and returns a `ValidationResult`.

```kotlin
class CollectingValidationContext(
    protected val violationStorage: MutableCollection<Violation> = ArrayList()
) : ValidationContext
```

Executes all rules and collects every violation that occurs.

## Usage

```kotlin
val result = verifyCollecting {
    user.name verifyWith notBlankRule
    user.email verifyWith emailRule
    user.age verifyWith ageRule
}

result.fold(
    onSuccess = { println("Valid!") },
    onFailure = { violations ->
        violations.forEach { println(it.reason) }
    }
)
```

## Advanced

### Custom Destination

Provide your own collection to store violations:

```kotlin
val violations = mutableListOf<Violation>()

val result = verifyCollectingTo(violations) {
    value verifyWith rule1
    value verifyWith rule2
}

// violations list now contains all collected violations
println("Total errors: ${violations.size}")
```

### Custom Context

Extend `CollectingValidationContext` for custom behavior:

```kotlin
class LoggingContext : CollectingValidationContext() {
    override fun onFailure(violation: Violation) {
        logger.warn("Validation failed: ${violation.reason}")
        super.onFailure(violation)
    }
}

val result = verifyCollectingUsing(LoggingContext()) {
    value verifyWith someRule
}
```

### Validate Single Value

Validate a single value without a block:

```kotlin
// With one rule
val result = email verifyWithCollecting isNotEmpty

// With multiple rules
val result = email.verifyWithCollecting(notBlankRule, emailFormatRule)

// With iterable of rules
val result = email verifyWithCollecting listOf(notBlankRule, emailFormatRule)
```

## API Reference

### Functions

| Function                                   | Description                                     |
|--------------------------------------------|-------------------------------------------------|
| `verifyCollecting { }`                     | Creates new `ArrayList` and collects violations |
| `verifyCollectingTo(destination) { }`      | Collects violations to provided collection      |
| `verifyCollectingUsing(context) { }`       | Uses custom `CollectingValidationContext`       |
| `value verifyWithCollecting rule`          | Validates single value with one rule            |
| `value.verifyWithCollecting(rule1, rule2)` | Validates single value with multiple rules      |

### Return Type

All functions return `ValidationResult`:

- `ValidationResult.Valid` if no violations occurred
- `ValidationResult.Invalid(violations)` if violations were collected
