**Entity tag**

```java
E(entityId).tag("boss");
```

```java
String currentTag = E(entityId).tag();
```

**Entity groups**

```java
E(entityId)
   .group("boss")
   .groups("a","b","c")
   .removeGroup("a")
   .removeGroups("b","boss")
   .removeGroups();
```

```java
ImmutableBag<String> groups = E(entityId).groups();
boolean isBoss = E(entityId).isInGroup("boss");
```

**Delete entity**

```java
E(entityId).deleteFromWorld();
```