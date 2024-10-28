Pre-built validation rules provided by the `kverify-rule-set` module.

## Installation

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-rule-set:VERSION")
}
```

## Usage Pattern

Create rule provider objects using delegation:

```kotlin
import io.github.kverify.rule.set.provider.*

object StringRules : StringRuleProvider by DefaultStringRuleProvider()
object ComparableRules : ComparableRuleProvider by DefaultComparableRuleProvider()
object CollectionRules : CollectionRuleProvider by DefaultCollectionRuleProvider()
```

Then use them in validation:

```kotlin
verifyCollecting {
    username verifyWith StringRules.notBlank()
    age verifyWith ComparableRules.between(13..130)
    tags verifyWith CollectionRules.notEmpty()
}
```

## String Rules

Validate `String` values with `StringRuleProvider`:

### Content Validation

| Rule             | Description                            |
|------------------|----------------------------------------|
| `notBlank()`     | Must contain non-whitespace characters |
| `notEmpty()`     | Must have length > 0                   |
| `alphabetic()`   | Must contain only letters (a-z, A-Z)   |
| `alphanumeric()` | Must contain only letters and digits   |
| `numeric()`      | Must contain only digits (0-9)         |
| `lowerCase()`    | All characters must be lowercase       |
| `upperCase()`    | All characters must be uppercase       |

### Length Validation

| Rule                      | Description                            |
|---------------------------|----------------------------------------|
| `minLength(min)`          | Length must be >= `min`                |
| `maxLength(max)`          | Length must be <= `max`                |
| `lengthBetween(range)`    | Length must be within `range`          |
| `lengthBetween(min, max)` | Length must be between `min` and `max` |
| `ofLength(length)`        | Length must equal to `length`          |
| `notOfLength(length)`     | Length must not equal to `length`      |
| `lengthNotBetween(range)` | Length must be outside `range`         |

### Pattern Matching

| Rule                                       | Description                      |
|--------------------------------------------|----------------------------------|
| `contains(substring, ignoreCase=false)`    | Must contain `substring`         |
| `notContains(substring, ignoreCase=false)` | Must not contain `substring`     |
| `startsWith(prefix, ignoreCase=false)`     | Must start with `prefix`         |
| `endsWith(suffix, ignoreCase=false)`       | Must end with `suffix`           |
| `matches(regex)`                           | Must match `regex` pattern       |
| `notMatches(regex)`                        | Must not match `regex` pattern   |
| `containsRegex(regex)`                     | Must contain `regex` pattern     |
| `notContainsRegex(regex)`                  | Must not contain `regex` pattern |

### Character Set Validation

| Rule                  | Description                  |
|-----------------------|------------------------------|
| `containsAll(chars)`  | Must contain all `chars`     |
| `containsNone(chars)` | Must not contain any `chars` |
| `containsOnly(chars)` | Must only allowed `chars`    |

## Comparable Rules

Validate any `Comparable<T>` values with `ComparableRuleProvider`:

| Rule                          | Description                                           |
|-------------------------------|-------------------------------------------------------|
| `between(range)`              | Value must be within `range`                          |
| `between(min, max)`           | Value must be between `min` and `max` (inclusive)     |
| `notBetween(range)`           | Value must be outside `range`                         |
| `notBetween(min, max)`        | Value must not be between `min` and `max` (inclusive) |
| `equalTo(value)`              | Must equal to `value`                                 |
| `notEqualTo(value)`           | Must not equal to `value`                             |
| `greaterThan(value)`          | Must be > `value`                                     |
| `greaterThanOrEqualTo(value)` | Must be >= `value`                                    |
| `lessThan(value)`             | Must be < `value`                                     |
| `lessThanOrEqualTo(value)`    | Must be <= `value`                                    |

## Collection Rules

Validate any `Collection<E>` with `CollectionRuleProvider`:

### Size Validation

| Rule                    | Description                          |
|-------------------------|--------------------------------------|
| `notEmpty()`            | Must have size > 0                   |
| `minSize(min)`          | Size must be >= `min`                |
| `maxSize(max)`          | Size must be <= `max`                |
| `sizeBetween(range)`    | Size must be within `range`          |
| `sizeBetween(min, max)` | Size must be between `min` and `max` |
| `ofSize(size)`          | Size must equal `size`               |
| `notOfSize(size)`       | Size must not equal `size`           |
| `sizeNotBetween(range)` | Size must be outside `range`         |

### Content Validation

| Rule                            | Description                     |
|---------------------------------|---------------------------------|
| `contains(element)`             | Must contain `element`          |
| `notContains(element)`          | Must not contain `element`      |
| `containsAll(elements)`         | Must contain all `elements`     |
| `containsNone(elements)`        | Must not contain any `elements` |
| `containsOnly(elements)`        | Must only allowed `elements`    |
| `distinct()`                    | All elements must be unique     |

## Customizing Violations

All built-in rules accept an optional `violationFactory` parameter to customize error messages:

```kotlin
val customRule = StringRules.notBlank {
    violation("Username cannot be blank, but it is.")
}

username verifyWith customRule
```

## Creating Custom Rule Providers

Extend a rule provider to add custom rules or override violations:

```kotlin
object MyStringRules : StringRuleProvider by DefaultStringRuleProvider() {
    // Override violation messages
    override val stringViolationProvider = object : StringViolationProvider by StringViolationProvider.Default {
        override fun notBlank(value: String, name: String?): Violation {
            val name = name ?: "This"
            return violation("Hey! $name field is required!")
        }
    }

    // Add custom rules
    fun email(): Rule<String> = matches(
        regex = Regex("""^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$"""),
        violationFactory = ViolationFactory { violation("Invalid email format") }
    )
}
```

Usage:

```kotlin
verifyCollecting {
    username verifyWith MyStringRules.notBlank()  // uses custom message
    email verifyWith MyStringRules.email()        // uses custom rule
}
```

## Rule Provider Reference

| Provider                 | Type Parameter      | Use For                          |
|--------------------------|---------------------|----------------------------------|
| `StringRuleProvider`     | `String`            | Text validation                  |
| `ComparableRuleProvider` | `T : Comparable<T>` | Numbers, dates, comparable types |
| `CollectionRuleProvider` | `C : Collection<E>` | Lists, sets, collections         |
