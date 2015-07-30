Aspects match Entities based on a Component pattern, defining the type of entities a system is interested in. Instead of thinking of systems processing entities, they rather process aspects of entities.

### Usage

Create aspects using `Aspect#getAspectForAll`, `Aspect#getAspectForOne` and `Aspect#getEmpty`.

```java
public class MoveEntitiesSystem extends EntityProcessingSystem {
	public MoveEntitiesSystem() {
		super(Aspect.getAspectForAll(Position.class, Velocity.class));
	}
}
```

Don't `static final` your aspects. There is a known issue in `<= 0.6.6` with recycling Aspects between world instances. See [[#121|https://github.com/junkdog/artemis-odb/issues/121]]

#### Usage in > 0.10.2

The current development branch borrows some ideas from [Ashley's](https://github.com/libgdx/ashley)
`Family.Builder` approach, simplifying Aspect's static methods to match the existing instance methods.

```java
public class MoveEntitiesSystem extends EntityProcessingSystem {
	public MoveEntitiesSystem() {
		super(Aspect.all(Position.class, Velocity.class));
	}
}
```

#### Complex conditions

You can compose aspects by using three types of conditions. The first one is the default, the AND conditions, where an entity must possess all of the specified component types.

The Aspect will require the entity to possess A, B, and C:

```java
Aspect.getAspectForAll(A, B, C)
```

The Aspect will require the entity to possess at least one of X, Y, or Z:

```java
Aspect.getAspectForOne(X, Y, Z)
```

The Aspect will require the entity to possess all of A, B, and C but none of U or V:

```java
Aspect.getAspectForAll(A, B, C).exclude(U, V)
```

Or all entities possessing A, B, and C, one of X, Y, or Z, and none of U or V:

```java
Aspect.getAspectForAll(A, B, C).one(X, Y, Z).exclude(U, V)
```

You can consider the matching as: (A and C and B) AND (X or Y or Z) AND !(U or V)