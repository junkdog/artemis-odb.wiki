In artemis-odb, an Entity wraps a set of related components, and provides helper methods for component and entity management.

You cannot customize entities directly, extend the functionality by means of custom [[components|Component]].

### Creating

#### Builder

Artemis-odb provides an entity builder for quick and easy ```EntityBuilder``` to assemble your entities.

```java
 Entity myEntity = new EntityBuilder(world)
 .with(new Pos(10,10), new Anim("Chicken"))
 .tag("boss")
 .group("enemies")
 .build();
```

#### Archetype

You can [[create entities from archetypes|Archetype]].

```java
Entity myEntity = world.createEntity(chickenArchetype);
world.getManager(TagManager.class).register("boss", myEntity);
world.getManager(GroupManager.class).add(myEntity,"enemies");
```

#### Manual

Alternatively, if you need to squeeze every drop of performance out of Artemis, you can create entities directly:

```java
 Entity myEntity = world.createEntity()
   .edit()
   .set(new Pos(10,10))
   .set(new Anim("chicken.png"))
   .getEntity();
  world.getManager(TagManager.class).register("boss", myEntity);
  world.getManager(GroupManager.class).add(myEntity,"enemies");
```

### Components post creation

#### Adding

```java
  entity.edit().set(new Flaming());
```

#### Removing

```java
  entity.edit().clear(Flaming.class);
```