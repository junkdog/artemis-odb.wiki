**TODO:** flesh out.

## Troubleshooting
### Artemis classes not found.
- The *matrix* goal of the *artemis-odb-maven-plugin* require that the project's classes are available to the plugin. This is accomplished by adding the project as a dependency to the plugin.
  Also make sure that `basePackage` matches the root package of the project.

**pom.xml**
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>net.onedaybeard.artemis</groupId>
                <artifactId>artemis-odb-maven-plugin</artifactId>
                <version>${artemis.odb.version}</version>
                <!-- Forward the current project classpath to the plugin -->
                <dependencies>
                    <dependency>
                        <groupId>${project.groupId}</groupId>
                        <artifactId>${project.artifactId}</artifactId>
                        <version>${project.version}</version>
                    </dependency>                
                </dependencies>
                <executions>
                    <execution>
                        <goals>
                            <goal>artemis</goal>
                            <goal>matrix</goal>
                        </goals>
                        <configuration>
                            <ideFriendlyPacking>${artemis.ideFriendlyPacking}</ideFriendlyPacking>
                            <enableArtemisPlugin>${artemis.enabled}</enableArtemisPlugin>
                            <!-- basePackage should match the root package of the game -->
                            <basePackage>com.github.junkdog.shamans</basePackage>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

```