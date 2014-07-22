Profile `EntitySystems` with user-specified profiler class.

Injects conditional profiler call at start of `begin()` and before any exit point in `end()`.

## Minimal example
###What you type:
```java
@Profile(using=Profiler.class, enabled=true)
public class VoidSystem extends VoidEntitySystem {
    public TestSystem() {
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
    
    public TestSystem()     {
        super(Aspect.getEmpty(), 0.05f);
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