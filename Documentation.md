# Defining stories

Gherkin is the language used to define user stories. Gherkin is a Business Readable, Domain Specific Language created especially for behavior descriptions. It’s perfectly usable for business analysts and product owners. At the same time it’s a perfect fit for developers. Tools like COLA Tests such as [Cucumber](https://cucumber.io/), [jBehave](http://jbehave.org/) and [Behat](http://docs.behat.org/en/v2.5/) use Gherkin to aid in making sure that the application keeps behaving as designed.

In COLA Tests user stories can be set in a few different ways.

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

###2. The @Feature annotation

The @Feature annotation can be used to annotated gherkin features fields.

#### Java
```java
...
    @Feature
    private final String featureOne = ...

    @Feature
    private final String featureTwo = ...
...
```

###3. The @Features annotation

The @Features annotation is used to decorate JUnit POJO classes with the name of the file or files where the Gherkin have been specified.

```java
@Features({ "feature-one", "feature-two" })
public class FeaturesTest {
...
}
```

Feature files can have an extension of ```.feature```, ```.stories```, ```.story``` or ```.gherkin``` and must be placed in the same package as the COLA Test JUnit class handling it.

# Creating test steps

Test steps are mapped to Java methods by means of the **@Given**, **@When** and **@Then** annotations.

Here's a full scenario example containing the possible keywords:

```gherkin
Scenario: Should verify something
Given a initial state
And another initial state
When something happens
Then verify result
And verify another result
But verify yet another result
```

And when converted to a COLA Test could look something like this:

```java
@Given("a initial state")
public void givenAInitialState() {
...
}

@Given("another initial state")
public void givenAnotherInitialState() {
...
}

@When("something happens")
public void whenSomethingHappens() {
...
}

@Then("verify result")
public void thenVerifyResult() {
...
}

@Then("verify another result")
public void thenVerifyAnotherResult() {
...
}

@Then("verify yet another result")
public void thenVerifyYetAnotherResult() {
...
}
```

Notice that all ```And``` are converted to their previous step keyword when converted to a method. If placed after a ```Given``` step, it will use the **@Given** annotation. If placed after a ```Then``` step, it will use the **@Then** annotation. All ```But``` steps have to use the **@Then** keyword.

# Tags

#### @ignore

#### @skip

###5. Comments

###6. Reporting

# Projections

## @Projection

# Regex Steps

## @Group

# Named parameters

## @Assigned