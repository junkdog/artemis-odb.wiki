```World``` is an isolated container for your [[entities|Entity]], [[systems|EntitySystem]] and  [[components|Component]].

### Creating World

```java
WorldConfiguration config = new WorldConfigurationBuilder()
	.dependsOn(MyPlugin.class)
	.with(
		new MySystemA(),
		new MySystemB(),
		new MySystemC(),
	).build();

World world = new World(config);
```

See [[WorldConfigurationBuilder]]

Upon world instantiation, all systems initialized and injected. Instance entities and assets via your systems and managers.

### Processing World

Call the following piece of code each frame to run the world.

```java
world.setDelta(delta);
world.process();
```

### Filling your world

See [[Entity]], [[Component]]