Throws `ThrowingValidationContextException` on the first violation, stopping execution immediately.

```kotlin
fun interface ThrowingValidationContext : ValidationContext {
    override fun onFailure(violation: Violation): Nothing
}
```

`onFailure` never returns normally. When a violation occurs, it throws `ThrowingValidationContextException` immediately,
preventing further rule execution.

## Usage

```kotlin
try {
    verifyThrowing {
        user.name verifyWith notBlankRule
        user.email verifyWith emailRule // never executed if name fails
    }
    println("Validation passed!")
} catch (e: ThrowingValidationContextException) {
    println("Error: ${e.violation.reason}")
}
```

## Smart Casts

`verifyThrowing` supports smart casts because the block is guaranteed to run exactly once:

```kotlin
val anything: Any? = getUser()

verifyThrowing {
    failIf(anything !is User) {
        violation("Must be a User")
    }
}

// Smart cast works here!
val user: User = anything
println(user.name)
```

## Return Values

Use `verifyThrowing` with a return value:

```kotlin
val validatedUser = verifyThrowing {
    failIf(user.age < 18) {
        violation("Must be 18+")
    }
    user // return the validated value
}
```

## Fail-Fast with ValidationResult

Use `verifyFailFast` to get `ValidationResult` instead of throwing:

```kotlin
val result: ValidationResult = verifyFailFast {
    user.name verifyWith notBlankRule
    user.email verifyWith emailRule
}

result.fold(
    onSuccess = { println("Valid!") },
    onFailure = { violations ->
        println("First error: ${violations.first().reason}")
    }
)
```

**Note**: Smart casts work **inside** the block, but **not outside**:

```kotlin
val anything: Any? = getUser()

val result = verifyFailFast {
    failIf(anything !is User) {
        violation("Must be a User")
    }
    val user: User = anything // smart cast works here
}

// anything is NOT smart casted to User here
```

## Boolean Checks

Use `passes` and `passesFailFast` for boolean validation checks:

```kotlin
// Using passes (with FirstViolationValidationContext internally)
if (email passes isNotEmpty) {
    println("Email is valid")
}

// Using passesFailFast (with ThrowingValidationContext internally)
if (email passesFailFast isNotEmpty) {
    println("Email is valid")
}

// Negation
if (email notPassesFailFast isNotEmpty) {
    println("Email is empty")
}
```

## Validate Single Value

```kotlin
// Throws on failure
val validEmail = email verifyWithThrowing isNotEmpty

// Returns ValidationResult
val result = email verifyWithFailFast isNotEmpty

// Boolean check
if (email passesFailFast isNotEmpty) {
    // email is valid
}
```

## Important Warning

**Rules that catch `Exception` or `Throwable` may suppress `onFailure` calls**, breaking the expected fail-fast
behavior. Ensure your custom rules do not catch these exception types:

```kotlin
// ❌ Bad: Catches exception, breaks fail-fast
class BadRule : Rule<String> {
    override fun execute(context: ValidationContext, value: String) {
        try {
            context.failIf(value.isEmpty()) {
                violation("Empty")
            }
        } catch (e: Exception) {
            // This catches ThrowingValidationContextException!
        }
    }
}

// ✅ Good: Let exceptions propagate
class GoodRule : Rule<String> {
    override fun execute(context: ValidationContext, value: String) {
        context.failIf(value.isEmpty()) {
            violation("Empty")
        }
    }
}
```

## API Reference

### Functions

| Function                        | Description                                                    |
|---------------------------------|----------------------------------------------------------------|
| `verifyThrowing { }`            | Throws `ThrowingValidationContextException` on first violation |
| `verifyFailFast { }`            | Returns `ValidationResult`, stops at first violation           |
| `value verifyWithThrowing rule` | Throws on failure                                              |
| `value verifyWithFailFast rule` | Returns `ValidationResult`                                     |
| `value passesFailFast rule`     | Returns `Boolean`                                              |

### Exception

`ThrowingValidationContextException` contains the violation that caused validation to fail:

```kotlin
try {
    value verifyWithThrowing someRule
} catch (e: ThrowingValidationContextException) {
    println(e.violation.reason)
}
```
