Provides a more in depth guide for the odb lifecycles.

### World lifecycle

`world.process` iterates over each system, subscriptions are only updated right before and after a system runs, and frozen while a system processes. 

Some lifecycle events are postponed to the end of `world.process` (see entity deletion lifecycle below).

![](https://user-images.githubusercontent.com/6305602/58634111-c0cb0700-82ea-11e9-8ae7-a40c7215a153.png)

### Entity deletion lifecycle

When you delete an entity, it will still exist for the engine while the world processes. However, between each system entity subscriptions are updated and this effectively hides the entity from other systems still to be processed.

Accessing entities that have been deleted and are still active is discouraged as subscription listeners might alter an entities composition upon deletion (release components etc).

![](https://user-images.githubusercontent.com/6305602/58633174-00dcba80-82e8-11e9-8601-01f03ed5674a.png)