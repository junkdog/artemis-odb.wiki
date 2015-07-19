```World``` Provides a context to manage all your [[entities|Entity]], [[systems|EntitySystem]], [[components|Component]] and [[managers|Manager]]. Each world instance is isolated from other world instances.

### Initializing a World

Typically you start your game by instancing a world and a WorldConfiguration. The world configuration is used for registering objects for dependency injection, configuration parameters, and configures any [[managers|Manager]] and [[entity systems|EntitySystem]] your game needs. Upon world instantiation, all systems and managers are initialized and have [[Dependency Injection|@Wire:d]] resources injected. Instancing entities and loading assets are typically delegated to your systems and managers.

```java
World world = new World(new WorldConfiguration(
		// class references are valid as long as the
		// system or manager provides a no-arg constructor.
		.setManager(GroupManager.class)
		.setManager(agManager.class)
		.setManager(new MyCustomManager())
		.setSystem(new MyCustomSystem1())
..
		.setSystem(new MyCustomSystemN()));
```

### Processing a world

For a typical game, you will call the following piece of code each update tick.
:
```java
world.setDelta(delta);
world.process();
```
