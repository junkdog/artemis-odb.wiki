## IDE

### IDEA
#### Live Template: `amap` - `ComponentMapper` field

Expands `amap` to
```java
private com.artemis.ComponentMapper<$COMPONENT$> $CAMEL_COMPONENT$Mapper;$END$
```

- Settings -> Editor -> Live Templates
- template text:

```java
private com.artemis.ComponentMapper<$COMPONENT$> $CAMEL_COMPONENT$Mapper;$END$
```

- Variables
  - **COMPONENT:** Expression `expectedType()`
  - **CAMEL_COMPONENT:** Expression `decapitalize(COMPONENT)` skipIfDefined
