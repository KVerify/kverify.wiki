A thread-safe, coroutine-enabled context that records the first violation and skips subsequent rules.

```kotlin
interface FirstViolationValidationCoroutineScope :
    ValidationCoroutineScope,
    FirstViolationValidationContext
```

Combines the behavior of `FirstViolationValidationContext` with `CoroutineScope`, providing thread-safe first-violation
validation for concurrent validation scenarios.

## Installation

Add the coroutine module to your dependencies:

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-coroutine-core:VERSION")
}
```

## Usage

```kotlin
suspend fun validateUser(user: User): ValidationResult = verifyFirstSuspending {
    // Async validation
    val existingUser = database.findByEmail(user.email)
    failIf(existingUser != null) {
        violation("Email already taken")
    }

    // Regular validation
    user.name verifyWith notBlankRule

    val bannedIp = apiClient.checkBannedIp(user.ipAddress)
    failIf(bannedIp) {
        violation("IP address is banned")
    }
}
```

## Thread Safety

This implementation is **thread-safe**. It uses atomic operations (`compareAndSet`) to ensure only the first violation
is recorded, even in concurrent scenarios.

```kotlin
// Thread-safe atomic implementation
override fun onFailure(violation: Violation) {
    atomicFirstViolation.compareAndSet(null, violation)
}
```

## Parallel Validation

```kotlin
suspend fun validateInParallel(user: User): ValidationResult = verifyFirstSuspending {
    // Launch parallel async validations
    val emailCheck = async {
        val exists = database.emailExists(user.email)
        failIf(exists) { violation("Email taken") }
    }

    val usernameCheck = async {
        val exists = database.usernameExists(user.username)
        failIf(exists) { violation("Username taken") }
    }

    // Wait for both (thread-safe violation recording)
    emailCheck.await()
    usernameCheck.await()
}
```

## Comparison with Other Contexts

| Context                                  | Suspending? | Thread-Safe? | Stops Early?   |
|------------------------------------------|-------------|--------------|----------------|
| `FirstViolationValidationContext`        | No          | **No**       | Yes (attempts) |
| `FirstViolationValidationCoroutineScope` | **Yes**     | **Yes**      | Yes (attempts) |
| `ThrowingValidationContext`              | No          | N/A          | Yes (throws)   |
| `CollectingValidationContext`            | No          | No           | No             |

## API Reference

### Functions

| Function                    | Description                                     |
|-----------------------------|-------------------------------------------------|
| `verifyFirstSuspending { }` | Suspending validation, stops at first violation |

### Return Type

Returns `ValidationResult`:

- `ValidationResult.Valid` if no violations
- `ValidationResult.Invalid(firstViolation)` with the first violation encountered

## Implementation Details

The internal implementation uses `kotlinx.atomicfu` for thread-safe atomic operations:

```kotlin
private val atomicFirstViolation: AtomicRef<Violation?> = atomic(null)

override fun onFailure(violation: Violation) {
    atomicFirstViolation.compareAndSet(null, violation)
}
```

This ensures that even if multiple coroutines report violations simultaneously, only the first one is recorded.
