# Customized injection
By default, the World injects dependencies as described for [[@Wire|@Wire]] during construction. This is done by an Injector registered with the WorldConfiguration. If greater control is needed, you can provide your own `Injector` with a customized `FieldHandler`.

## Example
The below code creates a FieldHandler which will contain two field FieldResolvers: ArtemisFieldResolver and CustomFieldsResolver. In this case, the WiredFieldResolver is not part of the world configuration, so unless the CustomFieldsResolver handles fields annotated with `@Wire`, these fields will not be injected. Systems, Managers, ComponentMappers & EntityFactories will still be injected.

```java
FieldHandler fieldHandler = new FieldHandler(new InjectionCache());
fieldHandler.addFieldResolver(new CustomFieldsResolver());

Injector injector = new CachedInjector().setFieldHandler(fieldHandler);
World world = new World(new WorldConfiguration().setInjector(injector));
```

## Injector
The injector can be customized using `WorldConfiguration.setInjector` prior to calling `new World()`.
The injector determines which classes are eligible for dependency injection, and delegates to a `FieldHandler` to resolve the actual value for each field in a class.

Artemis provides the `CachedInjector` which should be useful in most cases. By configuring aIn the below example, a new world is created

## FieldHandler
The FieldHandler is responsible for providing value for fields eligible for dependency injection. When the `Injector`encounters a field, it calls `FieldHandler.resolve(Class<?>, Field)`, and if it returns a non-null value, it will be assigned to the field.

The FieldHandler maintains a list of `FieldResolver`s, and calls `FieldResolver.resolve(Class<?>, Field)` until a resolver returns a non-null value.

FieldHandler can be fully sub-classed if the default implementation provides too limiting. 

### Constructors
* `FieldHandler(InjectionCache)`: Creates a FieldHandler with ArtemisFieldResolver
* `FieldHandler(InjectionCache, Map<String, Object>)`: Creates an FieldHandler with ArtemisFieldResolver and WiredFieldResolver, the latter instansiated with the provided injectables.
* `FieldHandler(InjectionCache, Bag<FieldResolver>)`: Creates a FieldHander with the provided resolvers. Note: For world-injection to work correctly, the bag should contain ArtemisFieldResolver, or ArtemisFieldResolver  should be added via 'FieldHandler.addResolver' prior to calling `new World()`.

- [[FieldResolver]]
- [[Injection default implementation]]