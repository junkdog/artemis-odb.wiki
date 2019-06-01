## IDE

### IDEA
#### Live Template: `amap` - `ComponentMapper` field

Example: expands `amap-TAB-Position-ENTER` to

```java
private ComponentMapper<Position> positionMapper;
```

- template text:
```java
private com.artemis.ComponentMapper<$COMPONENT$> $CAMEL_COMPONENT$Mapper;$END$
```

- Variables
  - **COMPONENT:** Expression `expectedType()`
  - **CAMEL_COMPONENT:** Expression `decapitalize(COMPONENT)` skipIfDefined

#### Live Template: `gmap` - Get `Component`  from`ComponentMapper`

Example: expands `gmap-TAB-Position-ENTER` to

```java
final Position position = positionMapper.get(e);
```

- template text:
```java
final $COMPONENT$ $CAMEL_COMPONENT$ = $CAMEL_COMPONENT$Mapper.get(e);$END$
```

- Variables
  - **COMPONENT:** Expression `expectedType()`
  - **CAMEL_COMPONENT:** Expression `decapitalize(COMPONENT)` skipIfDefined
