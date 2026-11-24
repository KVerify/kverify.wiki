# Nullable Values

The built-in rules need a non-null value: `minLength` is defined for `ValueValidationScope<CharSequence>`, which a
`ValueValidationScope<String?>` is not. There are two ways to deal with a value that can be `null`.

## Skip the rules when the value is null

`takeIfValueNotNull` narrows the scope when the value is not `null`, and returns `null` otherwise:

```kotlin
validateCollecting {
    forProperty(user::middleName).takeIfValueNotNull()?.run {
        notBlank()
        lengthBetween(2, 50)
    }
}
```

If `middleName` is `null`, no rule is applied. If it is not, the rules run on the `String`.

## Report a null

To report a `null` instead, use `notNull`:

```kotlin
validateCollecting {
    forProperty(user::referralCode).notNull()
}
```

`notNull` is applied to every scope, so it works on a nullable value. It only reports. It does not make the value
non-null for the rules that follow; for that, use `takeIfValueNotNull`.

## Both

To require a value and then check it, report the `null` and continue only for a non-null value:

```kotlin
validateCollecting {
    forProperty(user::middleName)
        .apply { notNull() }
        .takeIfValueNotNull()
        ?.run { minLength(2) }
}
```

## Next steps

- [Built-in Rules](Built-in-Rules) — the rules that need a non-null value
- [Nested Objects](Nested-Objects) — validate the properties of a value
