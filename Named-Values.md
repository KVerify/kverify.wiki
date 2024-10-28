Pairs values with their field names to include field information in violation messages.

```kotlin
@JvmInline
value class NamedValue<out T>(val pair: Pair<String, T>) {
    val name: String
    val value: T
}
```

## Installation

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-named-value:VERSION")

    // Optional: Pre-built named rules
    implementation("io.github.kverify:kverify-rule-set:VERSION")
    implementation("io.github.kverify:kverify-named-rule-set:VERSION")
}
```

## Why Named Values?

Without named values, violations don't know which field failed:

```kotlin
verifyCollecting {
    user.email verifyWith StringRules.notBlank()
}
// Violation: "'string' must not be blank"
// Which string? Unknown.
```

With named values, violations include the field name:

```kotlin
verifyCollecting {
    user.email.withName("email") verifyWith NamedStringRules.namedNotBlank()
}
// Violation: "'email' must not be blank"
```

## Creating Named Values

### Method 1: withName

```kotlin
val email = "user@example.com"
val namedEmail = email withName "email"
// NamedValue(name = "email", value = "user@example.com")
```

### Method 2: withValue

```kotlin
val namedEmail = "email" withValue "user@example.com"
// NamedValue(name = "email", value = "user@example.com")
```

### Method 3: Reflection (JVM only)

```kotlin
data class User(val email: String)

val user = User("user@example.com")

// Automatically extracts property name and value
val namedEmail = user::email.toNamed()
// NamedValue(name = "email", value = "user@example.com")
```

### Method 4: Property Reference with Value

```kotlin
data class User(val email: String)

// Using property reference for the name only
val namedEmail = User::email.toNamed("user@example.com")
// NamedValue(name = "email", value = "user@example.com")
```

## Usage in Validation

### Basic Validation

```kotlin
import io.github.kverify.named.rule.set.provider.*

object NamedStringRules : NamedStringRuleProvider by DefaultNamedStringRuleProvider()

verifyCollecting {
    user.email.withName("email").verifyWith(
        NamedStringRules.namedNotBlank(),
        NamedStringRules.namedLengthBetween(3..100),
    )
}
```

### Complete Example

```kotlin
data class SignUpRequest(
    val username: String,
    val email: String,
    val age: Int,
)

object NamedStringRules : NamedStringRuleProvider by DefaultNamedStringRuleProvider()
object NamedComparableRules : NamedComparableRuleProvider by DefaultNamedComparableRuleProvider()

fun SignUpRequest.validate(): ValidationResult = verifyCollecting {
    username.withName("username").verifyWith(
        NamedStringRules.namedNotBlank(),
        NamedStringRules.namedLengthBetween(3..20),
        NamedStringRules.namedAlphanumeric(),
    )

    email.withName("email").verifyWith(
        NamedStringRules.namedNotBlank(),
        NamedStringRules.namedMatches(emailRegex),
    )

    age.withName("age") verifyWith NamedComparableRules.namedBetween(13..130)
}

val request = SignUpRequest("ab", "", 5)
val result = request.validate()

result.fold(
    onSuccess = { println("Valid!") },
    onFailure = { violations ->
        violations.forEach { println(it.reason) }
        // 'username' must have a length between 3 and 20 (inclusive), but its length is 2
        // 'email' must not be blank
        // 'age' must be between '13' and '130', but it is '5'
    }
)
```

### Using Reflection (JVM)

```kotlin
fun SignUpRequest.validate(): ValidationResult = verifyCollecting {
    ::username.toNamed().verifyWith(
        NamedStringRules.namedNotBlank(),
        NamedStringRules.namedLengthBetween(3..20),
        NamedStringRules.namedAlphanumeric(),
    )

    ::email.toNamed().verifyWith(
        NamedStringRules.namedNotBlank(),
        NamedStringRules.namedMatches(emailRegex),
    )

    ::age.toNamed() verifyWith NamedComparableRules.namedBetween(13..130)
}
```

## Named Rule Providers

Named rule providers mirror regular rule providers, with `named` prefix:

```kotlin
// Regular rules
object StringRules : StringRuleProvider by DefaultStringRuleProvider()
object ComparableRules : ComparableRuleProvider by DefaultComparableRuleProvider()
object CollectionRules : CollectionRuleProvider by DefaultCollectionRuleProvider()

