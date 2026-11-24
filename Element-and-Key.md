# Element and Key

## Element

`ValidationContext.Element` is one piece of data in a context. It has a `key`. An `Element` is itself a
`ValidationContext`, one that holds only itself, which is why `+` works the same for elements and for whole contexts.

The path is an element too: `pathName` and `pathIndex` return a `ValidationPathElement`.

## Key

`ValidationContext.Key<E>` is what `get` takes. `E` is the type of the element, so `get` returns an `E?`. The key is
usually the companion object of the element class, so the class name can be used as the key:

```kotlin
val requestId: RequestIdElement? = context[RequestIdElement]
```

(`RequestIdElement` is defined on [Custom Element](Custom-Element).)

## onCollision

A key has one function:

```kotlin
fun onCollision(oldElement: Element, newElement: Element): Element
```

`PersistentValidationContext` calls it when an element is added and the context already holds one with the same key,
and the context holds the element that the function returns (see
[PersistentValidationContext](PersistentValidationContext)).

That is all that is promised. What `onCollision` returns is up to the key. It can keep the old element, take the new one,
or build a third. A `ValidationContext` of your own can call `onCollision` as well, and that is the convention (see
[ValidationContext](ValidationContext)), but nothing makes it do so.

## Next steps

- [PersistentValidationContext](PersistentValidationContext) — where `onCollision` is called
- [Custom Element](Custom-Element) — write an element and a key of your own
- [Custom Context](Custom-Context) — a context that calls `onCollision`, or does not
