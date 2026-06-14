# Installation

KVerify is published on Maven Central.

## Gradle

Most projects should depend on `kverify-rule-set`:

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-rule-set:<version>")
}
```

`kverify-rule-set` includes the validation engine and the built-in rules.

## Core only

Use `kverify-core` only if you want the validation engine without the built-in rules:

```kotlin
dependencies {
    implementation("io.github.kverify:kverify-core:<version>")
}
```

## Version

You can find the latest version on [Maven Central](https://central.sonatype.com/namespace/io.github.kverify).

## Requirements

KVerify requires Kotlin 1.9+ and supports Kotlin Multiplatform.
