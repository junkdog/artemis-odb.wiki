## IDE

### IDEA
#### Live Template: `amap` - `ComponentMapper` field

Example: expands `amap-TAB-Position-ENTER` to

```java
private ComponentMapper<Position> positionMapper;
```

- Settings -> Editor -> Live Templates
- template text:

```java
private com.artemis.ComponentMapper<$COMPONENT$> $CAMEL_COMPONENT$Mapper;$END$
```

- Variables
  - **COMPONENT:** Expression `expectedType()`
  - **CAMEL_COMPONENT:** Expression `decapitalize(COMPONENT)` skipIfDefined
