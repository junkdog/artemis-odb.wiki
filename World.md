```World``` Provides a context to manage all your entities, systems, components and managers. Each world instance is isolated from other world instances.

* [[Entity]]
* [[Component]]
* [[EntitySystem]]
* [[Manager]]

### Initializing a World

Typically you start your game by instancing a world, add any [[managers|Manager]] and [[entity systems|EntitySystem]] your game needs, and finally tell the world to initialize the systems and begin [[Dependency Injection|@Wire]]. You can init parts of the game here, but typically you delegate instancing entities and loading assets to your systems and managers.

```java
World world = new World();

world.setManager(new GroupManager());
world.setManager(new TagManager());
world.setManager(new MyCustomManager());
world.setSystem(new MyCustomSystem1());
..
world.setSystem(new MyCustomSystemN());
world.initialize();
```

### Processing a world

For a typical game, you will call the following piece of code each update tick.

```java
world.setDelta(delta);
world.process();
```