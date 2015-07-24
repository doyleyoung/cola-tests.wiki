If you are not using Instrumentation, Maven or Gradle then COLA Tests allow users to compile tests from the command line through __colac__.

**colac** help:
```bash
$java -jar colac.jar --help
Usage: java -jar /path/to/cola-tests.jar [options]
  Options:
    -h, --help
      Print this guide
      Default: false
    -b, --ideBaseClass
      IDE base test class if required
    -m, --ideBaseClassTest
      IDE base test class method to be removed
  * -t, --target
      Base directory containing compiled java packages and classes (required)
    -v, --version
      Print out version information
      Default: false
```