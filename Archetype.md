# Archetypes

Archetypes provide a reusable blueprint for new entities. 
Archetypes have a [performance benefit](https://github.com/junkdog/artemis-odb/issues/104#issuecomment-56274913). Calling `Entity#edit` on an entity returned from an archetype voids the performance optimization.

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
int chicken = world.create(chickenArchetype);
```

## Extending

```java
Archetype flamingChickenArchetype = 
          new ArchetypeBuilder(chickenArchetype)
          .add(Flaming.class)
          .build(world);
```