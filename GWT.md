## Incorporating Artemis into my gwt project

There are several quickstart examples available:
* LibGDX/gradle: https://github.com/DaanVanYperen/libgdx-artemis-quickstart
* PlayN/maven: https://github.com/DaanVanYperen/playn-artemis-quickstart

See below for a rough outline of the steps required, refer to the playn quickstart example commits for a step by step guide.

See [[@Wire]] if you are having issues with reflection and artemis.

#### Alter Mygame.gwt.xml
* ```<inherits name='com.artemis.backends.artemis_backends_gwt' />```
* add ```<extend-configuration-property name="artemis.reflect.include" value="my.game.components" />``` for each package with components and systems (needed for ```@Wire```)

#### Alter pom.xml
* Add artemis pom dependencies + source.
* Add gwt pom dependency identical to Artemis (currently 2.6.0)
* Tweak maven plugin to get the artemis-odb reflection helper to work:

```xml
    <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>gwt-maven-plugin</artifactId>
        <version>2.6.0</version>
        <configuration>
            <enableClosureCompiler>true</enableClosureCompiler>
            <disableClassMetadata>false</disableClassMetadata>
            <disableCastChecking>true</disableCastChecking>
        </configuration>
    </plugin>
```