#### artemis-odb-serializer-json-libgdx

Provides serialization for all platforms.

#### When?

The module is the recommended serializer when using LibGDX. It is the only serializer with browser (GWT/HTML) support.

#### Warning

The GWT target typically requires some effort to get working and can be hard to debug. Not recommended for beginners. Still, use of this module is recommended if you plan to target browsers in the future.

This module depends on BOTH gdx and odb gwt reflection caches! Make absolutely certain you register all your components and related types with both reflection caches, or you will spend hours debugging! See step 4 below.

#### Basic Setup

For Gradle LibGDX projects, add the following to your core module.

```compile "net.onedaybeard.artemis:artemis-odb-serializer-json-libgdx:1.3.1"```

#### GWT Setup

In addition to the Basic Setup, GWT applications require a few additional steps.

1. Add ```compile "net.onedaybeard.artemis:artemis-odb-serializer-json-libgdx:1.3.1:sources"``` to your html module.
1. Add the gwt json module to `GdxDefinition.gwt.xml` `<inherits name='com.artemis-json-libgdx' />`
1. Register all classes (or parent packages) in `GdxDefinition.gwt.xml`, example: 
```xml
<extend-configuration-property name="gdx.reflect.include" value="net.mypackage.components"/>
<extend-configuration-property name="artemis.reflect.include" value="net.mypackage.components"/>
```

#### Register the Serializer

WorldSerializationManager requires a concrete subclass of ArtemisSerializer to be set before saving and loading world state. If you don't want to roll your own, there is already one provided for you named JsonArtemisSerializer. In addition, you'll need to register the WorldSerializationManager with the world.

```java
WorldSerializationManager worldSerializationManager = new WorldSerializationManager();

WorldConfiguration worldConfig = new WorldConfigurationBuilder()
    .with(
        worldSerializationManager
        // ...your other systems/managers
    ).build();

    world = new World(worldConfig);

    // Set serializer
    worldSerializationManager.setSerializer(new JsonArtemisSerializer(world));
```

#### To Json String

```java
private String subscriptionToJson(EntitySubscription subscription) {
	final StringWriter writer = new StringWriter();
	final SaveFileFormat save = new SaveFileFormat(subscription.getEntities());
	world.getSystem(WorldSerializationManager.class).save(writer, save);
	return writer.toString();
}
```

#### Save to Local Storage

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

#### Load from Local Storage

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