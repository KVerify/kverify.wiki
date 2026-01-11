Understanding KVerify's architecture will help you use it effectively and extend it for your needs.

## Three Fundamental Concepts

KVerify is built on three fundamental concepts that work together:

```
┌───────────────────┐
│ ValidationContext │  How to execute rules? What to do with reported violations?
└───────────────────┘
          │
          │ uses
          ▼
┌───────────────────┐
│      Rule<T>      │  How to validate?
└───────────────────┘
          │
          ├─ valid: nothing
          └─ invalid: creates & reports
                 ▼
       ┌───────────────────┐
       │     Violation     │  What went wrong?
       └───────────────────┘
```

Let's explore each concept from the bottom up.

## 1. Violation - What Went Wrong

```kotlin
interface Violation {
    val reason: String
}
```

A `Violation` represents a validation failure. At minimum, it provides a human-readable explanation.

### Simple Violations

The fastest way to create a violation is with `ViolationReason`:

```kotlin
ViolationReason("Email must contain @")
```

Or use the factory function:

```kotlin
violation("Email must contain @")
```

### Typed Violations

For better error handling, create custom violation types:

```kotlin
class EmailInvalidViolation(
    val actualEmail: String,
    val requiredPattern: String
) : Violation {
    override val reason: String =
        "Email '$actualEmail' does not match required pattern '$requiredPattern'"
}
```

Typed violations carry structured data, enabling:

- Type-safe error handling
- Programmatic error analysis
- Rich debugging information
- Better testing

### Violation Naming Convention

By convention, violation class names end with `Violation`:

- `EmailInvalidViolation`
- `PasswordTooShortViolation`
- `AgeOutOfRangeViolation`

## 2. Rule - How to Validate

```kotlin
interface Rule<in T> {
    fun execute(context: ValidationContext, value: T)
}
```

A `Rule` is the core unit of validation logic. It defines what to do with a value in a given context.

### Creating Rules

There are three ways to create rules:

#### Method 1: Custom Class

```kotlin
class PasswordStrengthRule : Rule<String> {
    override fun execute(context: ValidationContext, value: String): Unit = 
        with(context) {
            failIf(value.length < 8) {
                violation("Password must be at least 8 characters")
            }
            failIf(!value.any { it.isUpperCase() }) {
                violation("Password must contain uppercase letter")
            }
            failIf(!value.any { it.isDigit() }) {
                violation("Password must contain a digit")
            }
        }
}
```

#### Method 2: PredicateRule

```kotlin
val isPositiveRule = PredicateRule<Int>(
    check = { it > 0 },
    violationFactory = { violation("Value must be positive, but it is $it") }
)
```

#### Method 3: Rule Factory Function

```kotlin
val isPositiveRule = Rule<Int> { value ->
    failIfNot(value > 0) {
        violation("Value must be positive")
    }
}
```

### Rule Naming Convention

By convention, rule class names end with `Rule`:

- `EmailRule`
- `PasswordStrengthRule`
- `AgeRule`

### Composing Rules

Rules compose using the `RuleList` or `+` operator:

```kotlin
val emailRule = RuleList(notBlankRule, containsAtRule, validDomainRule)
// or
val emailRule = notBlankRule + containsAtRule + validDomainRule
```

## 3. ValidationContext - Where Errors Go

```kotlin
fun interface ValidationContext {
    fun onFailure(violation: Violation)

    infix fun <T> T.verifyWith(rule: Rule<T>): T {
        val context = this@ValidationContext
        val value = this@verifyWith

        rule.execute(
            context = context,
            value = value,
        )

        return value
    }

    infix fun <T> T.verifyWith(rules: Iterable<Rule<T>>): T {
        val value = this@verifyWith
        val context = this@ValidationContext

        for (rule in rules) {
            rule.execute(
                context = context,
                value = value,
            )
        }

        return value
    }

    fun <T> T.verifyWith(vararg rules: Rule<T>): T =
        this.verifyWith(
            rules = rules.asIterable(),
        )
}
```

A `ValidationContext` determines how validation failures and rules are handled.

### Custom Contexts

You can create your own validation context:

```kotlin
class LoggingValidationContext : ValidationContext {
    val violations = mutableListOf<Violation>()
    
    override fun onFailure(violation: Violation) {
        logger.warn("Validation failed: ${violation.reason}")
        violations.add(violation)
    }
}
```

## 4. The Validation Flow

Here's how everything works together:

```kotlin
val context = LoggingValidationContext() // creating context

context.apply {
    -1 verifyWith isPositiveRule // verifying value with a rule
}

println("Total violation count: ${context.violations.size}") // using reported violations
```