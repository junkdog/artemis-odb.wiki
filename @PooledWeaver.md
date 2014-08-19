## `Nota Bene: Implemented but not yet in any release.`

Profile `EntitySystems` with user-specified profiler class.

Injects conditional profiler call at start of `begin()` and before any exit point in `end()`.

## Prerquisities

Processing of `@PooledWeaver` annotated components is done by the [maven plugin](https://github.com/junkdog/artemis-odb#embracing-artemis) or by running the [[Command Line Tool]].

## Minimal example
###What you type:
```java
@PooledWeaver
public class ExampleComponent extends Component {
    public float x;
    public float y;
}
```
###What the JVM gets:
```java
public class ExampleComponent extends PooledComponent {
    public float x;
    public float y;
    
    protected void reset() {
        x = 0;
        y = 0;
    }
}
```