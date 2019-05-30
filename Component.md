Components are minimal, pure data classes that are plugged into entities to support some behavior. Components give entities data. A component itself implements no behavior.

```java
public class Health extends Component {
    public int health;
    public int damage;
}
```

#### Interacting with components

Component mappers provide high performance component access and mutation from within a [[System|System]].  Component Mappers are as fast as [[Transmuters|Entity-Transmuter]].

```java
class MySystem extends IteratingSystem {
  ComponentMapper<Position> mPosition; // You don't need to instance mappers yourself.
}
```

Tip: [[IntellIJ Live Template for ComponentMapper]] - Save time!

#### Add / Get

Adds component to entity, or returns pre-existing.

```java
Position position = mPosition.create(myEntity);
position.x = 10;
```

The component will now be added to the entity (right during the create() call).

Alternatively see `#get(myEntity)` and `getSafe(myEntity,default)`. Since `2.0.0` `#get()` will return `null` for missing components and can safely be used instead of getSafe(myEntity).

#### Remove

Removes component from entity, does nothing if it lacks given component.

```java
mPosition.remove(myEntity);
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

Does your target platform suffer from garbage collection freezes? [[pool|Component-Types]] your components! 
