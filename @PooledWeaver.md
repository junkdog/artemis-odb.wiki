## `Nota Bene: only in 0.6.6-SNAPSHOT.`

Automatically rewrite components so that instances are recycled.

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