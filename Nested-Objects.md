# Nested Objects

`forProperty` can be called on a `ValueValidationScope` as well. The path of the outer scope is kept, so the names
stack up:

```kotlin
data class Address(val street: String, val city: String)
data class User(val name: String, val middleName: String?, val address: Address)

validateCollecting {
    forProperty(user::name).notBlank()                   // path: [NamePathSegment(name)]
    forProperty(user::address).run {
        forProperty(value::street).notBlank()            // path: [NamePathSegment(address), NamePathSegment(street)]
        forProperty(value::city).notBlank()              // path: [NamePathSegment(address), NamePathSegment(city)]
    }
}
```

Inside `run`, `value` is the `Address`, so `value::street` is a property reference like any other.

## Next steps

- [Collections](Collections) — validate every element of a list
- [Reusable Validations](Reusable-Validations) — move the validation of `Address` into a function
- [Custom Paths](Custom-Paths) — choose the name that appears in the path
