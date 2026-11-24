# ValidationScope

A `ValidationScope` is the receiver of every validation block. It holds two things:

- a `validationStrategy`, which decides what happens when a rule reports a violation (see
  [Custom Strategies](Custom-Strategies));
- a `validationContext`, which carries the validation path and any data of your own (see
  [ValidationContext](ValidationContext)).

`validateCollecting` and `validateThrowing` create a scope and run your block in it. A scope is never changed: every
function that "adds" something to it returns a new scope.

## ValueValidationScope

A `ValueValidationScope<V>` is a `ValidationScope` that also holds a `value`. Rules are extension functions on it, which
is why `notBlank` is available for a `String` and `atLeast` for an `Int`.

`forProperty` creates one from a property reference and adds the name of the property to the path:

```kotlin
validateCollecting {
    forProperty(user::name).notBlank()
}
```

`forValue` creates one from any value and leaves the path as it is (see [Custom Paths](Custom-Paths)). To apply several
rules to the same value, call them inside `run` (see [Getting Started](Getting-Started)).

## failIf and failWith

Rules call two functions on the scope to report a violation. You can call them directly for a check that no rule covers:

```kotlin
validateCollecting {
    failIf(user.name.isBlank()) {
        ViolationReason("Name must not be blank")
    }

    if (user.address.city.isEmpty()) {
        failWith(ViolationReason("City must not be empty"))
    }
}
```

`failIf` takes a condition and a lambda that builds the violation. The lambda runs only when the condition is `true`, so
a violation is not created for a value that is valid. `failWith` passes a violation you have already built to the
strategy of the scope.

Both do what the strategy of the scope says: `validateCollecting` stores the violation, `validateThrowing` throws it.

For writing your own reusable rules, see [Custom Rules](Custom-Rules).

## Creating a scope yourself

`validateCollecting` and `validateThrowing` are shortcuts. A scope can be created from any strategy and context:

```kotlin
val violations = mutableListOf<Violation>()

val scope =
    ValidationScope(
        validationStrategy = CollectingValidationStrategy(violations),
        validationContext = EmptyValidationContext,
    )

scope.forProperty(user::name).notBlank()
```

`ValidationScope` and `ValueValidationScope` are interfaces that can change in any release, so implementing one
produces a warning until you opt in with `@OptIn(InternalForInheritanceKverifyApi::class)`. To change what happens to a
reported violation, write a [strategy](Custom-Strategies); to carry data of your own, write a
[context element](Custom-Element).

## Next steps

- [Custom Strategies](Custom-Strategies) — what happens to a reported violation
- [ValidationContext](ValidationContext) — what a scope carries besides the strategy
