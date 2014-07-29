## **Nota Bene:** Implemented but not yet in any release.

Profile `EntitySystems` with user-specified profiler class.

Injects conditional profiler call at start of `begin()` and before any exit point in `end()`.

## Prerquisities

Processing of `@Profile` annotated classes is done by the [maven plugin](https://github.com/junkdog/artemis-odb#embracing-artemis) or by running the [[Command Line Tool]].

## Minimal example
###What you type:
```java
@Profile(using=Profiler.class, enabled=true)
public class VoidSystem extends VoidEntitySystem {
    public VoidSystem() {
        super();
    }
    
    @Override
    protected void processSystem() {
        // process system
    }
}
```
###What the JVM gets:
```java
public class VoidSystem extends VoidEntitySystem {
    private Profiler $profiler;
    
    public VoidSystem() {
        super();
    }
    
    @Override
    protected void initialize() {
        $profiler = new Profiler();
        $profiler.initialize(this, world);
    }
    
    @Override
    protected void begin() {
        $profiler.start();
    }
    
    @Override
    protected void end() {
        $profiler.stop();
    }
    
    @Override
    protected void processSystem() {
        // process system
    }
}
```