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
