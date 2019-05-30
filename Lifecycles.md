### Entity deletion lifecycle

When you delete an entity, it will still exist for the engine while the world processes. However, between each system entity subscriptions are updated and this effectively hides the entity from all systems.

Accessing entities that have been deleted and are still active is discouraged as subscription listeners might alter an entities composition upon deletion (release components etc).

![](https://user-images.githubusercontent.com/6305602/58633174-00dcba80-82e8-11e9-8601-01f03ed5674a.png)