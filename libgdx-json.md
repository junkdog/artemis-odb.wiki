## artemis-odb-serializer-json-libgdx 

The module is the recommended json serializer when using LibGDX or when you plan to target HTML5 now or in the future. Provides serialization for all odb platforms.

## Setup

### Register dependencies

For Gradle LibGDX projects, add the following to your core module.

```compile "net.onedaybeard.artemis:artemis-odb-serializer-json-libgdx:2.0.0"```

To enable GWT support read the [[GWT instructions|libgdx-json-gwt]]

### Register the Serializer

```java
WorldSerializationManager worldSerializationManager = new WorldSerializationManager();

WorldConfiguration worldConfig = new WorldConfigurationBuilder()
    .with(
        worldSerializationManager
        // ...your other systems/managers
    ).build();

    world = new World(worldConfig);

    // Set default serializer
    worldSerializationManager.setSerializer(new JsonArtemisSerializer(world));
```

## Using the serializer

### Save World to Json String

```java
private String subscriptionToJson(EntitySubscription subscription) {
	final StringWriter writer = new StringWriter();
	final SaveFileFormat save = new SaveFileFormat(subscription.getEntities());
	world.getSystem(WorldSerializationManager.class).save(writer, save);
	return writer.toString();
}
```

### Save World to Local Storage

```java
final EntitySubscription allEntities = world.getManager(AspectSubscriptionManager.class).get(Aspect.all());

try {
	final StringWriter writer = new StringWriter();
	final SaveFileFormat save = new SaveFileFormat(allEntities.getEntities());
	world.getSystem(WorldSerializationManager.class).save(writer, save);

	final Preferences preferences = Gdx.app.getPreferences("MyGame");
	preferences.putString("MyStateId", writer.toString());
	preferences.flush();
} catch (Exception e) {
	Gdx.app.error("MyGame", "Save Failed", e);
}  
```

**Local storage has a quota in most browsers!** [Article about local storage quota](http://www.html5rocks.com/en/tutorials/offline/quota-research/)

### Load world from Local Storage

```java
try {
	final Preferences preferences = Gdx.app.getPreferences("MyGame")
	final String json = preferences.getString("MyStateId");
	final ByteArrayInputStream is = new ByteArrayInputStream(json.getBytes("UTF-8"));
	world.getSystem(WorldSerializationManager.class).load(is,SaveFileFormat.class);
} catch (Exception e) {
	Gdx.app.error("MyGame", "Load Failed", e);
}
```