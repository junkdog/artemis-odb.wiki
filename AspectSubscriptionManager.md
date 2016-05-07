
## Retrieving all entities
```java
AspectSubscriptionManager asm = world.getAspectSubscriptionManager();
EntitySubscription subscription = asm.get(Aspect.all(ComponentY.class));

// don't hold onto the IntBag - getEntities() implicitly
// syncs state
IntBag entityIds = subscription.getEntities();
```

EntitySubscriptions can be retrieved at any time.

#### `EntitySubscription#getEntities()`
EntitySubscriptions synchronize the active entity id:s on demand; this synchronization check happens during `#getEntities()` -  make sure to call it when processing enters a new system or manager - as all entity state changes are applied in-between processing each system.

## Subscribing to inserted/removed entities
- Implement `EntitySubscription.SubscriptionListener`.
- Fetch the subscription and add the listener:

```java
AspectSubscriptionManager asm = world.getAspectSubscriptionManager();
EntitySubscription subscription = asm.get(Aspect.all(ComponentY.class));

subscription.addSubscriptionListener(new EntitySubscription.SubscriptionListener() {
    @Override
    public void inserted(ImmutableBag<Entity> entities) {
        // code
    }

    @Override
    public void removed(ImmutableBag<Entity> entities) {
        // code
    }
});
```
#### `@DelayedComponentRemoval`  - keeping components around

Querying for components in `SubscriptionListener#removed` normally only works when the entity has been deleted, as explicit removal of components are immediate.

Annotating the component with `@DelayedComponentRemoval` ensures that the component is available until all listeners have been notified.

```java
@PooledWeaver
@Transient
@DelayedComponentRemoval 
public class Renderable extends Component {
    public Sprite sprite;
}
```

This feature carries some overhead, which is why it's opt-in and per component type.