## Weaving off-heap faux structs with `@PackedWeaver`

*Note that the current implementation doesn't offer any noteworthy performance gains over
plain or pooled components - optimizing packed components is scheduled for a post 0.10.1 release.*


#### At a glance

`@PackedWeaver` achieves a more memory-friendly layout without introducing any of the boilerplate usually associated with these kind of optimizations.

- Structs, contiguously in memory.
- No extra code. Completely transparent.
- Android support

### Application

Even in current day hardware, fetching data from RAM is slow. By using packed components, preemptive caching becomes more efficient, which in theory improves Artemis performance.

### Using @PackedWeaver

#### Component requirements

- Only primitive types are permitted for fields. No Objects.
- Zero-argument/default constructor.
- Must be added to entities `Entity#createComponent(Class<Component>)`, Archetypes or via EntityFactory.
- Getters/Setters are allowed, but not required.

#### Your first packed component

Assuming `artemis-odb-maven-plugin` [[is properly configured|Weave-Automation]], simply annotate the component with `@PackedWeaver`:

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

#### ComponentMapper

For packed components each instance of `ComponentMapper#get` reuses a flyweight component. To reference more than one component of the same type at the same time create multiple component mappers.

Alternatively, tuck away an extra instance of the component type with `ComponentMapper#get(entity, forceNewInstance)`

#### Resources
- [[PackedWeaver Implementation Details]]
- Adam Martin's [Data Structures for Entity Systems: Contiguous memory](http://t-machine.org/index.php/2014/03/08/data-structures-for-entity-systems-contiguous-memory/).