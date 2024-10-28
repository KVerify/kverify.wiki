Records the first violation and attempts to skip subsequent rules.

```kotlin
interface FirstViolationValidationContext : ValidationContext {
    val firstViolation: Violation?

    override fun <T> T.verifyWith(rule: Rule<T>): T {
        val value = this
        val context = this@FirstViolationValidationContext

        if (firstViolation != null) return value

        rule.execute(
            context = context,
            value = value,
        )

        return this
    }

    override fun <T> T.verifyWith(rules: Iterable<Rule<T>>): T {
        val value = this@verifyWith
        val context = this@FirstViolationValidationContext

        if (firstViolation != null) return value

        for (rule in rules) {
            rule.execute(
                context = context,
                value = value,
            )

            if (firstViolation != null) break
        }

        return value
    }
}
```

Does not interrupt rule execution — it simply avoids starting new rules once a violation has occurred.

## Usage

```kotlin
val result = verifyFirst {
    user.name verifyWith notBlankRule
    user.email verifyWith emailRule  // skipped if name fails
    user.age verifyWith ageRule      // skipped if name or email fails
    // executes the block fully
}

result.fold(
    onSuccess = { println("Valid!") },
    onFailure = { violations ->
        // violations contains only the first violation
        println("First error: ${violations.first().reason}")
    }
)
```

## How It Works

The context checks `firstViolation` before executing each rule:

1. If `firstViolation == null`, execute the rule
2. If `firstViolation != null`, skip the rule
3. After each rule executes, check if `firstViolation` was set and break the loop if needed

**Important**: This does not interrupt a rule that has already started executing. It only prevents subsequent rules from
starting.

## Validate Single Value

```kotlin
// With one rule
val result = email verifyWithFirst isNotEmpty

// With multiple rules (stops at first failure)
val result = email.verifyWithFirst(notBlankRule, emailFormatRule)

// With iterable of rules
val result = email verifyWithFirst listOf(notBlankRule, emailFormatRule)
```

## Boolean Checks

Use `passes` for boolean validation checks:

```kotlin
if (email passes isNotEmpty) {
    println("Email is not empty")
}

// With multiple rules
if (email.passes(notBlankRule, emailFormatRule)) {
    println("Email is valid")
}

// Negation
if (email notPasses isNotEmpty) {
    println("Email is empty")
}
```

## Thread Safety

**The implementation is NOT thread safe.**

If you need thread-safe first-violation behavior in concurrent scenarios,
use [FirstViolationValidationCoroutineScope](https://github.com/KVerify/kverify/wiki/9.-First-Violation%20Validation%20Coroutine%20Scope) which uses atomic operations.

## Comparison with Other Contexts

| Context                                  | Stops Early?   | Returns         | Thread-Safe? |
|------------------------------------------|----------------|-----------------|--------------|
| `CollectingValidationContext`            | No             | All violations  | N/A          |
| `FirstViolationValidationContext`        | Yes (attempts) | First violation | **No**       |
| `ThrowingValidationContext`              | Yes (throws)   | Exception       | N/A          |
| `FirstViolationValidationCoroutineScope` | Yes (attempts) | First violation | **Yes**      |

## API Reference

### Functions

| Function                     | Description                                  |
|------------------------------|----------------------------------------------|
| `verifyFirst { }`            | Validates and returns first violation if any |
| `value verifyWithFirst rule` | Validates single value                       |
| `value passes rule`          | Returns `Boolean` (true if valid)            |
| `value notPasses rule`       | Returns `Boolean` (true if invalid)          |

### Return Type

- `verifyFirst` and `verifyWithFirst` return `ValidationResult`
- `passes` and `notPasses` return `Boolean`
