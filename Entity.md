In artemis-odb, an Entity wraps a set of related components, and provides helper methods for component and entity management.

You cannot customize entities directly, extend the functionality by means of custom [[components|Component]].

### Creating

#### Builder

Convenient.

```java
 Entity myEntity = new EntityBuilder(world)
 .with(new Pos(10,10), new Anim("Chicken"))
 .tag("boss")
 .group("enemies")
 .build();
```

#### EntityEdit

Bit more verbose, faster than builder.

```java
 Entity myEntity = world.createEntity()
   .edit()
   .add(new Pos(10,10))
   .add(new Anim("chicken.png"))
   .getEntity();
  world.getManager(TagManager.class).register("boss", myEntity);
  world.getManager(GroupManager.class).add(myEntity,"enemies");
```
#### EntityFactory

Fast and convenient. Support for parameterized components.

More about [[creating entity factories|EntityFactory]]

#### Archetype

Fastest! No support for parameterized components. Use [[ComponentMapper]] to set values post creation. 

```java
Entity myEntity = world.createEntity(chickenArchetype);
mPos.get(myEntity).set(10,10);
mAnim.get(myEntity).animId = "Chicken";
world.getManager(TagManager.class).register("boss", myEntity);
world.getManager(GroupManager.class).add(myEntity,"enemies");
```

More about [[creating archetypes|Archetype]]. 

### Components post creation

#### Adding

```java
  entity.edit().add(new Flaming());
```

or, delegating component creation to artemis - required for PackedComponent and PooledComponent:

```java
  entity.edit().create(Flaming.class); //returns the 
```

#### Removing

```java
  entity.edit().remove(Flaming.class);
```