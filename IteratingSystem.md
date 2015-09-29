Processes all entities matching an [[Aspect]] iteratively when [[World]] ticks.

```java
public class CookieBakingSystem extends IteratingSystem {
	ComponentMapper<Baked> mBaked; // injected automatically.

	public CookieBakingSystem(Aspect aspect) {               
		super(Aspect.all(Cookie.class).exclude(Baked.class)); 
		// match all unbaked cookies.
	}

	/* called for each matching entity. */
	@Override
	protected void process(int e) {
		mBaked.create(e); // bake cookie! (adds Bake component if missing)
	}
}
```

#### Execution flow

Override the following methods in your EntityProcessingSystem to integrate your game logic.

* ```initialize()``` - Initialization steps. Don't use constructor!
* ```begin()``` - Called before the entities are processed.
* ```process(int e)``` - Called for every [[Aspect]] matching entity.
* ```end()``` - Called after the entities have been processed.
* ```inserted(int e)``` - Called when a matching entity has been created (or the matching components added).
* ```removed(int e)``` - Called when a matching entity has been deleted (or the matching components removed).