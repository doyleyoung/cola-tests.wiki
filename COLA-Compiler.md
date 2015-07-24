If you are not using Instrumentation, Maven or Gradle then COLA Tests allow users to compile tests from the command line through __colac__.

The COLA Tests command line compiler is available as an executable über-jar.

Download: colac [latest](https://raw.githubusercontent.com/bmsantos/cola-maven-plugin/master/cola-tests-compiler/latest/colac.jar)

First check the cola-tests version:

```
$java -jar colac.jar --version
cola-tests-compiler 0.4.0
```

Then download the respective cola-tests version from Maven Central Repository and add it to your tests class path.

Add respective cola-tests library and its dependencies to the JUnit test classpath.

Dependencies:

1. asm-5.0.3.jar
1. cola-tests.jar (must be same version as colac)
1. gherkin-2.12.2.jar
1. jcommander-1.35.jar
1. plexus-build-api-0.0.7.jar
1. plexus-utils-1.5.8.jar
1. slf4j-api-1.7.2.jar
1. log4j-1.2.17.jar (optional)
1. slf4j-log4j12-1.7.5.jar (optional)

**colac** help:
```
$java -jar colac.jar --help
Usage: java -jar /path/to/cola-tests.jar [options]
  Options:
    -h, --help
      Print this guide
      Default: false
  * -t, --target
      Base directory containing compiled java packages and classes (required)
    -v, --version
      Print out version information
      Default: false
```