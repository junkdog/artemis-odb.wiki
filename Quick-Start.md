## Quick start

You can download a hello world project template from https://github.com/DaanVanYperen/artemis-odb-examples

Alternatively, check out the open source games in [[Game-Gallery]].

For developing we suggest:
- [IntellIJ IDEA](https://www.jetbrains.com/idea/) or Eclipse
- JDK 8 (see [#539](https://github.com/junkdog/artemis-odb/issues/539) why not JDK 9+)
- Join the #ecs channel @ [libGDX discord community](https://libgdx.badlogicgames.com/community.html)! 

### Gradle

Add the following dependency to your game:
```groovy
  dependencies {
        // Support for artemis-odb
        compile "net.onedaybeard.artemis:artemis-odb:2.2.0"
    }
```

For (optional) advanced features see [[weave automation with gradle|Weave-Automation]] and [[annotation processing|Annotation-Processor]]

### Maven

```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb</artifactId>
	<version>2.2.0</version>
</dependency>
```

For (optional) advanced features see [[weave automation with maven|Weave-Automation]] and [[annotation processing|Annotation-Processor]]

### Direct Download

If you do not use maven or gradle, artemis-odb can be downloaded manually from the maven repository:
 - **Main library:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb/2.2.0/
 - **Command-line tool [cli]:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-cli/2.2.0/