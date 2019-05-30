
### Injecting non-artemis dependencies
`@Wire` also supports injecting of non-artemis objects. Note that you explicitly need to annotate these injection fields with [[@Wire]].

#### by type

```java
Sled sled = new Sled();
world world = new World(new WorldConfiguration()
     .register(sled));
```

```java
public class MySystem extends BaseSystem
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
     .register("sledName","Turbo-5000")
     .setSystem(MyManager.class));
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
