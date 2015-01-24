In artemis-odb, an Entity wraps a set of related components, and provides helper methods for component and entity management.

You cannot customize entities directly, extend the functionality by means of custom [[components|Component]].

### Creating

```java
 Entity myEntity = new EntityBuilder(world)
 .with(new Pos(10,10), new Anim("Chicken"))
 .tag("boss")
 .group("enemies")
 .build();
```

alternatively:
- Call `world.createEntity().edit()`
- use [[EntityFactory]] - Fast, clean and convenient. Requires some setup.
- use [[Archetype]] - Fastest, low level, no support for parameterized components. 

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