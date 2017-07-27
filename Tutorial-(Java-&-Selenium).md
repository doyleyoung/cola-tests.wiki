## Selenium example

Selenium is a great tool that facilitates test automation for web based applications. This example will set up a simple COLA Tests based Selenium test. The test itself is a simple Google Search for some excellent wines, but feel free to adapt it to your favorite beverages.

This tutorial uses Maven for project setup, but you are more than welcome to try it using [Gradle](https://github.com/bmsantos/cola-tests/wiki/COLA-Gradle-Plugin).

The sample project setup is available on [GitHub](https://github.com/bmsantos/cola-examples/tree/master/java/selenium)

File: [pom.xml](https://github.com/bmsantos/cola-examples/blob/master/java/selenium/pom.xml)

```xml
...
    <properties>
        <cola.version>0.4.0</cola.version>
        <cola.agent>${settings.localRepository}/com/github/bmsantos/cola-tests/${cola.version}/cola-tests-${cola.version}.jar</cola.agent>
    </properties>

    <dependencies>
...
        <dependency>
            <groupId>com.github.bmsantos</groupId>
            <artifactId>cola-tests</artifactId>
            <version>${cola.version}</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>2.47.1</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>
...
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.18.1</version>
                <configuration>
                    <argLine>-javaagent:${cola.agent}</argLine>
                </configuration>
            </plugin>
        </plugins>
    </build>
...
</project>

```
> Note: The above works just great in IDEA but, if you are using Eclipse and intend to run the tests from the IDE (and who would ever do such thing, right?) then it is just simpler if you use the [COLA Maven Plugin](https://github.com/bmsantos/cola-tests/wiki/COLA-Maven-Plugin) instead of [COLA Instrumentation](https://github.com/bmsantos/cola-tests/wiki/COLA-Instrumentation). Eclipse support for instrumentation is pretty ugly to setup.

The pom imports (among others) the cola-tests and selenium dependencies and sets the cola-tests javaagent to be used in maven-surefire-plugin.

### 1. Create the business feature

Features are business goals normally defined by the customer. They are great for acceptance testing. Gherkin based frameworks, such as COLA Tests and Cucumber are mainly used to validate the predefined business features and customer reported bugs. In other words, even though these frameworks can be used to validate the normal unit test, its main use is to test and ensure that customer requirements are satisfied.

So, the first step is then to find out the business features of this simple application using plain English.

File: [goole-wine-search.feature](https://github.com/bmsantos/cola-examples/blob/master/java/selenium/src/test/java/com/github/bmsantos/selenium/google-wine-search.feature)

```gherkin
Feature: Find beverages

  Scenario Outline: Should find beverages
    Given a <beverage>
    When a google search is performed
    Then the <beverage> wikipedia entry will be present

  Examples:
    | beverage            |
    | Vinho Verde         |
    | Port wine           |
    | Albariño            |
    | Cava (Spanish_wine) |
```

The above feature makes use of a single __Scenario Outline__. A Feature can include one or more Scenario or Scenario Outline. The Senario Outline differ from the normal Scenario because they are composed by examples. Each entry in the Examples table will be a new test __projection__.

In this case we will end up with 4 projections, one test for each beverage entry.

### 2. Create the COLA Test

Let's start by implement the base structure for the test.

```java
Features("google-wine-search")
public class GoogleWineSearchTest {

    @Given("a <beverage>")
    public void chooseBeverage(@Projection("beverage") final String beverage) {
    }

    @When("a google search is performed")
    public void performGoogleSearch() {
    }

    @Then("the <beverage> wikipedia entry will be present")
    public void verifyBeverageIsPresentInWikipedia(@Projection("beverage") final String beverage) {
        fail("Failed!");
    }
}
```

If you run the test from command line using:

```bash
mvn clean test
```

Your test should now execute and fail. But you will not be able to execute the test from the IDE. This is because JUnit IDE plugins require a __@Test__ to be defined in the source. So, let's add one:

File: [BaseColaTest](https://github.com/bmsantos/cola-examples/blob/master/java/selenium/src/test/java/com/github/bmsantos/selenium/BaseColaTest.java)

```java
public abstract class BaseColaTest {
    @IdeEnabler
    @Test
    public void thisTestWillNotExecute() {
        fail("This test failed because it is not supposed to be executed!");
    }
}
```

And apply it in the test class:

```java
@Features("google-wine-search")
public class GoogleWineSearchTest extends BaseColaTest {
...
```

And you should now be able to execute the test from your IDE as a normal JUnit test.
Notice the __@IdeEnabler__ annotation. Any method annotated with this annotation will be removed and not executed. It is used to trick the IDE JUnit test runner into believe that there are tests methods to be executed.

### 3. Adding the Selenium driver

Great! We've implemented the COLA Tests mapping. Now we need to introduce the Selenium driver. I've opted to place all Selenium driver functionality in the BaseColaTest class. Overall this gives a much cleaner test code but, if ever desired, it also allows to easily move to a [Page Object](http://martinfowler.com/bliki/PageObject.html) structure. Once you're done with this tutorial, try to rewrite it using Page Objects.

File: [BaseColaTest](https://github.com/bmsantos/cola-examples/blob/master/java/selenium/src/test/java/com/github/bmsantos/selenium/BaseColaTest.java)

```java
public abstract class BaseColaTest {

    public static String baseUrl = "http://google.com";
    private static WebDriver driver;

    public BaseColaTest() {
        if (driver == null) {
            createDriver();
        }
    }

    @AfterClass
    public static void quitDriver() {
        if (driver != null) {
            driver.quit();
            driver = null;
        }
    }

    public WebDriver getDriver() {
        return driver;
    }

    private void createDriver() {
        driver = new FirefoxDriver();
        driver.manage().timeouts().implicitlyWait(10, SECONDS);
    }

    @IdeEnabler
    @Test
    public void thisTestWillNotExecute() {
        fail("This test failed because it is not supposed to be executed!");
    }
}
```

As you might have noticed, for this example, we are using the Firefox Selenium driver. Feel free to try others, but you might need to install a browser specific driver. Or, if you prefer, you might want to have a go with [PhantomJS](http://phantomjs.org/) for a headless browser setup.


### 4. Test implementation

The test strategy is really simple:

```gherkin
    Given a <beverage>
      # Store the desired beverage
```

```gherkin
    When a google search is performed 
      # Open Google page
      # Introduce the beverage search string in the input field
      # Submit the search form
```

```gherkin
    Then the <beverage> wikipedia entry will be present
      # Verify that the wikipedia entry is present as a page result
```

When implemented we might have something similar to the following:

```java
@Features("google-wine-search")
public class GoogleWineSearchTest extends BaseColaTest {

    public static final String ENTRY_PREFIX = "//cite[normalize-space(.) = 'https://en.wikipedia.org/wiki/";
    public static final String SEARCH_ELEMENT = "//input[@title='Search']";

    private String beverage;

    @Before
    public void setUp() {
        getDriver().get(baseUrl);
    }

    @Given("a <beverage>")
    public void chooseBeverage(@Projection("beverage") final String beverage) {
        this.beverage = beverage;
    }

    @When("a google search is performed")
    public void performGoogleSearch() {
        getDriver().get(baseUrl);
        final WebElement input = getDriver().findElement(xpath(SEARCH_ELEMENT));
        input.sendKeys(beverage + RETURN);
    }

    @Then("the <beverage> wikipedia entry will be present")
    public void verifyBeverageIsPresentInWikipedia(@Projection("beverage") final String beverage) {
        final WebElement wikipediaEntry = getDriver().findElement(
          xpath(ENTRY_PREFIX + beverage.replace(" ", "_") + "']"));

        assertThat(wikipediaEntry).isNotNull();
    }
}
```

That's it!

COLA Tests are easy! :smiley: