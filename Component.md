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

In these example we use `ComponentMapper<Position> mPosition;`

#### Add / Get

Adds component to entity, or returns pre-existing.

```java
Position position = mPosition.create(myEntity);
position.x = 10;
```

#### Remove

Removes component from entity, does nothing if it lacks given component.

```java
Position position = mPosition.remove(myEntity);
```

#### Check

Returns `true` if part of entity composition.

```java
  if ( mPosition.has(myEntity) ) { .. }
```

#### Toggle

Toggle component. Especially useful for empty tagging components (example: `Flaming` `Invisible` etc).

```java
     mPosition.set(myEntity,true); // add (if missing)
     mPosition.set(myEntity,false); // remove (if exists)
```

### Pooling

Do you target platforms that suffer from garbage collection freezes? [[pool|Component-Types]] your components! 