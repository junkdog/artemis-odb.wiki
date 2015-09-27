Provide the high performance component access and mutation from within a [[System|System]]. 


### Example

```java
@Wire
public class MySystem extends ... {

     ComponentMapper<Position> positionMapper;
```
(The [[@Wire]] annotation will inject mappers and systems into the system at runtime).

Given an Entity e, you can now get the desired component using:

```java
Position position = positionMapper.get(e);
```

### Adding/removing components

- `#create(entity)` Creates component, or returns existing.
- `#remove(entity)` Removes component, does nothing when already removed.
- `#set(entity, boolean)` Toggle components, useful for tag components.

Uses [Transmuters](https://github.com/junkdog/artemis-odb/wiki/Entity) behind the scenes.

### Why?

Although you can retrieve components using the getComponent method of the Entity class, you should NOT do this while processing entities continuously, as using component mappers is a faster way of doing it.

### Good to know

#### Instance manually

You can retrieve component mappers from the world instance as well:

```java
ComponentMapper<Position> positionMapper = world.getMapper(Position.class);
```

or from the ComponentMapper class directly:

```java
ComponentMapper<Position> positionMapper = ComponentMapper.getFor(Position.class, world);
```

#### Further Reading

- [[IntellIJ Live Template for ComponentMapper]] - Save time!

