# About Project
Subscription Payment Service

# Service Endpoints

Purpose | Address
-- | --
Airflow UI | http://localhost:8082
Flower (모니터링) | http://localhost:5556
Spring API | http://localhost:8080
MySQL 연결 | port: 3309, user: root, password: subpay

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