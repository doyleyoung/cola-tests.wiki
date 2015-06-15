# Defining stories

Gherkin is the language used to define user stories. Gherkin is a Business Readable, Domain Specific Language created especially for behavior descriptions. It’s perfectly usable for business analysts and product owners. At the same time it’s a perfect fit for developers. Tools like COLA Tests such as Cucumber, jBehave and Behat use Gherkin to aid in making sure that the application keeps behaving as designed.

In COLA Tests user stories can be set by a variety of different ways.

###1. The **stories** field

By default, Gherkin features can be defined in your JUnit POJO in a field named **"stories"**.

#### Java
```java
...
    private final String stories =
        "Feature: Introduce addition\n"
            + "Scenario: Should add two numbers\n"
            + "Given 2\n"
            + "And 4\n"
            + "When added together\n"
            + "Then the result will be 6";
...
```
#### Kotin
```kotlin
...
    private val stories: String = """
        Feature: Introduce addition
           Scenario: Should add two numbers
           Given 2
           And 4
           When added together
           Then the result will be 6
   """
...
```

### The @Feature annotation

The @Feature annotation can be used to annotated gherkin features fields.

#### Java
```java
...
    @Feature
    private final String featureOne = ...

    @Feature
    private final String featureTwo = ...
```
#### Kotin
```kotlin
...
    @Feature
    private val featureOne: String = ...

    @Feature
    private val featureTwo: String = ...
...
```

## @Features

## Tags

### @ignore

### @skip

## Comments

### Reporting

# Creating test steps

## @Given

## @When

## @Then

# Projections

## @Projection

# Regex Steps

## @Group

# Named parameters

## @Assigned