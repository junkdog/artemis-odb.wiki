# Customized injection
By default, the World injects dependencies as described for [[@Wire|@Wire]] during construction. This is done by an Injector registered with the WorldConfiguration. If greater control over how fields are injected, you can provide your own `Injector`, with a customized `FieldHandler`.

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

## FieldResolver
`FieldResolver` provides values for injection via the method `Object FieldResolver.resolve(Class<?>, Field)`. Implementations of FieldResolver have to ensure that the returned value is of correct type for the field. 

Returning null from the resolve method indicates to the 'FieldHandler' that the 'FieldResolver' was unable to provide a value, and that subsequent 'FieldResolver' should be used.

Returning any non-null value will terminate the resolution chain in the 'FieldHandler.resolve' method, and the FieldHandler will return the provided value to the callee of 'FieldHandler.resolve'.

### UseInjectionCache
If the FieldResolver implements `UseInjectionCache`, the UseInjectionCache.setCache(InjectionCache) method will be called on FieldResolver when the parent FieldHandler is initialized, prior to FieldResolver.initialized being called. This is useful if the FieldResolver needs access to the InjectionCache.

###ArtemisFieldResolver
Provides values for the following types from the World.
- [[Component mappers|ComponentMapper]]
- [[Entity systems|EntitySystem]]
- [[Managers|Manager]]
- [[Entity factories|EntityFactory]]

###WiredFieldResolver
Provides values for fields annotated with [[@Wire|@Wire]].


# Default implementation

## CachedInjector
Starting from version 0.11, `CachedInjector` is the default implementation of `Injector`. It is used when no other instance is provided via WorldConfiguration.setInjector(). The `CachedInjector` uses `InjectionCache` to cache all relevant class and field-information, to improve injection-performance for repeated access.

To resolve the values used for field-injection, the `CachedInjector` delegates to `FieldHandler`. If `FieldHandler` provides a non-null value for a field in a class eligible for injection (typically a class annotated with [[@Wire|@Wire]], then the value will be set for that field.

### 

### InjectionCache
The `InjectionCache` statically caches all relevant reflection-data needed to perform world-construction and object-injection, improving the performance of repeated calls to `new World()` and `World.inject()`. This provides significant reflection performance, especially on Android, where annotation-access is especially slow.

**Note:** Although the InjectionCache is instantiable, it is backed up by static field caches. Two instances of InjectionCache will use the same underlying data, so constructing new caches does not clear the cache. InjectionCache is *not* thread-safe.


