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

### Change entity composition

See [[Components|Component]]

### Good to know

#### Delayed Subscriptions

Events for Created, altered or removed entities are postponed until the current system has done processing and the next system is about to be invoked. This removes the need for systems to defend their subscription lists and allows for cleaner code and better performance.
