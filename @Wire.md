### Dependency Injecting

Odb automatically injects the following types into entity systems, during initialization.

#### Injected types
- [[Component mappers|ComponentMapper]]
- [[Entity systems|EntitySystem]]
- [[Managers|Manager]]
- [[Entity factories|EntityFactory]]
- Or just register [any object](#injecting-non-artemis-dependencies) for injection

```java
public class MySystem extends ... {
    private ComponentMapper<Position> positionMapper;
    private MySlaveSystem mySlaveSystem;
    private TagManager tagManager;
```

By default, systems inject inherited fields from superclasses. Override this behavior with ```@Wire(injectInherited=false)```.

By default, if @Wire fails to inject a field - typically because the requested type hasn't been added to the world instance - a `MundaneWireException` is thrown. Override this behavior via ```@Wire(failOnNull=false)```. 

### Injecting non-artemis dependencies
`@Wire` also supports injecting of non-artemis objects. Note that you explicitly need to annotate these injection fields with [[@Wire]].

#### by type

```java
Sled sled = new Sled();
world world = new World(new WorldConfiguration()
     .register(sled));
```

```java
public class MyManager extends Manager
{
    @Wire
    protected Sled sled;
}
```

#### by name 
```java
world world = new World(new WorldConfiguration()
     .register("sled",myObject)
     .register("santaName","Phillip")
     .register("sledName","Turbo-5000"));
```

```java
public class MyManager extends Manager
{
    @Wire(name="sled")
    protected Sled sled;

    @Wire(name="santaName")
    protected String santa;

    @Wire(name="sledName")
    protected String sled;    
}
```

- [[GWT reflection common issues and solutions]]