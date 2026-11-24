# ValidationContext

`ValidationContext` must be an immutable, iterable collection of `Element`s that travels through a validation. Every
`ValidationScope` holds one. It carries information such as validation path, which `forProperty`, `each` and `+` add to,
and any data of your own ([Custom Element](Custom-Element)). A nested scope must never change the context of the scope
it came from.

It has four members. `ValidationContext` is an interface, so what follows is a contract: the compiler cannot check it,
and an implementation has to keep it.

| Member          | Must                                                                                  |
|-----------------|---------------------------------------------------------------------------------------|
| `plus(other)`   | Return a context with the elements of `other` added, and leave this context unchanged |
| `get(key)`      | Return the element with that key, or `null` if there is none                          |
| `minusKey(key)` | Return a context without the element with that key, and leave this context unchanged  |
| `iterator()`    | Iterate over the elements                                                             |

`EmptyValidationContext` is the context with no elements. Every validation starts from it unless you pass another
`validationContext` to `validateCollecting` or `validateThrowing`.

## Combining elements

What `plus` does when it is given an element whose key is already in the context is up to the implementation.
`ValidationContext` itself says nothing about it.

A context that combines elements is advised to use `onCollision` of the key (see [Element and Key](Element-and-Key)) for
this case. The advice is a convention, so the element, not the context, decides how two of its values are combined.

## PersistentValidationContext

`PersistentValidationContext` is the implementation that KVerify provides. It stores its elements as a linked list,
iterates them from the oldest to the newest, and follows the convention above: when an element with a stored key is
added, it holds the result of `onCollision`. You get one when you add an element to another element, for example
`RequestIdElement("req-1") + pathName("a")`.

See [PersistentValidationContext](PersistentValidationContext) for what it does, and [Custom Context](Custom-Context)
for how to write a context of your own.

## Next steps

- [Element and Key](Element-and-Key) — the pieces a context is made of
- [PersistentValidationContext](PersistentValidationContext) — the context that KVerify provides
- [Custom Context](Custom-Context) — store elements in your own way
- [Custom Element](Custom-Element) — put data of your own into a context
