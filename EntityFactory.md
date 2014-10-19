Entity factories offer a simple, but efficient method of creating entities of predefined component composititons. 

A simple entity factory looks something like:
```java
import com.artemis.EntityFactory;

@Bind({Sprite.class, Cullible.class, Position.class,
	Velocity.class, Asset.class, Size.class, HitPoints.class})
public interface Grunt extends EntityFactory<Grunt> {
	// method name maps Position
	Grunt position(float x, float y);
	// parameter names must match field or setter name
	Grunt velocity(float x, float y);
	
	// Stickied methods can only be invoked before the first
	// entity has been created.St 
	@Sticky Grunt size(float width, float height);
	
	// When explicitly binding a components, method name aren't important
	@Bind(HitPoints.class) Grunt hp(int current);
	
	// setter injection - invokes Bind#path(String)
	@Bind(Asset.class) @UseSetter Grunt path(String uri);
	
	// setter injection - invokes Bind#setPath(String)
	@Bind(Asset.class) @UseSetter("setPath") Grunt path(String uri);
}

```

#### configuring the AP: IDE:s and build tools.

#### usage/overview