# PersistentValidationContext

`PersistentValidationContext` is the context that holds one or more elements. You create one with
`PersistentValidationContext(element)`, or by adding an element to another element:

```kotlin
println((RequestIdElement("req-1") + pathName("a"))::class.simpleName)
println((pathName("a") + pathName("b"))::class.simpleName)
```

The code prints:

```text
PersistentValidationContext
ValidationPathElement
```

Two path elements are the exception. Their sum is one `ValidationPathElement` with the segments of both, not a
`PersistentValidationContext`.

Adding to a `PersistentValidationContext` returns a new `PersistentValidationContext` and leaves the old one unchanged.
It iterates its elements from the oldest to the newest:

```kotlin
val context = RequestIdElement("req-1") + pathName("a") + pathName("b") + TraceElement(listOf("x"))

for (element in context) {
    println(element::class.simpleName)
}
```

(`RequestIdElement` and `TraceElement` are defined on [Custom Element](Custom-Element).)

The code prints:

```text
RequestIdElement
ValidationPathElement
TraceElement
```

## When the key is already there

If the element being added has the same key as an element the context already holds, the context calls `onCollision`
(see [Element and Key](Element-and-Key)) on the key of the stored element. The stored element is `oldElement` and the
added one is `newElement`.

**The element that `onCollision` returns is the one the context holds.** That is the only promise
about `onCollision`. What it returns is up to the key.

The key of the path returns an element with the segments of both paths, which is why `pathName("a")` and `pathName("b")`
above are one `ValidationPathElement` with two segments. `RequestIdElement` and `TraceElement` define their own keys
on [Custom Element](Custom-Element).

## Reading and removing

`get` and `minusKey` take a key:

```kotlin
println(context[RequestIdElement]?.requestId)
println(context.minusKey(RequestIdElement).toValidationPath())
println(context.minusKey(RequestIdElement)[RequestIdElement])
```

```text
req-1
[NamePathSegment(a), NamePathSegment(b)]
null
```

## Next steps

- [Custom Element](Custom-Element) — an element that replaces and an element that merges
- [ValidationContext](ValidationContext) — the interface
- [Custom Context](Custom-Context) — store elements in a way of your own
