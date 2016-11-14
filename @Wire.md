### Dependency Injection

artemis-odb automatically injects the following types into entity systems, during initialization.

#### Injected types
- [[Component mappers|ComponentMapper]]
- [[Entity systems|System]]
- Or just register [[any object|Injecting non-artemis dependencies]] for injection
- Decorate fields with `@AspectDescriptor` to inject `Archetype`, `Aspect`, `Aspect.Builder`, `EntitySubscription`, `EntityTransmuter` instances

```java
public class MySystem extends ... {
    private ComponentMapper<Position> positionMapper;
    private MySlaveSystem mySlaveSystem;
    private TagManager tagManager;
}
```

By default, systems don't inject inherited fields from superclasses. Override this behavior with ```@Wire(injectInherited=true)```.

By default, if @Wire fails to inject a field - typically because the requested type hasn't been added to the world instance - a `MundaneWireException` is thrown. Override this behavior via ```@Wire(failOnNull=false)```. 

#### Explicitly injecting into any object

When injectables are required outside systems, the world can inject any object:

```java
world.inject(this)
````

- [[Injecting non-artemis dependencies]]
- [[GWT reflection common issues and solutions]]
- Roll your own injection logic with [[Customized-injection]]