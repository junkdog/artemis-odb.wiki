Aspects are used by the systems as a matcher against entities and its components, to figure out if an entity should be inserted into a system. They are primarily used in the constructor of each entity system, and can be composed in a few ways.

They define the type of entities the system is interested in. Instead of thinking of systems processing entities, they rather process aspects of entities.

### <a id="ComposingAnAspect"></a>Composing an Aspect

When creating an entity system you'll need to pass an instance of Aspect up to the parent class. The standard way of doing this is simply:

```java
public class MovementSystem extends EntityProcessingSystem {
	public MoveEntitiesSystem() {
		super(Aspect.getAspectForAll(Position.class, Velocity.class));
	}
}
```

Don't `static final` your aspects. There is a known issue in `<= 0.6.6` with recycling Aspects between world instances. See [[#121|https://github.com/junkdog/artemis-odb/issues/121]]

#### <a id="ComplexConditions"></a>Complex conditions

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