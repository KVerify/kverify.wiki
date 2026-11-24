# Custom Context

A `ValidationContext` decides how the elements of a validation are stored. `PersistentValidationContext` is the
context that KVerify creates when you add elements together. Implement `ValidationContext` yourself when you want to
store them differently, for example in a list or a map.

## Conventions

`ValidationContext` is an interface, so nothing checks what an implementation does. KVerify's own context follows
these conventions, and the rest of KVerify is written with them in mind:

- **A context never changes.** `plus` and `minusKey` return a new context and leave this one as it is. A scope passes
  its
  context on to nested scopes, so a context that changed would change the context of every scope that shares it.
- **`plus` adds the elements of `other` one by one.** An element is a context that holds only itself, so iterating
  `other` handles an element and a whole context alike.
- **When the key of an added element is already stored, `plus` calls `onCollision`** on the key of the stored element,
  with the stored element as `oldElement` and the added one as `newElement`, and stores the result in the place of the
  stored element (see [Element and Key](Element-and-Key)). This is how the path grows with every `forProperty`.
- **A key has one element.** `get` returns the element with the key, or `null`, and `iterator` returns every element
  once.
- **`minusKey` returns a context without the element with the key.**

## A context that stores elements in a list

```kotlin
class ListValidationContext private constructor(
    private val elements: List<ValidationContext.Element>,
) : ValidationContext {
    constructor() : this(emptyList())

    override fun plus(other: ValidationContext): ValidationContext {
        val result = elements.toMutableList()

        for (added in other) {
            val index = result.indexOfFirst { it[added.key] != null }
            if (index == -1) {
                result.add(added)
                continue
            }

            val stored = result[index]
            result[index] = stored.key.onCollision(stored, added)
        }

        return ListValidationContext(result)
    }

    override fun <E : ValidationContext.Element> get(key: ValidationContext.Key<E>): E? =
        elements.firstNotNullOfOrNull { it[key] }

    override fun minusKey(key: ValidationContext.Key<*>): ValidationContext =
        ListValidationContext(elements.filter { it[key] == null })

    // A copy, so that the iterator cannot change this context.
    override fun iterator(): Iterator<ValidationContext.Element> = elements.toList().iterator()
}
```

`plus` copies the list and works on the copy, so the list of this context is never touched. The constructor is private
and the only public one creates an empty context, so no one outside holds a list that they could change. `plus`, `get`
and `minusKey` find an element by calling its `get` with the key, as `PersistentValidationContext` does, and do not keep
the result anywhere else.

Pass the context to `validateCollecting` or `validateThrowing`, or to `ValidationScope`. Every scope function that adds
to the context, `forProperty` and `each` among them, calls its `plus`:

```kotlin
val violations =
    validateCollecting(validationContext = ListValidationContext()) {
        forProperty(user::name).notBlank()
        forProperty(user::address).run {
            forProperty(value::street).notBlank()
            forProperty(value::zip).notBlank()
        }
    }

violations
    .filterIsInstance<ViolationWithPath>()
    .forEach { println(it.validationPath) }
```

For a user with a blank name, street and zip, the code prints:

```text
[NamePathSegment(name)]
[NamePathSegment(address), NamePathSegment(street)]
[NamePathSegment(address), NamePathSegment(zip)]
```

## When a convention is broken

Nothing stops a context from breaking a convention, and the same validation then gives a different result. Each case
below changes one thing in `ListValidationContext` and runs the code above.

**`onCollision` is not called.** It is optional for a context: only `PersistentValidationContext` is promised to call
it, and what a context does with an added element whose key is stored is up to the context. This case replaces the
stored element with the added one, `result[index] = added`. The validation path is an element, and its key appends the
segments of the added path in `onCollision`. Without that call nothing combines the two paths, and each `forProperty`
replaces the path instead of extending it:

```text
[NamePathSegment(name)]
[NamePathSegment(street)]
[NamePathSegment(zip)]
```

**A context changes itself.** `plus` adds the elements to the list of this context, which is then mutable, and returns
`this`. Every scope now shares one context, so the path keeps what all the previous scopes added:

```text
[NamePathSegment(name)]
[NamePathSegment(name), NamePathSegment(address), NamePathSegment(street)]
[NamePathSegment(name), NamePathSegment(address), NamePathSegment(street), NamePathSegment(zip)]
```

It also changes the context that was added to. After `val child = parent + RequestIdElement("child")`, where `parent`
held `RequestIdElement("parent")` (see [Custom Element](Custom-Element)), reading the request ID from `parent` returns
`child`.

## Next steps

- [ValidationContext](ValidationContext) — what a context must do
- [PersistentValidationContext](PersistentValidationContext) — the context that KVerify provides
- [Custom Element](Custom-Element) — put data of your own into a context
