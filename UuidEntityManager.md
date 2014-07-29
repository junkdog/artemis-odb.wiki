Add the Uuid Entity manager to your world.

```java
World world = new World();
world.setManager(new UuidEntityManager());
```

Add entities to the UUID manager upon creation:

```world.getManager(UuidEntityManager.class).setUuid(Entity e, UUID newUuid)```

You can now query the system when needed.

- ```world.getManager(UuidEntityManager.class).getEntity(UUID uuid)```
- ```world.getManager(UuidEntityManager.class).getUuid(Entity e)```
