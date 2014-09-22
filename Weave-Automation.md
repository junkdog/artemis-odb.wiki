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