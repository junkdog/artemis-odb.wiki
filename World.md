```World``` is an isolated container for your [[entities|Entity]], [[systems|EntitySystem]], [[components|Component]] and [[managers|Manager]].

### Creating World

```java
WorldConfiguration config = new WorldConfigurationBuilder()
	.dependsOn(MyPlugin.class)
	.with(
		new MyManagerA(),
		new MyManagerB(),
		new MySystemA(),
		new MySystemB(),
	).build();

World world = new World(config);
```

See [[WorldConfigurationBuilder]]

Upon world instantiation, all systems and managers initialized and injected. Instance entities and assets via your systems and managers.

### Processing World

Call the following piece of code each frame to .

```java
world.setDelta(delta);
world.process();
```

### Filling your world

See [[Entity]], [[Component]]