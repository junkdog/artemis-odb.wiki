Automatically rewrite components so that instances are recycled. This feature helps mitigate garbage collection related freezes and stuttering on the Android platform. It is considered stable.

## Prerequisites

Processing of `@PooledWeaver` annotated components is done by the [maven plugin](https://github.com/junkdog/artemis-odb#embracing-artemis) or by running the [[Command Line Tool]].

## Minimal example
###What you type:
```java
@PooledWeaver
public class ExampleComponent extends Component {
    public float x;
    public float y = 2;
    public String stringA;
    public String stringB = "hi";
    public SomeOtherType obj
}
```
###What the JVM gets:
```java
public class ExampleComponent extends PooledComponent {
    public float x;
    public float y = 2;
    public String stringA;
    public String stringB = "hi";
    public SomeOtherType obj;
    
    @Override
    protected void reset() {
        x = 0;
        y = 2;
        stringA = null;
        stringB = "hi";
        // non-primitive types are left intact (obj)
    }
}
```

## Resettable types
- all primitive values
- `java.lang.String`


#### `cleared()` types

- `com.artemis.utils.Bag`, `com.artemis.utils.IntBag`
- all `java.util.List`, `java.util.Set`, `java.util.Map`
- all `com.badlogic.gdx.utils.*Array`, `com.badlogic.gdx.utils.*Map`
- 