## Advanced API for managed entities

[per-field listeners](https://github.com/junkdog/artemis-odb/blob/master/artemis/src/main/java/com/artemis/link/LinkListener.java) can supplement the system with additional logic.

## Remove component with dangling reference completely

```java
// register the LinkAdapter - LinkAdapter provides stubs for the LinkListener
world.getSystem(EntityLinkManager.class).register(InheritScale.class, new LinkAdapter() {
    // LinkListeners are subject to dependency injection upon registration
    private ComponentMapper<InheritScale> mapper;

    @Override
    public void onTargetDead(int sourceId, int deadTargetId) {
        // target is dead - better remove the component
        mapper.remove(sourceId);
    }
});
```

```java
world.delete(targetId); // targetId from snippet above
world.process(); // fires onTargetDead
```

#### Exclude reference from management

```java
public class Anchor extends Component {
    @EntityId @LinkPolicy(SKIP)
    public int target;
}
```

## Undigested

### Default link behavior and Tuning with [@LinkPolicy](https://github.com/junkdog/artemis-odb/blob/master/artemis/src/main/java/com/artemis/annotations/LinkPolicy.java)
|                    | default policy             | note                                                                |
|--------------------|----------------------------|---------------------------------------------------------------------|
| `@EntityId int`    | `CHECK_SOURCE_AND_TARGETS` |                                                                     |
| `Entity`           | `CHECK_SOURCE_AND_TARGETS` |                                                                     |
| `@EntityId IntBag` | `CHECK_SOURCE`             | Even with  `CHECK_SOURCE_AND_TARGETS`, never calls #onTargetChanged |
| `Bag<Entity>`      | `CHECK_SOURCE`             | Even with, `CHECK_SOURCE_AND_TARGETS`, never calls #onTargetChanged |


#### Assert entity references in containers are alive

```java
public class ChildRenderable extends PooledComponent {
    @EntityId @LinkPolicy(CHECK_SOURCE_AND_TARGETS)
    public IntBag children = new IntBag();

    @Override
    protected void reset() {
        children.setSize(0);
    }
}

```