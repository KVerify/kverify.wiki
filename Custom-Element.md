# Custom Element

You can attach data of your own to a scope by implementing `ValidationContext.Element` and a `ValidationContext.Key` for
it. The data then travels with the scope and can be read inside any rule.

A practical example: a request ID that every violation should carry, so it can be sent back to the frontend. A rule is
an extension function and does not see the call site, so the context is the only way to hand it data without adding a
parameter to every call.

## The element and its key

The key is the companion object, so the class name can be used wherever a key is needed:

```kotlin
class RequestIdElement(
    val requestId: String,
) : ValidationContext.Element {
    override val key: ValidationContext.Key<*>
        get() = Key

    companion object Key : ValidationContext.Key<RequestIdElement> {
        override fun onCollision(
            oldElement: ValidationContext.Element,
            newElement: ValidationContext.Element,
        ): ValidationContext.Element = newElement
    }
}
```

This `onCollision` returns `newElement`, so a request ID that is added replaces the one that is stored.
`PersistentValidationContext` calls it when an element with the same key is added, and holds the result (see
[PersistentValidationContext](PersistentValidationContext)). A context of your own is free to ignore it (see
[Custom Context](Custom-Context)).

## A rule that reads the element

A reusable rule that reads the element and puts the request ID into its violation:

```kotlin
class NotBlankTrackedViolation(
    val requestId: String,
    override val validationPath: List<ValidationPathSegment>,
) : ViolationWithPath {
    override val reason: String = "[$requestId] Field must not be blank"
}

fun ValueValidationScope<String>.notBlankTracked() {
    val requestId = validationContext[RequestIdElement]?.requestId ?: "unknown"

    failIf(value.isBlank()) {
        NotBlankTrackedViolation(
            requestId = requestId,
            validationPath = validationContext.toValidationPath(),
        )
    }
}
```

## Attaching the element

The caller attaches the request ID once, and every rule that needs it reads it from the context:

```kotlin
val violations =
    validateCollecting(validationContext = RequestIdElement("req-abc-123")) {
        forProperty(request::username).notBlankTracked()
        forProperty(request::email).notBlankTracked()
    }

violations.forEach { println(it.reason) }
```

The code prints:

```text
[req-abc-123] Field must not be blank
[req-abc-123] Field must not be blank
```

No request ID is passed anywhere in the call chain. Without an element, the rule falls back to `unknown`. A nested scope
can replace the element for the values inside it:

```kotlin
validateCollecting {
    forProperty(request::username).notBlankTracked()                                      // [unknown]
    plus(RequestIdElement("inner")).forProperty(request::email).notBlankTracked()      // [inner]
}
```

## Merging instead of replacing

When the data should be combined rather than replaced, merge it in `onCollision`. Adding one element to another creates a
`PersistentValidationContext`, which calls it. This element collects steps from every scope that adds one:

```kotlin
class TraceElement(
    val steps: List<String>,
) : ValidationContext.Element {
    override val key: ValidationContext.Key<*>
        get() = Key

    companion object Key : ValidationContext.Key<TraceElement> {
        override fun onCollision(
            oldElement: ValidationContext.Element,
            newElement: ValidationContext.Element,
        ): ValidationContext.Element {
            if (oldElement !is TraceElement || newElement !is TraceElement) return newElement

            return TraceElement(oldElement.steps + newElement.steps)
        }
    }
}

val merged = TraceElement(listOf("a")) + TraceElement(listOf("b"))

println(merged[TraceElement]?.steps)
```

The code prints:

```text
[a, b]
```

## Next steps

- [Element and Key](Element-and-Key) — what the two interfaces are
- [PersistentValidationContext](PersistentValidationContext) — where `onCollision` is called
- [Custom Context](Custom-Context) — decide yourself how elements are stored
- [Custom Rules](Custom-Rules) — more about writing rules
