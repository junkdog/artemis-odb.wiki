# Weaving

## Maven

### Basics

Optimization is automatically applied when running with the maven plugin.

```xml
<properties>
    <artemis.version>0.7.1</artemis.version>
</properties>

<plugin>
    <groupId>net.onedaybeard.artemis</groupId>
    <artifactId>artemis-odb-maven-plugin</artifactId>
    <version>${artemis.version}</version>
    <executions>
        <execution>
            <goals>
                <goal>artemis</goal>
            </goals>
            <configuration>
                <optimizeEntitySystems>true</optimizeEntitySystems>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Advanced

Make a profile to enable/disable system optimizations for debugging.

```xml
<properties>
    <artemis.version>0.7.1</artemis.version>
    <optimizeSystems>false</optimizeSystems>
</properties>

<profiles>
<profile>
    <id>fast</id>
    <properties>
        <optimizeSystems>true</optimizeSystems>
    </properties>
</profile>
</profiles>

<build>
<plugins>
    <plugin>
        <groupId>net.onedaybeard.artemis</groupId>
        <artifactId>artemis-odb-maven-plugin</artifactId>
        <version>${artemis.version}</version>
        <executions>
            <execution>
                <goals>
                    <goal>artemis</goal>
                </goals>
                <configuration>
                    <optimizeEntitySystems>${optimizeSystems}</optimizeEntitySystems>
                </configuration>
            </execution>
        </executions>
    </plugin>
</plugins>
</build>
```

## Gradle 
`1.7.1+`

### Basics

Gradle is a bit more involved. It operates in place on .class files, you will have to hook the `weave` task somewhere in your build process. See next chapter for a concrete example.

1. Add plugin dependency to your build script `classpath "net.onedaybeard.artemis:artemis-odb-gradle-plugin:0.7.1-SNAPSHOT"`.
2. Apply the plugin `apply plugin: "artemis"`
3. Specify classes folder with `Weave.classesDir`
4. Use `weave.dependsOn` to have it run somewhere after building.
5. (Optional) make your final build step depend on weave (lastTask.dependsOn weave).

```groovy
weave {
    classesDir = sourceSets.main.output.classesDir
    dependsOn build
    enableArtemisPlugin = true
    enablePooledWeaving = true
    ideFriendlyPacking = true
    optimizeEntitySystems = true
}
```

### LibGDX 1.3 project

Make weaving part of the `gradlew desktop:dist` target:

#### Alter /build.gradle

Add artemis-odb gradle plugin to buildscript dependencies.

```groovy
buildscript {
    dependencies {
        classpath "net.onedaybeard.artemis:artemis-odb-gradle-plugin:0.7.1-SNAPSHOT"
    }
}
```

#### Alter /desktop/build.gradle

Replace the 'dist' task in desktop. This will explode to a folder, weave everything in that folder, then create the jar.

```groovy
apply plugin: "artemis"
..
project.ext.weaveDir = new File("$buildDir/explodedForWeave")
..
```

```groovy
// Prepare folder with all dependencies exploded.
task explodeForWeave(type: Sync, dependsOn: classes) {
    into project.weaveDir
    from files(sourceSets.main.output.classesDir)
    from files(sourceSets.main.output.resourcesDir)
    from {configurations.compile.collect {zipTree(it)}}
    from files(project.assetsDir)
}

// Apply weaving on dependency folder.
weave {
    dependsOn explodeForWeave
    enableArtemisPlugin = true
    enablePooledWeaving = true
    ideFriendlyPacking = true
    optimizeEntitySystems = true
    classesDir = project.weaveDir
}

// package woven classes into jar.
task dist(type: Jar, dependsOn: weave) {
    from project.weaveDir
    manifest {
        attributes 'Main-Class': project.mainClassName
    }
}
```
