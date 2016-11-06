- [run-time](#run-time)
    + [@AspectDescriptor](#-aspectdescriptor)
    + [@DelayedComponentRemoval](#-delayedcomponentremoval)
    + [@EntityId](#-entityid)
    + [@LinkPolicy](#-linkpolicy)
    + [@PrefabData](#-prefabdata)
    + [@SkipWire](#-skipwire)
    + [@Transient](#-transient)
    + [@UnstableApi](#-unstableapi)
    + [@Wire](#-wire)
- [compile-time](#compile-time)
    + [@PooledWeaver](#-pooledweaver)
    + [@PreserveProcessVisiblity](#-preserveprocessvisiblity)
    + [@Profile](#-profile)

## run-time

#### @AspectDescriptor
Injects aspect-related types. See [[Dependency Injection|@Wire]] for more info.

```java
@AspectDescriptor(
    all = {Scale.class, Tint.class},
    exclude = Velocity.class)
private EntityTransmuter transmuter;
```

#### @DelayedComponentRemoval
Ensuring removed components are retrievable until all SubscriptionListeners have been informed.

```java
@DelayedComponentRemoval
public class ProlongedLife extends Component {
    public float life;
}
```

Without `@DelayedComponentRemoval`, explicit component removal is instantaneous:

```java
world.getAspectSubscriptionManager()
    .get(Aspect.all(ProlongedLife.class))
    .addSubscriptionListener(new SubscriptionListener() {
        @Override
        public void inserted(IntBag entities) {}

        @Override
        public void removed(IntBag entities) {
            for (int i = 0, s = entities.size(); s > i; i++) {
                // without @DelayedComponentRemoval on ProlongedLife,
                // this may be null
                ProlongedLife pf = prolongedLifeMapper.get(entities.get(i));
                
            }
        }
    });
```

#### @EntityId
Marks an `int` or `IntBag` field as entity-referencing. [[Serialization]] and [[EntityLinkManager]] both use this annotation. `Entity` and `Bag<Entity>` naturally don't require it.

```java
@PooledWeaver
public class InheritScale extends Component {    
    @EntityId public int target = -1;
}
```

#### @LinkPolicy
Configures the method with which [[EntityLinkManager]] checks inter-entity relationships - on a per field basis.

```java
public class ChildRenderable extends PooledComponent {
    @EntityId @LinkPolicy(CHECK_SOURCE_AND_TARGETS)
    public IntBag children = new IntBag();
}
```

#### @PrefabData
Holds the path or identifier for [[prefabs | Prefabs]]. The value from this annotation is passed to the corresponding `PrefabReader`.

```java
@PrefabData("prefab/player.json")
public class PlayerPrefab extends Prefab {
    private ComponentMapper<Position> positionMapper;

    public PlayerPrefab(World world) {
        super(world, new LocalFileHandleResolver());
    }

    public SaveFileFormat createPlayer(float x, float y) {
        SaveFileFormat sfl = create();
        Entity player = sfl.get("player");

        positionMapper.get(player).xy.set(x, y);

        return sfl;
    }
}
```

#### @SkipWire
Disables dependency injection for the current class or field.

```java
@SkipWire
public class NoInjectSystem extends IteratingSystem {
```

#### @Transient
Marks component as un-serializable. Transient component types are not included in the serialized output.

```java
@Transient
public class Renderable extends Component {
    public Sprite sprite;
}
```

#### @UnstableApi
Marker annotation.

#### @Wire
Injecting objects registered with `WorldConfiguration#register`:

```java
@Wire(name = "ui.camera")
private OrthographicCamera camera;
```


Injecting fields inherited from parent classes:

```java
@Wire(injectInherited = true)
public final class LayerHud extends AnimatedHudWidget<VisTable> {
```

For more options, see [[@Wire]].


## compile-time
Annotations are processed by the maven or gradle plugin. Plugin setup is described in [[Bytecode weaving]]. All compile-time annotations work directly on class files. No source files are generated or modified.


#### @PooledWeaver
Rewrites the component into a pooled component. Pooled components are managed by the world instance.

```java
@PooledWeaver
public class Size extends Component {
    public float width = 10;
    public float height;
}
```

becomes:

```java
public class Size extends PooledComponent {
    public float width = 10;
    public float height;

    @Override
    protected void reset() {
        width = 10;
        height = 0;
    }
}
```

#### @PreserveProcessVisiblity
Preserves the access visibility of the annotated system's `process(e)` method. Necessary if an external class needs to invoke the method directly. 


#### @Profile
Profile system execution with custom profilers. Injects conditional profiler call at start of `begin()` and before any exit point in `end()`

```java
@Profile(enabled=true, using=SimpleProfiler.class)
public class ProfiledSystem extends IteratingSystem {
```


