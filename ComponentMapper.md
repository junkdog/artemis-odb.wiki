Component mappers provide a fast way to access entities’ components. Although you can retrieve components using the getComponent method of the Entity class, you should NOT do this while processing entities continuously, as using component mappers is a faster way of doing it.

An example could be retrieving a Position component from your entity. The first thing you need to do is to decorate your entity system class with the [[@Wire]] annotation:

```java
@Wire
public class MySystem extends ... {

ComponentMapper<Position> positionMapper;
```

The [[@Wire]] annotation will inject mappers and systems into the system at runtime.

Now, given an Entity e, you can get the desired component using the mapper:

```java
Position position = positionMapper.get(e);
```

At this point, you will be able to access all the component’s attributes at the optimal speed.

You can retrieve component mappers from the world instance as well:

```java
ComponentMapper<Position> positionMapper = world.getMapper(Position.class);
```

or from the ComponentMapper class directly:

```java
ComponentMapper<Position> positionMapper = ComponentMapper.getFor(Position.class, world);
```
