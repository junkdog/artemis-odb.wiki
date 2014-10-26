Entity factories offer a simple, but efficient method for creating entities of predefined component composititons. Each factory is backed by an Archetype instance, ensuring fast insertion into Entity Systems.

An entity factory looks something like:
```java
import com.artemis.EntityFactory;

// bound components are always added to created entities,
// even if they aren't associated with a method.
@Bind({Sprite.class, Cullible.class, Position.class,
	Velocity.class, Asset.class, Size.class, HitPoints.class})
public interface Grunt extends EntityFactory<Grunt> {
	// method name maps Position
	Grunt position(float x, float y);
	// parameter names must match field or setter name
	Grunt velocity(float x, float y);
	
	// Stickied methods can only be invoked before the first
	// entity has been created. Stickied values are set on
	// all created entities
	@Sticky Grunt size(float width, float height);
	
	// When explicitly binding a component, method name is not important
	@Bind(HitPoints.class) Grunt hp(int current);
	
	// setter injection - invokes Bind#path(String)
	// note that method-level @Bind is required for setter injection
	@Bind(Asset.class) @UseSetter Grunt path(String uri);
	
	// setter injection - invokes Bind#setPath(String)
	@Bind(Asset.class) @UseSetter("setPath") Grunt path(String uri);
}
```

Entity factories are [wirable](https://github.com/junkdog/artemis-odb/wiki/%40Wire). Alternatively,
they can be explicitly retrieved via `World#createFactory(Class<EntityFactory>)`.

## Configuring the Annotation Processor

#### Maven

Note that Eclipse doesn't automatically pick up annotation processors from
maven POM:s - they must be added manually. For maven projects in other IDE:s, adding the annotation processor dependency to maven should suffice.

```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb-processor</artifactId>
	<version>0.8.0</version>
	<scope>provided</scope>
</dependency>
```

#### Gradle

#### IDEA

#### Eclipse

- Download the [annotation processor](http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-processor/0.8.0/artemis-odb-processor-0.8.0.jar).
- Optionally copy the jar to someplace convenient
- In the project containing components + entity factories
  - `Java compiler > Annotation Processing`, enable `Enable annotation processing`
  ![annotation processing](http://junkdog.github.io/images/artemis/anno-proc.png)
  - `Java compiler > Annotation Processing > Factory Path`, add the artemis processor jar
  ![annotation factory](http://junkdog.github.io/images/artemis/anno-proc2.png)