# Archetypes

Archetypes provide a reusable blueprint for new entities. 
Archetypes have a [performance benefit](https://github.com/junkdog/artemis-odb/issues/104#issuecomment-56274913). Calling `Entity#edit` on an entity returned from an archetype voids the performance optimization.

**Work in progress:** Support for pre- and post creation parameterized components, serialization and archetype composition planned for future versions. See ticket #104 for further discussion.

## Creating

```java
Archetype chickenArchetype = 
         new ArchetypeBuilder()
         .add(Pos.class)
         .add(Anim.class)
         .add(Bounds.class)
         .build(world);
```

## Using

```java
Entity chicken = world.createEntity(chickenArchetype);
```

## Extending

```java
Archetype flamingChickenArchetype = 
          new ArchetypeBuilder(chickenArchetype)
          .add(Flaming.class)
          .build(world);
```