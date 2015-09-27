WIP

### 

1.0.0 brings back entity references by popular request. You can now choose between entity references or entity `int` identifiers. You can mix and match as required.

#### Upgrade to Entity reference systems

Convenience. 

| Before | After | 
|--------|-------|
| `#inserted(int entityId)` | `#inserted(Entity entity)` |
| `#removed(int entityId)` | `#removed(Entity entity)` |

#### Upgrade to `int` systems

Sit closer to the metal.  Significant performance benefit. Slightly more verbose. 

| Before | After | 
|--------|-------|
| `extends EntitySystem` |  `extend BaseEntitySystem` |
