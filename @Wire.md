The ```@Wire``` annotation will inject [[Component mappers|ComponentMapper]], [[entity systems|EntitySystem]] and [[managers|Manager]] into entity systems and managers at runtime.


```java
@Wire
public class MySystem extends ... {

    private ComponentMapper<Position> positionMapper;
    private MySlaveSystem mySlaveSystem;
    private TagManager tagManager;
```

By default, the @Wire injection does not inject inherited fields from superclasses. Override this behavior with ```@Wire(injectInherited=true)```. Annotation parameters are not supported on gwt at this moment.

By default, if @Wire fails to inject a field - typically because the requested type hasn't been added to the world instance - a `MundaneWireException` is thrown. Override this behavior via ```@Wire(failOnNull=false)```. 