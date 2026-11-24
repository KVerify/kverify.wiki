# Installation

KVerify is published on Maven Central.

## Gradle

Make sure that you have `mavenCentral()` in the list of repositories:

```kotlin
repositories {
    mavenCentral()
}
```

Most projects should depend on `kverify-rule-set`:

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-rule-set:<VERSION>")
}
```

`kverify-rule-set` includes the validation engine and the built-in rules.

## Core only

Use `kverify-core` only if you want the validation engine without the built-in rules:

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-core:<VERSION>")
}
```

## Version

Replace `<VERSION>` with one of the versions listed on the
[releases page](https://github.com/KVerify/kverify/releases).

## Requirements

- Kotlin 2.4 or later. On the JVM, Kotlin 2.3 or later, because a JVM compiler can read libraries built for the next
  language version.
- On the JVM, Java 8 or later.

## Supported platforms

JVM, JS, Wasm (JS and WASI), and Native: iOS, macOS, tvOS, watchOS, Android Native (arm32, arm64, x86, x64), Linux (x64,
arm64) and Windows (mingwX64).

## Next steps

- [Getting Started](Getting-Started) — write your first validation
