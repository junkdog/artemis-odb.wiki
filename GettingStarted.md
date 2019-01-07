## Getting started

- We recommend new projects to use JDK 8 for now because of a libGDX issue [#539](https://github.com/junkdog/artemis-odb/issues/539).

### Direct Download

Jars can be downloaded manually from the maven repository:
 - **Main library:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb/2.2.0/
 - **Command-line tool [cli]:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-cli/2.2.0/

### Maven

```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb</artifactId>
	<version>2.2.0</version>
</dependency>
```

See [[weave automation with maven|Weave-Automation]] and [[annotation processing|Annotation-Processor]] `1.4.0 only` to enable optional advanced features!


### Gradle

Add to your core module:
```groovy
  dependencies {
        // Support for artemis-odb
        compile "net.onedaybeard.artemis:artemis-odb:2.2.0"
    }
```

See [[weave automation with gradle|Weave-Automation]] and [[annotation processing|Annotation-Processor]] `1.4.0 only` to enable optional advanced features!

### GWT

Check the [[GWT]] page.