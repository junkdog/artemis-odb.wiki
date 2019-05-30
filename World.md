You need a container for your entities, systems and components. The ```World``` is this container.

## Creating a World

To assemble a world, you first configure it with `WorldConfigurationBuilder`.
![](https://user-images.githubusercontent.com/6305602/58629394-b0139480-82dc-11e9-8384-971430da67b4.png)

```java
WorldConfiguration config = new WorldConfigurationBuilder()
	.dependsOn(MyPlugin.class)
	.with(
		new MySystemA(),
		new MySystemB(),
		new MySystemC(),
	).build();

// All systems initialized and injected. 
World world = new World(config);

// Instance entities and assets here, or via your systems and managers.
```

### Integrating world in your game.

Typically games have a loop where the game gets updated and rendered each frame. Put the following logic in your game loop to have `World` iterate over all systems in order. 

```java
world.setDelta(delta);
world.process();
```

![](https://user-images.githubusercontent.com/6305602/58630936-3a5df780-82e1-11e9-99f9-df742b8bce86.png)

## WorldConfigurationBuilder

The builder is where you alter and extend the artemis-odb framework. Here you register systems, [[plugins|Writing-Plugins]] and [[inject Pojo|@Wire]]'s, and more advanced features like [[custom dependency injector|Customized-injection]]

### Usage

```java
WorldConfiguration config = new WorldConfigurationBuilder()
   .with( new MyManagerA(), new MyManagerB()  ) 
   .with( new MySystemA(), new MySystemB(), new MySystemN()  )
   .with( new MyPluginA(), new MyPluginB(), new MyPluginN()  )
   .register( new MyDIResolver())
   .build();
```

Order of addition is preserved, but can be overridden. This is especially useful for writing [[plugins|Writing-Plugins]].

```java
  // Systems and managers are called from highest to lowest priority. Default is `NORMAL`.
  .with( WorldConfigurationBuilder.Priority.HIGH + 1, new MyPluginA())
```

