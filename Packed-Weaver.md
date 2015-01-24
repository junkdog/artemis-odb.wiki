## Weaving off-heap faux structs with `@PackedWeaver`

Packed components offer a way to lay out components contiguously in memory. This oftentimes involves a lot of boilerplate and inconvenient obfuscation from too many getters/setters/mutator methods.

`@PackedWeaver` offers a simple way of achieving a more memory-friendly layout without introducing any of the boilerplate usually associated with these kind of optimizations.

### When to use this

Even in current day hardware, fetching data from RAM is slow. By using packed components, preemptive caching becomes more efficient, which in theory improves Artemis performance.

see [[Getting started with weaving|Weave-Automation]].

#### At a glance
- Structs for Artemis.
- Completely transparent. No extra code required.
- Works with android too.

#### Component requirements

- Only primitive types are permitted for fields. Objects aren't welcome.
- Zero-argument/default constructor.
- Must be added to entities with `Entity#createComponent(Class<Component>)`.

#### Begin weaving

Assuming `artemis-odb-maven-plugin` is properly configured, simply annotate
the component with `@PackedWeaver`:


```java
@PackedWeaver
public class PackedWeaverReference extends Component {
    public float x;
    public float y;

    public void set(Vec2f vec) {
        this.x = vec.x;
        this.y = vec.y;
    }
}
```

Direct field access is permitted - even encouraged. By not using getters/setters for
accessing component values, one can write `exampleComponent.x += 4` instead of 
`exampleComponent.setX(exampleComponent.getX() + 4)`.

During compilation (post-compile), each class accessing woven components are rewritten to act on the
generated methods. Ergo, getters/setters are still invoked, it's just happening behind
the scenes.


#### Playing nice with IDE:s

Most IDE editors are tightly coupled with the compiler. Eclipse tends to bail out 
once it notices that fields have gone missing, but still thinks that
classes are trying to invoke those.

At the moment, it is recommended to only perform weaving when building the full project
(ie, building from CLI or similar). Add the following to the `pom.xml`:

```xml
<properties>
    <artemis.enableArtemisPlugin>true</artemis.enableArtemisPlugin>
</properties>

<profiles>
    <profile>
        <id>ide</id>
        <properties>
            <artemis.enableArtemisPlugin>false</artemis.enableArtemisPlugin>
        </properties>
    </profile>
</profiles>

<build>
    <plugins>
        <plugin>
            <groupId>net.onedaybeard.artemis</groupId>
            <artifactId>artemis-odb-maven-plugin</artifactId>
            <version>0.6.0</version>
            <executions>
                <execution>
                    <goals>
                        <goal>artemis</goal> <!-- weaving -->
                        <goal>matrix</goal> <!-- CDM report -->
                    </goals>
                    <configuration>
                        <enableArtemisPlugin>${artemis.enablePlugin}</enableArtemisPlugin>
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
public class PackedWeaverReference extends Component {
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
// based on artemis-odb-0.6.6-SNAPSHOT
// previous versions didn't play nice with multiple simultaneous worlds.
public class PackedWeaverReference extends PackedComponent implements DisposedWithWorld {

    private int $stride;
    private static final int $_SIZE_OF = 8;
    private static Map<World, Bag<PackedWeaverReference>> $store = new IdentityHashMap<World, Bag<PackedWeaverReference>>();
    private ByteBuffer $data = null;
    private World $world;
    
    public PackedWeaverReference(World world) {
        this.$world = world;
        Bag<PackedWeaverReference> instances = $store.get(world);
        if (instances != null) {
            $data = instances.get(0).$data;
        } else {
            $data = ByteBuffer.allocateDirect(128 * $_SIZE_OF);
            
            instances = new Bag<PackedWeaverReference>();
            $store.put(world, instances);
        }
        
        instances.add(this);
    }

    @Override
    protected void forEntity(Entity e) {
        this.$stride = $_SIZE_OF * e.getId();
    }

    @Override
    protected void reset() {
        $data.putFloat($stride + 0, 0);
        $data.putFloat($stride + 4, 0);
    }
    
    @Override
    protected void ensureCapacity(int id) {
        int requested = (1 + id) * $_SIZE_OF;
        if ($data.capacity() < requested)
            $grow(2 * Math.max($data.capacity(), requested));
    }
    
    private void $grow(int capacity) {
        ByteBuffer newBuffer = ByteBuffer.allocateDirect(capacity);
        for (int i = 0, s = $data.capacity(); s > i; i++)
            newBuffer.put(i, $data.get(i));
        
        for (PackedWeaverReference ref : $store.get($world))
            ref.$data = newBuffer;
    }
    
    @Override
    public void free(World world) {
        $store.remove(world);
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
    
    public void set(Vec2f v) {
        $data.putFloat($stride + 0, v.x());
        $data.putFloat($stride + 4, v.y);
    }
}
```

#### Performance

*Take the results with a grain of salt. There are no guarantees that the benchmark is correct,
but hopefully. If you know your way around benchmarking, feel free to take a look at the code.*

All benchmarks run `World#process` - at every 100th iteration an entity is deleted and then
recreated. All benchmarks have an additional system updating a single component per entity,
except *baseline* - which only iterates all entities without actually reading/updating the
component.

*plain*, *pooled* and *packed* work with normal `com.artemis.Component',
`com.artemis.PooledComponent' and 'com.artemis.PackedComponent' respectively.

```
# VM invoker: /home/junkdog/opt/apps/jdk1.7.0_55/jre/bin/java

Benchmark 
c.a.ComponentTypeBenchmark.baseline_world     avgt        15       10.821        0.138    us/op
c.a.ComponentTypeBenchmark.packed_world       avgt        15       35.276        0.533    us/op
c.a.ComponentTypeBenchmark.plain_world        avgt        15       30.739        0.195    us/op
c.a.ComponentTypeBenchmark.pooled_world       avgt        15       28.426        0.043    us/op
```

**Reflecting on the results:**

- The struct-like approach yields the worst performance; supposedly, due to the overhead from method calls vs direct field access.
- ~~EntitySystems don't internally impose any ordering on its entities - processing entities in ascending `entityId` order would reduce cache misses. [#87](../../issues/87)~~ Fixed, improved performance throughout.
- ByteBuffer - injected by `@PackedWeaver` - performs boundary checks when invoking `get` and `put` methods. Weaving with `sun.misc.Unsafe` should perform better. Support for choosing between `java.nio.ByteBuffer` and `sun.misc.Unsafe` is planned for a post-0.6.0 release: [#86](../../issues/86)
- `@PooledComponent` is likely to perform much worse in the real world. Be wary.

To manually run the benchmarks - from artemis' root folder:

```
mvn clean install
java -jar artemis-benchmark/target/microbenchmarks.jar -t 1 -f 5
```

To get less noisy results, consider:

- Rebooting the computer
- Stop any non-vital background processes
- Disable all network adapters.


#### Resources

- Adam Martin's [Data Structures for Entity Systems: Contiguous memory](http://t-machine.org/index.php/2014/03/08/data-structures-for-entity-systems-contiguous-memory/).