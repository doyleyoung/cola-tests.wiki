# Defining stories

[Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin) is the language used to define user stories. Gherkin is a Business Readable, Domain Specific Language created especially for behavior descriptions. It’s perfectly usable for business analysts and product owners. At the same time it’s a perfect fit for developers. Tools like COLA Tests such as [Cucumber](https://cucumber.io/), [jBehave](http://jbehave.org/) and [Behat](http://docs.behat.org/en/v2.5/) use Gherkin to aid in making sure that the application keeps behaving as designed.

In COLA Tests user stories can be set in a few different ways.

###1. The **stories** field

By default, [Gherkin features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) can be defined in your JUnit POJO in a field named **"stories"**.

**Java**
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

**Java**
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

**Java**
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

**Java**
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

# Named parameters

Named parameters can be captured from the scenario steps and injected into the handling method using the **@Assigned** annotation. This is particularly useful in cases where the same handling step method can be reused in different scenarios.

For example, in the following scenario the methods can be injected with the respective numbers used in the scenario.

```gherkin
Scenario Outline: Should calculate leftover cucumbers
Given there are 50 cucumbers
When I eat 20 cucumbers
Then I should have 30 cucumbers
```

And the COLA Test step handlers methods could look something like:

**Java**
```java
...
    @Given("there are <start> cucumbers")
    public void given(@Assigned("start") final String start) {
        ...
    }

    @When("I eat <eaten> cucumbers")
    public void when(@Assigned("eaten") final Integer eaten) {
        ...
    }

    @Then("I should have <left> cucumbers")
    public void then(@Assigned("left") final Long left) {
        ...
    }
...
```

# Regular expressions

###1. Step matching

COLA Tests step annotations can include regular expressions in order to match against one or more scenario steps.

For example, the following steps:

```gherkin
...
Given a beer
And a pop
...
```

Could both be handled by the same method by means of a matching regular expression:

**Java**
```java
...
    @Given("a (beer|pop)")
    public void givenADrink() {
        ...
    }
...
```

###2. Group extraction

Regular expressions groups can also be extracted from the scenario steps and injected in the handling method by means of the **@Group** annotation.

In the following scenario step:
```gherkin
...
Given 50 beers per 5 developers
...
```

The values could be extracted and injected in the handling step method:

**Java**
```java
...
    @Given("(\\d+) beers per (\\d+) developers")
    public void given(@Group(1) final Integer beers, @Group(2) final Integer developers) {
        ...
    }
...
```

# Projections

Projections are COLA Tests way of handling [Gherkin Scenario Outlines](https://github.com/cucumber/cucumber/wiki/Scenario-Outlines) examples. Example data can be injected in COLA Test annotated step methods by means of the **@Projection** annotation.

For example, the following scenario outline:
```gherkin
Scenario Outline: Should parse examples
Given there are <start> cucumbers
When I eat <eat> cucumbers
Then I should have <left> cucumbers
        
Examples:
 | start | eat | left |
 | 12    | 5   | 7    |
 | 20    | 5   | 15   |
```

Could be handled by the following COLA Test step handling methods:

**Java**
```java
...
    @Given("there are <start> cucumbers")
    public void given(@Projection("start") final String start) {
        ...
    }

    @When("I eat <eat> cucumbers")
    public void when(@Projection("eat") final Integer eat) {
        ...
    }

    @Then("I should have <left> cucumbers")
    public void then(@Projection("left") final Long left) {
        ...
    }
...
```

# Tags

#### @ignore

#### @skip

###5. Comments

###6. Reporting