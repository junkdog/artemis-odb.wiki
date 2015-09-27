WIP

### 

1.0.0 is a major release, with substantial changes to API. 
 
1.0.0 brings back entity references by popular request. You can now choose between entity references or entity `int` identifiers. You can mix and match as required.

#### Migrate System with `int` support

Sit closer to the metal.  Significant performance benefit. Slightly more verbose. Use this if not certain.

| Before | After | 
|--------|-------|
| `extends EntitySystem` |  `extend BaseEntitySystem` |

#### Migrate System with `Entity` support

Convenience. 

| Before | After | 
|--------|-------|
| `#inserted(int entityId)` | `#inserted(Entity entity)` |
| `#removed(int entityId)` | `#removed(Entity entity)` |

#### Migrate Manager

Extending `Manager` is now supported but discouraged. When possible, port any implementations to `IterationSystem` using `Aspect.all()` or `BaseSystem`. 

Register your manager with `world#setSystem(manager)`