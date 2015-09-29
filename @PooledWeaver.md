Automatically rewrite components so that instances are recycled. This feature is considered stable.

### Application

This feature helps mitigate garbage collection related freezes and stuttering on the Android platform.

## Prerequisites

Processing of `@PooledWeaver` annotated components is done by the [maven plugin](https://github.com/junkdog/artemis-odb#embracing-artemis) or by running the [[Command Line Tool]].

## Minimal example
###What you type:
```java
@PooledWeaver
public class ExampleComponent extends Component {
    public float x;
    public float y;
    public String someObject;
}
```
###What the JVM gets:
```java
public class ExampleComponent extends PooledComponent {
    public float x;
    public float y;
    public String someObject;
    
    protected void reset() {
        x = 0;
        y = 0;
        // non-primitive types are left intact (someObject)
    }
}
```