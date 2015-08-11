Entities consist of a set of related components, and provide helper methods for component and entity management.

Extend entities by means of custom [[components|Component]].

### Create Entity

#### Builder

```java
 Entity myEntity = new EntityBuilder(world)
 .with(new Pos(10,10), new Anim("Chicken"))
 .tag("boss")
 .group("enemies")
 .build();
```

#### Manual

```java
    Entity chicken = world.createEntity();
    EntityEdit chickenEdit = chicken.edit();
    chickenEdit.add(new Pos(10,10));
    chickenEdit.add(Anim.class).name = "Chicken;
```

#### Advanced

- [[Archetype]] - Fastest, low level, no parameterized components. 
- [[Entity Factory|EntityFactory]] - Fast, clean and convenient. For fixed composition entities. Requires some setup.

### Edit Entity

#### by class

```java
  EntityEdit chickenEdit = entity.edit();
  Flaming flaming = chickenEdit.create(Flaming.class);
  flaming.strength = 500;
  chickenEdit.remove(Freezing.class);
```

[[Entity Transmuters|Entity Transmuter]] allow for high performance edits.

#### by instance

```java
entity.edit().add(new Flaming(500))
```

Discouraged for games that may require pooling or packing!
