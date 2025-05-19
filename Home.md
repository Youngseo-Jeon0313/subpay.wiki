# About Project
Subscription Payment Service

# Test Code Style Guide
## BehaviorSpec – Readable and Structured Test Scenarios
We use BehaviorSpec from Kotest to describe test cases in a behavior-driven style.
The goal is to make the test flow easy to understand, even for non-developers, using natural language-like DSL (Domain Specific Language).

Structure :
```kotlin
Given: Describes the initial context
When: Describes the action
Then: Describes the expected outcome
```

## KotlinFixture – Auto-generating Test Objects
We use the kotlinFixture library to simplify and standardize the creation of test objects.
It provides flexibility by generating randomized default values for fields that are not explicitly defined.

Example:
```kotlin
val user = UserFixture.generate(
    id = 1L,
    name = "Test User",
    email = "test@example.com"
)
```
Fields not specified are automatically filled with generated values.

Fixture Example:
```kotlin
object ProductFixture {
    val fixture = kotlinFixture()

    fun generate(...): Product = fixture<Product> {
        property(Product::id) { id ?: fixture<Long>() }
        ...
    }
}
```