// Named rules
object NamedStringRules : NamedStringRuleProvider by DefaultNamedStringRuleProvider()
object NamedComparableRules : NamedComparableRuleProvider by DefaultNamedComparableRuleProvider()
object NamedCollectionRules : NamedCollectionRuleProvider by DefaultNamedCollectionRuleProvider()
```

### Available Named Rules

Each rule from [built-in rules](https://github.com/KVerify/kverify/wiki/3.-Built%E2%80%90In-Rules) page have named equivalent. Example:

| Original Rule | Named Rule      |
|---------------|-----------------|
| `notBlank`    | `namedNotBlank` |
| `ofSize`      | `namedOfSize`   |
| `between`     | `namedBetween`  |

## Working with Named Values

### Destructuring

```kotlin
val (name, value) = "email" withValue "user@example.com"
println("Field: $name, Value: $value")
// Field: email, Value: user@example.com
```

### Nullable Values

```kotlin
val nullableEmail: NamedValue<String?> = "email" withValue null

// Conditional execution
nullableEmail.ifValueNotNull { namedValue ->
    println("Email: ${namedValue.value}")
} // Does not execute

// Unwrap or get null
val unwrapped: NamedValue<String>? = nullableEmail.unwrapOrNull()
// null
```

### Transforming Values

```kotlin
val email = "email" withValue "  USER@EXAMPLE.COM  "
val trimmed = email.map { it.trim().lowercase() }
// NamedValue(name = "email", value = "user@example.com")
```

## Converting Regular Rules to Named Rules

Wrap any regular rule to work with named values:

```kotlin
val regularRule: Rule<String> = StringRules.notBlank()
val namedRule: NamedRule<String> = regularRule.asNamedRule()

"email" withValue "" verifyWith namedRule
```

## Custom Named Rules

Create custom named rules using the `NamedRule` factory:

```kotlin
import io.github.kverify.named.rule.NamedRule
import io.github.kverify.named.model.NamedValue

val emailRule = NamedRule<String> { (name, value) ->
    failIfNot(value.contains("@")) {
        violation("$name must contain @")
    }
}

"email" withValue "invalid" verifyWith emailRule
// Violation: "email must contain @"
```

## API Reference

### Creating Named Values

| Function                       | Description                                   |
|--------------------------------|-----------------------------------------------|
| `value.withName(name)`         | Creates `NamedValue` with value and name      |
| `name withValue value`         | Creates `NamedValue` with name and value      |
| `property::ref.toNamed()`      | Extracts name and value via reflection (JVM)  |
| `Property::ref.toNamed(value)` | Uses property name with provided value        |
| `pair.toNamed()`               | Converts `Pair<String, T>` to `NamedValue<T>` |

### Transforming Named Values

| Function                           | Description                         |
|------------------------------------|-------------------------------------|
| `namedValue.map(transform)`        | Transforms value, preserves name    |
| `namedValue.ifValueNotNull(block)` | Executes block if value is not null |
| `namedValue.unwrapOrNull()`        | Returns `NamedValue<T>` or null     |

### Named Rule Providers

| Provider                      | Type                            | Module                   |
|-------------------------------|---------------------------------|--------------------------|
| `NamedStringRuleProvider`     | `NamedValue<String>`            | `kverify-named-rule-set` |
| `NamedComparableRuleProvider` | `NamedValue<T : Comparable<T>>` | `kverify-named-rule-set` |
| `NamedCollectionRuleProvider` | `NamedValue<C : Collection<E>>` | `kverify-named-rule-set` |
