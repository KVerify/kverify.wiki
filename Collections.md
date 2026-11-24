# Collections

`each` runs a block for every element of an `Iterable`. The block receives a scope for the element, with the index of the
element added to the path:

```kotlin
data class OrderItem(val name: String, val price: Double)
data class Order(val customer: String, val items: List<OrderItem>)

val violations =
    validateCollecting {
        forProperty(order::customer).notBlank()
        forProperty(order::items).run {
            minSize(1)
            each {
                forProperty(value::name).notBlank()
                forProperty(value::price).greaterThan(0.0)
            }
        }
    }

violations
    .filterIsInstance<ViolationWithPath>()
    .forEach { println(it.validationPath) }
```

For an order with an empty customer and a second item with a blank name and a negative price, the code prints:

```text
[NamePathSegment(customer)]
[NamePathSegment(items), IndexPathSegment(1), NamePathSegment(name)]
[NamePathSegment(items), IndexPathSegment(1), NamePathSegment(price)]
```

`minSize(1)` and `each` both work on the scope of the list, so they are called inside `run`.

The rules that check the collection itself (`minSize`, `maxSize`, `distinct` and the others) are on the
[Built-in Rules](Built-in-Rules) page.

## Next steps

- [Nested Objects](Nested-Objects) — validate the properties of each element
- [Custom Paths](Custom-Paths) — add the index yourself when you iterate without `each`
