Provide the fastest way to access entities’ components from [[Systems|System]]. 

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

#### Type less with IntellIJ IDEA 

If you are using IntellIJ you can avoid a lot of typing! Create a live template called 'cm' with the following contents:
```protected ComponentMapper<$ELEMENT_TYPE$> m$ELEMENT_TYPE$$END$;```
![image](https://cloud.githubusercontent.com/assets/6305602/3679464/952b9198-12a4-11e4-97eb-e123789a94a9.png)

To use it, type ```cm <tab>``` in your System class.

![image](https://cloud.githubusercontent.com/assets/6305602/3679512/13d07af4-12a5-11e4-9936-85944c052fb2.png)

Now you can simply type the component class and voila!

![image](https://cloud.githubusercontent.com/assets/6305602/3679496/e97fcade-12a4-11e4-9148-bf3a561ccd65.png)