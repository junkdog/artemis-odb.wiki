## How does it work?

1. You split your components and systems in different build modules
2. You add the odb fluid plugin to your system build process.
3. The plugin collects all components on your classpath and generates a fluid interface for them. _(The plugin parses classes, NOT source code)_
4. You add `SuperMapper` as the first system to your world (or before the first system using `E(entityId).`.
5. Done! You can now [[start using `E(id).` within your systems|Fluid Entity Using E]].

## Maven installation

**Notice: since this uses an unreleased version of artemis, install it into your local repo first! `mvn clean:install`**

We recommend making a multi-module maven project and not fighting the Maven conventions.

1. packaging your components in one artifact, example: `my-components`
1. package your game in another artefact, example: `my-systems`
1. Add `my-components` as a dependency to `my-systems`
1. Add the following odb fluid plugin to `my-systems`:
```
 <build>
        <plugins>
            <plugin>
                <groupId>net.onedaybeard.artemis</groupId>
                <artifactId>artemis-fluid-maven-plugin</artifactId>
                <version>2.1.0-SNAPSHOT</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals><goal>generate</goal></goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```
1. Run 'mvn clean:compile'. If it worked you should find generated source in `target/generated-sources/fluid/`.

See https://github.com/DaanVanYperen/odb-fluid-maven-quickstart for a working example.

## Gradle installation



## I'm not using Gradle or Maven

Only Gradle and Maven are supported at this time. You can try writing a plugin, which is beyond the scope of the wiki.