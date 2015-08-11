```World``` is an isolated container for your [[entities|Entity]], [[systems|EntitySystem]], [[components|Component]] and [[managers|Manager]].

### Instance

```java
WorldConfiguration config = new WorldConfiguration()
		.setManager(new MyManager())
		.setSystem(new MySystem());
World world = new World(config);
```

See [[WorldConfiguration]]

Upon world instantiation, all systems and managers initialized and injected. Instance entities and assets via your systems and managers.

### Process

Call the following piece of code each update tick.

```java
world.setDelta(delta);
world.process();
```
