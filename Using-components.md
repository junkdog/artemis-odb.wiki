
Components are added/fetched and removed from entities using [[Component mappers|ComponentMapper]].

In these examples we use `ComponentMapper<Position> mPosition;`

#### Add / Get

Adds component to entity, or returns pre-existing.

```java
Position position = mPosition.create(myEntity);
position.x = 10;
```

The component will now be added to the entity (right during the create() call).

Alternatively see `#get(myEntity)` and `getSafe(myEntity[,default])`. Note that get() is unsafe and will crash if it is not in a valid range of the internal arrays of artemis.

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