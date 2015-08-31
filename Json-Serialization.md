Allows (de)serializing entities and components easily.

This feature is new and subject to change. Currently does not support GWT!

### Support

Native support for:
- Tags
- Groups
- Entity references in components [[@EntityId]]

### How to

#### Configure project for (de)serialization

Include `artemis-odb-serializer-json` module in your gradle/maven configuration.

```java
     final WorldSerializationManager worldSerializationManager = new WorldSerializationManager();
     new World(new WorldConfiguration().setManager(manager));
     worldSerializationManager.setSerializer(new JsonArtemisSerializer(world))
```

#### Load from file

```
     final InputStream is = EntityReferencesTest.class.getResourceAsStream("level.json");
     manager.load(is, SaveFileFormat.class);
```

#### Save to string

```
     final StringWriter writer = new StringWriter();
     manager.save(writer, new SaveFileFormat(entities));
     String json = writer.toString();
```

#### Save to file

```
     final PrintWriter writer = new PrintWriter("level.json", "UTF-8");
     manager.save(writer, new SaveFileFormat(entities));
     writer.close();
```