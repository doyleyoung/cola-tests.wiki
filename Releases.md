# Version 0.5.5

1. Dependency Injection for Test Composition - @ColaInjectable and @ColaInjected annotations were introduced to facilitate state sharing between composed tests. Test Composition is enabled when @DependsOn annotation is used.
1. Allow @DependsOn to run single test method - Refactored @DependsOn to map to single JUnit test class. All test methods are selected by default but desired list can be defined.
1. Introduce @Dependencies - Used to group more than one @DependsOn definition.
1. Step alias support - Scenario steps can now have multiple alias in a single definition.
1. Step composition - Added @PreSteps and @PostSteps annotations to allow for easy step composition.
1. Enhanced failure details - Improved reporting of failure details
1. Bug fixes - Immediately fail when feature file not found. Immediately fail when dependent test fails. 

# Version 0.5.0

1. Tag groups have been added. COLA Tests features and/or scenarios can be grouped together or simply marked for execution or exclusion.
1. Introduced @DependsOn annotation - allows for other JUnit tests to be executed before a COLA Tests feature scenario and/or steps.
1. Minor bug fixes

# Version 0.4.0

1. COLA Tests are now fully instrumented and can be enabled by setting the cola-tests jar as a Java agent
1. COLA Tests can now use JUnit Runners that require a specialized constructor
1. Introduced the @IdeEnabler annotation - default or settings for class and test method are no longer used
1. COLA compiler errors are now reported at run-time by means of an injected and failing test method

# Version 0.3.0

1. Named property injection using @Assigned
1. Maven plugin m2e lifecycle mapping embedded inside the plugin jar - **COLA m2e Connector for Eclipse is no longer required to be installed** - by Daniel Beland
1. Handle multiple compilation of the same test class - by Daniel Beland

# Version 0.2.0

1. @ignore tag
1. @skip tag
1. REST reporting capability
1. Regex group extraction using @Group - by Daniel Beland
1. AssertJ support - by Daniel Beland

# Version 0.1.0

1. Full Gherkin support
1. Regex steps
1. Maven plugin
1. Gradle plugin
1. IntelliJ IDEA plugin
1. Eclipse plugin
