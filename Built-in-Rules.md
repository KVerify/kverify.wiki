# Built-in Rules

The built-in rules are in `kverify-rule-set`, in the package `io.github.kverify.ruleset`. A rule is an extension
function on a `ValueValidationScope`, so you call it on the scope that `forProperty` or `forValue` returns.

Every rule takes an optional `reason`. When it is omitted, the default message from the tables below is used. Supply your
own wherever a more precise explanation adds value:

```kotlin
forProperty(user::age).atLeast(18, reason = "User must be at least 18 years old")
```

A rule that fails reports a typed violation, listed in the last section.

---

## Any rules

Applied to `ValueValidationScope<Any?>`, which is every scope.

| Rule        | Fails when          | Default reason     | Violation type     |
|-------------|---------------------|--------------------|--------------------|
| `notNull()` | The value is `null` | `Must not be null` | `NotNullViolation` |

```kotlin
validateCollecting {
    forProperty(user::referralCode).notNull()
}
```

`notNull` only reports. It does not make the value non-null for the rules that follow; for that, use
`takeIfValueNotNull` ([Nullable Values](Nullable-Values)).

---

## String rules

Applied to `ValueValidationScope<CharSequence>`, so they work for `String` and the other `CharSequence` types.

| Rule                                  | Fails when                                            | Default reason                                       | Violation type           |
|---------------------------------------|-------------------------------------------------------|------------------------------------------------------|--------------------------|
| `notBlank()`                          | The string is blank                                   | `Must not be blank`                                  | `NotBlankViolation`      |
| `minLength(minLength)`                | The string is shorter than `minLength`                | `Length must be at least <minLength>`                | `MinLengthViolation`     |
| `maxLength(maxLength)`                | The string is longer than `maxLength`                 | `Length must be at most <maxLength>`                 | `MaxLengthViolation`     |
| `exactLength(expectedLength)`         | The string length does not equal `expectedLength`     | `Length must be exactly <expectedLength>`            | `ExactLengthViolation`   |
| `lengthBetween(minLength, maxLength)` | The string length is outside `[minLength, maxLength]` | `Length must be between <minLength> and <maxLength>` | `LengthBetweenViolation` |

```kotlin
validateCollecting {
    forProperty(user::username).run {
        notBlank()
        lengthBetween(3, 20)
    }
    forProperty(user::bio).maxLength(160)
    forProperty(user::countryCode).exactLength(2)
}
```

---

## Comparable rules

Applied to `ValueValidationScope<T>` where `T : Comparable<T>`. They work with any type that implements `Comparable`,
including integers, decimals, versions and dates.

| Rule                        | Fails when                                   | Default reason                        | Violation type         |
|-----------------------------|----------------------------------------------|---------------------------------------|------------------------|
| `atLeast(min)`              | The value is less than `min`                 | `Must be at least <min>`              | `AtLeastViolation`     |
| `atMost(max)`               | The value is greater than `max`              | `Must be at most <max>`               | `AtMostViolation`      |
| `greaterThan(minExclusive)` | The value is not greater than `minExclusive` | `Must be greater than <minExclusive>` | `GreaterThanViolation` |
| `lessThan(maxExclusive)`    | The value is not less than `maxExclusive`    | `Must be less than <maxExclusive>`    | `LessThanViolation`    |
| `between(min, max)`         | The value is outside `[min, max]`            | `Must be between <min> and <max>`     | `BetweenViolation`     |

```kotlin
validateCollecting {
    forProperty(user::age).atLeast(18)
    forProperty(release::version).atLeast(requiredVersion)
    forProperty(session::createdAt).atMost(now)
    forProperty(order::total).greaterThan(0.0)
    forProperty(product::rating).between(1, 5)
}
```

`Double` and `Float` are compared like Kotlin's own `<` and `>`, by the IEEE 754 rules: `-0.0` equals `0.0`, and every
comparison with `NaN` is `false`, so a `NaN` value or bound is never reported:

