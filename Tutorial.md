# Tutorial

## Kotlin Spring Boot Example

For this tutorial will be adding business scenarios to the [Kotlin RESTful Web Service with Spring Tutorial ](http://kotlinlang.org/docs/tutorials/spring-boot-restful.html)

The sample project is available on [GitHub](https://github.com/bmsantos/cola-examples/tree/master/kotlin/kotlin-spring)

The only difference, and for a matter of personal preference, I'll be using Maven instead of Gradle for project setup.

File: [pom.xml](https://github.com/bmsantos/cola-examples/blob/master/kotlin/kotlin-spring/pom.xml)
```xml
...
    <groupId>com.github.bmsantos</groupId>
    <artifactId>kotlin-spring</artifactId>
    <version>0.3.0</version>

    <properties>
        <cola.version>0.3.0</cola.version>
        <kotlin.version>0.12.412</kotlin.version>
        <spring.boot>1.2.4.RELEASE</spring.boot>
    </properties>

    <dependencies>
...
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>1.7.2</version>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.11</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.github.bmsantos</groupId>
            <artifactId>cola-tests</artifactId>
            <version>${cola.version}</version>
            <scope>test</scope>
        </dependency>
...
    </dependencies>

    <build>
        <testResources>
            <testResource>
                <directory>src/test/resources</directory>
                <includes>
                    <include>**/*</include>
                </includes>
            </testResource>
            <!-- Keep Gherkin feature files close to test source files for easy access -->
            <testResource>
                <directory>src/test/java</directory>
                <includes>
                    <include>**/*.feature</include>
                </includes>
            </testResource>
        </testResources>
        <plugins>
...
            <plugin>
                <groupId>com.github.bmsantos</groupId>
                <artifactId>cola-maven-plugin</artifactId>
                <version>${cola.version}</version>
                <configuration>
                    <!-- Other configuration details available -->
                    <includes>
                        <include>**/*Test.class</include>
                    </includes>
                </configuration>
                <executions>
                    <execution>
                        <id>compile-cola-tests</id>
                        <phase>process-test-classes</phase>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>

```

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

###2. Create the COLA Test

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

    @Then("it will display Hello, World")
    public fun verifyGreeting() {
    }

    @Then("it will display Hello, Einstein")
    public fun verifyPersonalizedGreeting() {
    }
}
```

The first thing you'll notice is the **@Features** annotation used to specify the feature file created in step 1 and that will be used to execute the scenarios steps in their respective order.

Next, will notice the different steps annotations used to exercise the feature scenarios. These are the **@When** and **@Then** annotations.

In addition, notice that the test class inherits from [BaseColaTest](https://github.com/bmsantos/cola-examples/blob/master/kotlin/kotlin-spring/src/test/java/cola/ide/BaseColaTest.kt). This class includes a single JUnit @Test method that will not be executed. Its all reason to exist is to ***trick*** the IDE JUnit runner. Without it the IDE would not execute the class as a JUnit test. 

If you're not using an IDE to execute the tests, then you do not require this class. 

This class method, package and class name are the defaults used by COLA Tests. If you'd rather use a different package, class name and/or method name, then extra configuration is required for the build plugin (maven or gradle) as well as for the IDEA plugin.

