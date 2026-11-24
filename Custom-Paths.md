# Custom Paths

`forProperty` and `each` add to the path for you. This page is for the cases where you want to choose the path yourself.

## A value without a name

`forValue` creates a scope from any value and leaves the path as it is. It is a member of the scope, so it needs no
import:

```kotlin
validateCollecting {
    forProperty(request::email).notBlank() // path: [NamePathSegment(email)]
    forValue(request.email).notBlank()     // path: []
}
```

## A name of your own

`pathName(name)` and `pathIndex(index)` create a path of one segment. Add them to a scope with `plus` to take control of
the path yourself.

Use `pathName` to give a value a name of your own, for example a user-facing or localized field name:

```kotlin
validateCollecting {
    plus(pathName("request_email")).forValue(request.email).notBlank()
    // path: [NamePathSegment(request_email)]
}
```

Or to group related checks under one name:

```kotlin
validateCollecting {
    plus(pathName("shippingAddress")).run {
        forProperty(user.address::street).notBlank() // [NamePathSegment(shippingAddress), NamePathSegment(street)]
        forProperty(user.address::city).notBlank()   // [NamePathSegment(shippingAddress), NamePathSegment(city)]
        forProperty(user.address::zip).notBlank()    // [NamePathSegment(shippingAddress), NamePathSegment(zip)]
    }
}
```

## A position of your own

`pathIndex` is the same for a position. Usually `each` does it for you: it runs a block for every element of a list and
adds the position of the element to the path.

```kotlin
data class Item(val name: String, val archived: Boolean)
data class Request(val items: List<Item>)

validateCollecting {
    forProperty(request::items).each {
        forProperty(value::name).notBlank()
    }
}
```

For a request whose items at the positions `1`, `2` and `3` have a blank name, the paths of the violations are:

```text
[NamePathSegment(items), IndexPathSegment(1), NamePathSegment(name)]
[NamePathSegment(items), IndexPathSegment(2), NamePathSegment(name)]
[NamePathSegment(items), IndexPathSegment(3), NamePathSegment(name)]
```

Use `pathIndex` when you iterate yourself. This loop skips the archived items and still reports the position of an item
in the original list:

```kotlin
validateCollecting {
    request.items.forEachIndexed { index, item ->
        if (item.archived) return@forEachIndexed

        plus(pathName("items") + pathIndex(index)).forProperty(item::name).notBlank()
    }
}
```

If the item at the position `1` is archived, the paths of the violations are:

```text
[NamePathSegment(items), IndexPathSegment(2), NamePathSegment(name)]
[NamePathSegment(items), IndexPathSegment(3), NamePathSegment(name)]
```

## Reading a path

A path is a `List<ValidationPathSegment>`, in the order the segments were added. Each segment is either a
`NamePathSegment`, a named field or property, or an `IndexPathSegment`, a position in a collection. The segments are in
the package `io.github.kverify.core`.

A violation that implements `ViolationWithPath` carries its path in `validationPath`. A path prints as the list of its
segments, which makes it easy to read in logs. To work with the segments, match on the two types:

```kotlin
val names =
    violation.validationPath.map { segment ->
        when (segment) {
            is NamePathSegment -> segment.name
            is IndexPathSegment -> "[${segment.index}]"
        }
    }

println(names)
```

For a violation with the path `[NamePathSegment(items), IndexPathSegment(1), NamePathSegment(name)]`, the code
prints:

```text
[items, [1], name]
```

## The path inside a rule

Inside a rule, the path of the value that is being validated is `validationContext.toValidationPath()`. It is an empty
list when nothing has been added to the context, for example for a value created with `forValue`:

```kotlin
println(EmptyValidationContext.toValidationPath())
```

```text
[]
```

## Next steps

- [Custom Rules](Custom-Rules) — report the path in a violation of your own
- [Violation](Violation) — `ViolationWithPath`
