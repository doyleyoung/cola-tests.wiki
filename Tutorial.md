# Tutorial

## Kotlin Spring Boot Example

For this tutorial will be adding business scenarios to the [Kotlin RESTful Web Service with Spring Tutorial ](http://kotlinlang.org/docs/tutorials/spring-boot-restful.html)

The sample project is available on [GitHub](https://github.com/bmsantos/cola-examples/tree/master/kotlin/kotlin-spring)

The only difference, and for a matter of personal preference, I'll be using Maven instead of Gradle for project setup.

###1. Create the business features

Features are business goals normally defined by the customer. Gherkin based frameworks are mainly used to validate the predefined business features and customer reported bugs. In other words, even though these frameworks can be used to validate the normal unit test, it's main use is to ensure that customer requirements are satisfied.

With this in mind, the first step is then to find out the business features of the application. If you're used to Spring you will quickly notice that there is only one Controller (the GreetingController) with a single REST endpoint at "/greeting". The handling method accepts a name parameter and returns a hello greeting with this name or, if not present in the request, it will default to "hello world".

With this information it is then possible to imagine what the business feature might have looked like:

File: [greeting-controller.feature](https://github.com/bmsantos/cola-examples/blob/master/kotlin/kotlin-spring/src/test/java/com/github/bmsantos/kotlin/boot/controller/greeting-controller.feature)
```gherkin
Feature: Greet visitors
As a company, we want to greet visitors in order to increase customer satisfaction.

Scenario: Should have default greeting
When a greeting request is submitted
Then it will display Hello, World

Scenario: Should personalize greeting
When a personalized greeting request is submitted
Then it will display Hello, Einstein
```

###2. Create the COLA Tests

Because we are doing BDD/TDD, the tests will be created before the application itself. So, lets start by defining the test class and methods.

File: [GreetingControllerTest.kt](https://github.com/bmsantos/cola-examples/blob/master/kotlin/kotlin-spring/src/test/java/com/github/bmsantos/kotlin/boot/controller/GreetingControllerTest.kt)
```kotlin
@Features("greeting-controller")
public class GreetingControllerTest : BaseColaTest() {

    @When("a greeting request is submitted")
    public fun submitGreeting() {
    }

    @When("a personalized greeting request is submitted")
    public fun submitPersonalizedGreeting() {
    }

    @Then("it will display <greeting>")
    public fun verifyGreeting(@Assigned("greeting") greeting:String) {
    }
}
```