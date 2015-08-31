Allows (de)serializing entities and components easily. Currently a Json backend is provided.

This feature is new and subject to change. Currently does not support GWT!

### Supported data types

- Primitives
- Strings
- Entity references
- Manager state
  - Tags
  - Groups

### How to

#### Configure project for (de)serialization

1. Include `artemis-odb-serializer-json` module in your gradle/maven configuration.
1. Add the required manager and configure a backend: 
```java
     final WorldSerializationManager worldSerializationManager
               = new WorldSerializationManager();
     new World(new WorldConfiguration().setManager(manager));
     worldSerializationManager.setSerializer(new JsonArtemisSerializer(world))
```

#### Load from file

```java
     final InputStream is = AnyClass.class.getResourceAsStream("level.json");
     manager.load(is, SaveFileFormat.class);
```

#### Save to string

```java
     final StringWriter writer = new StringWriter();
     manager.save(writer, new SaveFileFormat(entities));
     String json = writer.toString();
```

`entities` is an IntBag with entity IDs defining the scope of the save operation.

#### Save to file


```java
     final PrintWriter writer = new PrintWriter("level.json", "UTF-8");
     manager.save(writer, new SaveFileFormat(entities));
     writer.close();
```

#### Reference entities

Valid methods of referencing entities:

```java
public class Parent extends Component  {

    public Entity entity;
    public Bag<Entity> entities;

    @EntityId 
    public int parentId;

    @EntityId 
    public IntBag entityIds = new IntBag();  
}
```