## How to use weave faux structs with `@PackedWeaver`

Packed components offer a way to lay out components contiguously in memory. This oftentimes involves a lot of boilerplate and inconvenient obfuscation from too many getters/setters/mutator methods.

`@PackedWeaver` offers a simple way of achieving a more memory-friendly layout without introducing any of the boilerplate usually associated with these kind of optimizations.


#### Component requirements

- Only primitive types are permitted for fields. Objects aren't welcome.
- Zero-argument/default constructor.
- Must be added to entities with `Entity#createComponent(Class<Component>)`.

#### Begin weaving

Assuming `artemis-odb-maven-plugin` is properly configured, simply annotate
the component with `@PackedWeaver`:


```java
    @PackedWeaver
    public class ExampleComponent extends Component {
        public float x;
        public float y;

        public void set(Vec2f vec) {
            this.x,= vec.x;
            this.y = vec.y;
        }
    }
```

Direct field access is permitted - even encouraged. By not using getters/setters for
accessing component values, one can write `exampleComponent.x += 4` instead of 
`exampleComponent.setX(exampleComponent.getX() + 4)`.

During compilation, each class accessing woven components are rewritten to act on the
generated methods. Ergo, getters/setters are still invoked, it's just happening behind
the scenes.


#### Playing nice with IDE:s

Many IDE:s editors are tightly coupled with the compiler. Eclipse is happy to start
complaining once it notices that the fields have gone missing, but still thinks that
classes are trying to invoke those.

Add the following to the `pom.xml`:

```xml
    <properties>
        <artemis.ideFriendlyPacking>false</artemis.ideFriendlyPacking>
        <artemis.enableArtemisPlugin>true</artemis.enableArtemisPlugin>
    </properties>

    <profiles>
        <profile>
            <id>ide</id>
            <properties>
                <artemis.ideFriendlyPacking>true</artemis.ideFriendlyPacking>
            </properties>
        </profile>
    </profiles>

    <build>
        <plugins>
            <plugin>
                <groupId>net.onedaybeard.artemis</groupId>
                <artifactId>artemis-odb-maven-plugin</artifactId>
                <version>${project.version}</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>artemis</goal> <!-- weaving -->
                            <goal>matrix</goal> <!-- CDM report -->
                        </goals>
                        <configuration>
                            <ideFriendlyPacking>${artemis.ideFriendlyPacking}</ideFriendlyPacking>
                            <enableArtemisPlugin>${artemis.enabled}</enableArtemisPlugin>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```

Then configure the IDE to always run with the `ide` profile. In eclipse, it's under `project properties -> Maven -> Active Maven Profiles (comma separated)`.


#### Referencing several components of the same type at once

Each `ComponentMapper` has its own instance of the `PackedComponent` which it is acting on. This can be problematic when two simultaneous references are required inside the same scope. To overcome this either create a 2nd mapper of the same type or tuck away an extra instance of the component type with `ComponentMapper#get(entity, forceNewInstance)`


#### Internal representation reference

Reusing the example from the top of the page:

```java
    @PackedWeaver
    public class ExampleComponent extends Component {
        public float x;
        public float y;

        public void set(Vec2f vec) {
            this.x,= vec.x;
            this.y = vec.y;
        }
    }
```


The above class looks something like this after it's been compiled:

```java
    public class ExampleComponent extends PackedComponent {

        private int $stride;
        private static final int $_SIZE_OF = 8; // float + float = 8 bytes
        private static ByteBuffer $data = ByteBuffer.allocateDirect(128 * $_SIZE_OF);


        @Override
        protected PackedComponent forEntity(Entity e) {
            this.$stride = $_SIZE_OF * e.getId();
            if (($data.capacity() - $_SIZE_OF) <= $stride) $grow();
            return this;
        }

        @Override
        protected void reset() {
            $data.putFloat($stride + 0, 0);
            $data.putFloat($stride + 4, 0);
        }

        private static void $grow() {
            ByteBuffer newBuffer = ByteBuffer.allocateDirect($data.capacity() * 2);
            newBuffer.put($data);
            $data = newBuffer;
        }

        public float x() {
            return $data.getFloat($stride + 0);
        }

        public float y() {
            return $data.getFloat($stride + 4);
        }

        public void x(float value) {
            $data.putFloat($stride + 0, value);
        }

        public void y(float value) {
            $data.putFloat($stride + 4, value);
        }

        public void set(Vec2f vec) {
            $data.putFloat($stride + 0, v.x);
            $data.putFloat($stride + 4, v.y);
        }
    }
```

#### Resources

- Adam Martin's [Data Structures for Entity Systems: Contiguous memory](http://t-machine.org/index.php/2014/03/08/data-structures-for-entity-systems-contiguous-memory/).