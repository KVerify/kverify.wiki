# Reusable Validations

A validation can be written once as an extension function on `ValidationScope` and run with either
[`validateCollecting` or `validateThrowing`](Collecting-and-Throwing):

```kotlin
fun ValidationScope.validate(user: User) {
    forProperty(user::name).run {
        notBlank()
        lengthBetween(3, 20)
    }
    forProperty(user::age).atLeast(18)
}

val violations = validateCollecting { validate(user) }
```

It runs in any scope, with whichever strategy and context that scope has.

## Inside another scope function

Because it is an extension on `ValidationScope`, it can also be called from inside another scope function, and it then
adds its checks under the current path:

```kotlin
fun ValidationScope.validateItem(item: Item) {
    forProperty(item::name).notBlank()
}

validateCollecting {
    forProperty(request::items).each {
        validateItem(value)
    }
}
```

For an item with a blank name at index `1`, the path of the violation is
`[NamePathSegment(items), IndexPathSegment(1), NamePathSegment(name)]`.

## Next steps

- [Custom Rules](Custom-Rules) — a reusable check for one value instead of a whole object
- [Collections](Collections) — `each`
