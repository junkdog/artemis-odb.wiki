Entities are containers of related [[components|Component]].

### Create entity

```java
int e = world.create();
```

In artemis-odb, entities are represented by an `int` for performance reasons. For convenience, `Entity` class is also supported.

### Delete entity

```java
world.delete(e);
```

Events for created, altered or removed entities are postponed until the system is done processing. This removes the need for systems to defend their subscription lists and allows for cleaner code and better performance.

### Change composition

See [[Components|Component]]