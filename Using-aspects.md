Aspects are used for systems to state what they are going to operate on, as well as [[AspectSubscriptionManager]], which gives the ability to query arbitrary kinds of entities at will, and also listen to changes in them.

Create aspects using `Aspect#all`, `Aspect#one` and `Aspect#empty`. 

```java
public class MovementSystem extends EntityProcessingSystem {
	public MovementSystem() {
		super(Aspect.all(Position.class, Velocity.class));
	}
}
```

#### Match all

The Aspect will require the entity to possess A, B, and C:

```java
Aspect.all(A, B, C)
```

#### Match one

The Aspect will require the entity to possess at least one of X, Y, or Z:

```java
Aspect.one(X, Y, Z)
```

#### Exclude

The Aspect will require the entity to possess all of A, B, and C but none of U or V:

```java
Aspect.all(A, B, C).exclude(U, V)
```

#### Combining criteria

Or all entities possessing A, B, and C, one of X, Y, or Z, and none of U or V:

```java
Aspect.all(A, B, C).one(X, Y, Z).exclude(U, V)
```

You can consider the matching as: (A and C and B) AND (X or Y or Z or false) AND !(U or V)