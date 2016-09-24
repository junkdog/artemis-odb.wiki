### Guard bags

You can guard entity references in containers:

```java
public class ChildRenderable extends PooledComponent {
    @EntityId @LinkPolicy(CHECK_SOURCE_AND_TARGETS)
    public IntBag children = new IntBag();
}

```

## Link behavior 
