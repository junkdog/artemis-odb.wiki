## Configuring the Annotation Processor

#### Maven 
`+gwt, +desktop, +android`

Add the following to enable annotation processing in maven. This should be sufficient for most IDE:s.

```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb-processor</artifactId>
	<version>0.9.0</version>
	<scope>provided</scope>
</dependency>
```

#### Gradle 
`+gwt, +desktop`

Add to your build script dependencies:

```groovy
buildscript {
    dependencies {
        // introduces support for provided scope.
        classpath 'com.netflix.nebula:gradle-extra-configurations-plugin:1.12.+'
    }
}
```

Add to your project dependencies:

```groovy
project(":core") {
    apply plugin: 'provided-base'

    dependencies {
        provided "net.onedaybeard.artemis:artemis-odb-processor:0.9.0"
    }
}
```

see https://github.com/DaanVanYperen/libgdx-artemis-quickstart for a running example.

For android, see http://stackoverflow.com/questions/25649442/how-do-i-use-custom-java-annotation-processor-in-gradle

#### Eclipse

Eclipse doesn't automatically pick up annotation processors from maven POM:s - they must be added manually. 

- Download the [annotation processor](http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-processor/0.9.0/artemis-odb-processor-0.9.0.jar).
- Optionally copy the jar to someplace convenient
- In the project containing components + entity factories
  - `Java compiler > Annotation Processing`, enable `Enable annotation processing`
  ![annotation processing](http://junkdog.github.io/images/artemis/anno-proc.png)
  - `Java compiler > Annotation Processing > Factory Path`, add the artemis processor jar
  ![annotation factory](http://junkdog.github.io/images/artemis/anno-proc2.png)

#### IntellIJ IDEA 14

Make sure the annotation processors are on your classpath.

- `File` > `Settings` (CTRL-ALT-S)
- `Build Execution, Development` -> `Compiler` -> `Annotation Processors`
- Check `Enable Annotation Processing`

At least required when using Gradle in combination with IntellIJ.
