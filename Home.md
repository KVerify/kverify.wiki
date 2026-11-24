# KVerify

Type-safe, composable validation for Kotlin Multiplatform. No annotations, no reflection, no framework lock-in — just a
clean DSL and typed violations you can actually work with.

## How do I...

**Start**

- ...add KVerify to my project? [Installation](Installation)
- ...write my first validation? [Getting Started](Getting-Started)
- ...validate a value that can be `null`? [Nullable Values](Nullable-Values)
- ...write a rule and a violation of my own? [Custom Rules](Custom-Rules)
- ...choose the name of a value in the path? [Custom Paths](Custom-Paths)

**Validate more**

- ...validate the properties of a property? [Nested Objects](Nested-Objects)
- ...validate every element of a list? [Collections](Collections)
- ...get all violations, or stop at the first? [Collecting and Throwing](Collecting-and-Throwing)
- ...write a validation once and use it in many places? [Reusable Validations](Reusable-Validations)

**Extend**

- ...decide what happens to a violation? [Custom Strategies](Custom-Strategies)
- ...give my rules data from the call site? [Custom Element](Custom-Element)
- ...store the elements of a context in my own way? [Custom Context](Custom-Context)

## Reference

- [Built-in Rules](Built-in-Rules) — every rule, its default message and its violation

## How it works

- [ValidationScope](ValidationScope)
- [Violation](Violation)
- [ValidationContext](ValidationContext)
- [Element and Key](Element-and-Key)
- [PersistentValidationContext](PersistentValidationContext)
