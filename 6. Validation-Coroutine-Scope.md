A `ValidationContext` that also implements `CoroutineScope`, enabling validation with suspend functions.

```kotlin
interface ValidationCoroutineScope :
    ValidationContext,
    CoroutineScope
```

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
    // Call suspend functions within validation
    val existingEmail = database.findByEmail(user.email)
    failIf(existingEmail != null) {
        violation("Email already exists")
    }

    // Regular validation
    user.name verifyWith notBlankRule
    user.age verifyWith ageRule

    // More async validation
    val bannedDomain = apiClient.checkBannedDomain(user.email)
    failIf(bannedDomain) {
        violation("Email domain is banned")
    }
}
```

## Available Implementations

KVerify currently provides one built-in coroutine context:

- [FirstViolationValidationCoroutineScope](FirstViolationValidationCoroutineScope.md) - Thread-safe first-violation validation

You can create custom implementations by extending `ValidationCoroutineScope`:

```kotlin
class CustomCoroutineContext(
    scope: CoroutineScope
) : ValidationCoroutineScope {
    override val coroutineContext = scope.coroutineContext

    val violations = mutableListOf<Violation>()

    override fun onFailure(violation: Violation) {
        violations.add(violation)
    }
}
```

## See Also

- [FirstViolationValidationCoroutineScope](https://github.com/KVerify/kverify/wiki/9.-First-Violation%20Validation%20Coroutine%20Scope) - Coroutine-based first-violation context
