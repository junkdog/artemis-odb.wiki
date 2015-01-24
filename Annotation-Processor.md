## Configuring the Annotation Processor

#### Maven 

Add the following to enable annotation processing in maven. This should be sufficient for most IDE:s.

```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb-processor</artifactId>
	<version>0.8.1</version>
	<scope>provided</scope>
</dependency>
```

#### Eclipse

Eclipse doesn't automatically pick up annotation processors from maven POM:s - they must be added manually. 

- Download the [annotation processor](http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-processor/0.8.1/artemis-odb-processor-0.8.1.jar).
- Optionally copy the jar to someplace convenient
- In the project containing components + entity factories
  - `Java compiler > Annotation Processing`, enable `Enable annotation processing`
  ![annotation processing](http://junkdog.github.io/images/artemis/anno-proc.png)
  - `Java compiler > Annotation Processing > Factory Path`, add the artemis processor jar
  ![annotation factory](http://junkdog.github.io/images/artemis/anno-proc2.png)