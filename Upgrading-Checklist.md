## Upgrading to 0.7

0.7 has not been released yet.

All deprecated methods will be removed in 1.0.0.

### Entity Lifecycle Management

**Deprecated:**
 - `Entity#createComponent(..)` -> `entity.edit().create(..)`
 - `Entity#addComponent(..)` -> `entity.edit().add(..)`
 - `Entity#removeComponent(..)` -> `entity.edit().remove(..)`
 - `Entity#changedInWorld()` -> remove, handled automatically.
 - `Entity#addToWorld()` -> remove, handled automatically.
 - 'World#changedEntity(..) -> internally tracked by artemis now.
 - 'World#deleteEntity(..) -> invoke {Entity#deleteFromWorld(). EntityEdit#deleteEntity()
 - '@Mapper' -> use [[@Wire]] instead (valid on fields and methods).

## Entity Enable/Disable

Due to performance improvements we will be moving away from enable/disable as a separate mechanic. Instead, create a component to track enable/disable state.

**Deprecated:**
 - `Entity#isEnabled()` -> 
 - `Entity#enabled(..)` -> create your own components to track state.
 - 'EntityObserver#disabled(..) -> create your own components to track state
 - 'EntityObserver#enabled(..) -> create your own components to track state
 - 'World#disable(..) -> create your own components to track state
 - 'World#enable(..) -> create your own components to track state

## Reflection changes

Improved GWT reflection support. We now follow LibGDX naming conventions.

**Deprecated**
 - `ClassReflection#getAnnotation`  -> `ClassReflection:getDeclaredAnnotation` This returns a cross platform Annotation class, use `Annotation#getAnnotation(..)` to unwrap it.
 - `ClassReflection#hasAnnotation`  -> `ClassReflection:isAnnotationPresent` 
 - Same goes for `Field` and `Method` wrappers.