Provide high performance component access and mutation from within a [[System|System]].  

### Creating

```java
public class MySystem extends ... {
     ComponentMapper<Position> positionMapper; // injected automatically
```

### Using

see [[Component]] how to add/remove/get components with the mapper.

### Good to know

Component Mappers use very fast [[Transmuters|Entity-Transmuter]] behind the scenes.

#### Further Reading

- [[IntellIJ Live Template for ComponentMapper]] - Save time!