Components are pure data classes with optionally some helper methods. 

### Example

```java
public class Health extends Component {
    public int health;
    public int damage;
}
```

See [[Component best practices]].

### Working with components

Components are added/fetched and removed from entities using component mappers. [[Component mappers|ComponentMapper]] are high performance component accessors and mutators. 

In these example we use `ComponentMapper<Pos> mPos;`

#### Add / Get

Adds component to entity, or returns pre-existing.

```java
Pos pos = mPos.create(myEntity);
pos.x = 10;
```

#### Remove

Removes component from entity, does nothing if it lacks given component.

```java
Pos pos = mPos.remove(myEntity);
```

#### Check

Returns `true` if part of entity composition.

```java
  if ( mPos.has(myEntity) ) { .. }
```

#### Toggle

Toggle component. Especially useful for empty tagging components (example: `Flaming` `Invisible` etc).

```java
     mPos.set(myEntity,true); // add (if missing)
     mPos.set(myEntity,false); // remove (if missing)
```

### Pooling

Do you target platforms that suffer from garbage collection freezes? [[pool|Component-Types]] your components! 