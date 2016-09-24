## Advanced API for managed entity references

[per-field listeners](https://github.com/junkdog/artemis-odb/blob/master/artemis/src/main/java/com/artemis/link/LinkListener.java) can supplement the system with additional logic.

### Guard bags

You can guard entity references in containers:

```java
public class ChildRenderable extends PooledComponent {
    @EntityId @LinkPolicy(CHECK_SOURCE_AND_TARGETS)
    public IntBag children = new IntBag();
}

```

### Remove referring component

Remove component with dangling reference completely

```java
    world.getSystem(EntityLinkManager.class).register(InheritScale.class, 
        new LinkAdapter() { 
           private ComponentMapper<Anchor> mAnchor;

           @Override
           public void onTargetDead(int sourceId, int deadTargetId) {
                mAnchor.remove(sourceId);
           }
        });
```

```java
world.delete(targetId); 
world.process(); // fires onTargetDead
```

## Link behavior 

### Excluding

You can exclude links from being managed. Tune per relationship with [@LinkPolicy](https://github.com/junkdog/artemis odb/blob/master/artemis/src/main/java/com/artemis/annotations/LinkPolicy.java)

```java
public class Anchor extends Component {
    @EntityId @LinkPolicy(SKIP)
    public int target;
}
```

### Policy overview

| Policy | behavior | 
|---|---|
| SKIP | Manager does nothing | 
| CHECK_SOURCE | Activates `#onLinkEstablished`, `#onLinkKilled` on `LinkAdapter` when !? |
| CHECK_SOURCE_AND_TARGETS | Activates `#onLinkEstablished`, `#onLinkKilled`, `#onTargetChanged`, `#onTargetDead` on `LinkAdapter` when !? |

#### Default link behavior

Default behavior differs between normal references and bags. 

|                    | default policy             | note                                                                |
|--------------------|----------------------------|---------------------------------------------------------------------|
| `@EntityId int`    | `CHECK_SOURCE_AND_TARGETS` |                                                                     |
| `Entity`           | `CHECK_SOURCE_AND_TARGETS` |                                                                     |
| `@EntityId IntBag` | `CHECK_SOURCE`             | Even with  `CHECK_SOURCE_AND_TARGETS`, never calls #onTargetChanged |
| `Bag<Entity>`      | `CHECK_SOURCE`             | Even with, `CHECK_SOURCE_AND_TARGETS`, never calls #onTargetChanged |