```kotlin
validateCollecting {
    forValue(Double.NaN).atLeast(0.0)  // valid
    forValue(Double.NaN).atMost(0.0)   // valid
    forValue(-0.0).atLeast(0.0)        // valid
    forValue(-0.0).greaterThan(0.0)    // reported
}
```

As with `<`, this needs the value typed as `Double` or `Float`. Inside your own generic `T : Comparable<T>` function,
the rules compare with `compareTo`, where `NaN` is the greatest value and `-0.0` is less than `0.0`.

---

## Collection rules

Applied to `ValueValidationScope<Collection<*>>`, so they work for `List`, `Set` and every other `Collection`.

| Rule                            | Fails when                                       | Default reason                                 | Violation type         |
|---------------------------------|--------------------------------------------------|------------------------------------------------|------------------------|
| `minSize(minSize)`              | The collection has fewer than `minSize` elements | `Size must be at least <minSize>`              | `MinSizeViolation`     |
| `maxSize(maxSize)`              | The collection has more than `maxSize` elements  | `Size must be at most <maxSize>`               | `MaxSizeViolation`     |
| `exactSize(expectedSize)`       | The size does not equal `expectedSize`           | `Size must be exactly <expectedSize>`          | `ExactSizeViolation`   |
| `sizeBetween(minSize, maxSize)` | The size is outside `[minSize, maxSize]`         | `Size must be between <minSize> and <maxSize>` | `SizeBetweenViolation` |
| `distinct()`                    | The collection contains equal elements           | `Must contain only distinct elements`          | `DistinctViolation`    |

```kotlin
validateCollecting {
    forProperty(order::items).sizeBetween(1, 100)
    forProperty(user::tags).run {
        distinct()
        maxSize(10)
    }
}
```

---

## Violation types

Every built-in rule reports a typed violation that implements `ViolationWithPath`. In addition to `reason`, each one
carries the `validationPath` of the value that failed, and the values the rule was given.

All violation types are in the `io.github.kverify.ruleset` package.

| Violation type           | Carries                                              |
|--------------------------|------------------------------------------------------|
| `NotNullViolation`       | `validationPath`, `reason`                           |
| `NotBlankViolation`      | `validationPath`, `reason`                           |
| `MinLengthViolation`     | `minLength`, `validationPath`, `reason`              |
| `MaxLengthViolation`     | `maxLength`, `validationPath`, `reason`              |
| `ExactLengthViolation`   | `expectedLength`, `validationPath`, `reason`         |
| `LengthBetweenViolation` | `minLength`, `maxLength`, `validationPath`, `reason` |
| `AtLeastViolation`       | `min`, `validationPath`, `reason`                    |
| `AtMostViolation`        | `max`, `validationPath`, `reason`                    |
| `GreaterThanViolation`   | `minExclusive`, `validationPath`, `reason`           |
| `LessThanViolation`      | `maxExclusive`, `validationPath`, `reason`           |
| `BetweenViolation`       | `min`, `max`, `validationPath`, `reason`             |
| `MinSizeViolation`       | `minSize`, `validationPath`, `reason`                |
| `MaxSizeViolation`       | `maxSize`, `validationPath`, `reason`                |
| `ExactSizeViolation`     | `expectedSize`, `validationPath`, `reason`           |
| `SizeBetweenViolation`   | `minSize`, `maxSize`, `validationPath`, `reason`     |
| `DistinctViolation`      | `validationPath`, `reason`                           |

The violations of the comparable rules have a type parameter, for example `AtLeastViolation<T>`, because they hold a
value of the type that was compared.

These types let you handle specific failures by type rather than by parsing strings:

```kotlin
violations
    .filterIsInstance<MinLengthViolation>()
    .forEach { println("${it.validationPath}: must be at least ${it.minLength} characters") }
```

For a username of two characters, the code prints:

```text
[NamePathSegment(username)]: must be at least 3 characters
```

## Next steps

- [Violation](Violation) — what the typed violations have in common, and how to write your own
- [Custom Rules](Custom-Rules) — write a rule that is not on this page
