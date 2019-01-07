## Link Listeners

You can react to established and killed links, and changed or dead referenced entities using [per-field listeners](https://github.com/junkdog/artemis-odb/blob/master/artemis-core/artemis/src/main/java/com/artemis/link/LinkListener.java).

### Example

Consider a component:

```java
/** anchors this entity to {@code target} entity */
public class Anchor extends Component {
    @EntityId public int target = -1; // managed
}
```

If `target` entity is deleted, we want to remove the `Anchor` component,
as it no longer points to an active entity.

To remove component with dangling reference:

```java
    world.getSystem(EntityLinkManager.class).register(Anchor.class, 
        new LinkAdapter() {

           // relevant fields are injected by default
           private ComponentMapper<Anchor> mAnchor;

           @Override
           public void onTargetDead(int sourceId, int deadTargetId) {
                // deadTargetId is the deleted entity currently referenced
                // by Anchor, belonging to entity with sourceId
                mAnchor.remove(sourceId);
           }
        });
```

```java
world.delete(targetId); 
world.process(); // fires onTargetDead
```
