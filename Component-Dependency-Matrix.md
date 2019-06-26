## What it does
Generates an html report describing the relationship between systems, managers and components.

Currently not compatible with the Fluid Entity API.

## Example
[![Shaman's Weirding Game: Component Dependency Matrix](https://raw.githubusercontent.com/wiki/junkdog/artemis-odb/images/cdm.png)](http://junkdog.github.io/matrix.html)

## Usage

### As a maven plugin
```xml
<build>
    <plugins>
        <plugin>
            <groupId>net.onedaybeard.artemis</groupId>
            <artifactId>artemis-odb-maven-plugin</artifactId>
            <version>${artemis.odb.version}</version>
            <executions>
                <execution>
                    <goals>
                        <goal>matrix</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### From the command line

```
$ java -jar artemis-odb-cli-0.8.0.jar matrix \
    -l "Naturally Selected 2D" \
    -c ~/opt/dev/git/naturally-selected-2d/core/build/classes/ \
    -o ~/opt/dev/git/junkdog.github.io/matrix-ns2d.html 

```

 [ns2d]: http://junkdog.github.io/matrix-ns2d.html

