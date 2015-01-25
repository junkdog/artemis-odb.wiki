### Injecting Systems, Managers, ComponentMappers

The ```@Wire``` annotation injects entity systems and managers during initialization.

#### Eligible injection types
- [[Component mappers|ComponentMapper]]
- [[Entity systems|EntitySystem]]
- [[Managers|Manager]]
- [[Entity factories|EntityFactory]]
- Or just register [any object](#injecting-non-artemis-dependencies) for injection


```java
@Wire
public class MySystem extends ... {

    private ComponentMapper<Position> positionMapper;
    private MySlaveSystem mySlaveSystem;
    private TagManager tagManager;
```

By default, the @Wire injection does not inject inherited fields from superclasses. Override this behavior with ```@Wire(injectInherited=true)```.

By default, if @Wire fails to inject a field - typically because the requested type hasn't been added to the world instance - a `MundaneWireException` is thrown. Override this behavior via ```@Wire(failOnNull=false)```. 

`<= 0.6.6` When compiling for GWT, annotation parameters are ignored and injection behavior works as if `@Wire(injectInherited=false, failOnNull=true)` Resolved in `0.7`.

### Injecting non-artemis dependencies

`>= 0.7` supports injecting of non-artemis objects. Note that you explicitly need to annotate these injection destinations with [[@Wire]], just @Wire on the class isn't enough.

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

#### Q: Why do I get reflection errors when using @Wire with GWT?
A: GWT does not support reflection out of the box. Artemis works around this by using a reflection cache. Extend the cache by adding component and system packages to your ```mygame.gwt.xml```
```xml
<extend-configuration-property name="artemis.reflect.include" value="org.mygame.component" />
<extend-configuration-property name="artemis.reflect.include" value="org.mygame.system" />
````

#### Q: I added my classes to the reflection cache, and GWT still errors out! What gives?
A: Artemis does not share the reflection cache with LibGDX, which has its own implementation. You can identify Artemis originating errors via the prefix  'artemis-odb'. Extend the LibGDX cache by adding component and system packages to your  ```mygame.gwt.xml```
  
```xml
<extend-configuration-property name="gdx.reflect.include" value="org.mygame.mypackage" />
```

#### Q: I added my classes to gdx.reflect.include, why are they still missing from reflection cache?

This can happen when GWT is missing source files, causing all dependents of those source files to become invisible to the reflection cache generator. With LibGDX gradle projects running `gradlew html:dist` will reveal the missing source files.


