WIP

### Upgrading from older versions to odb `2.0.0`

2.0.0 consists of an engine rework that sticks close to the 1.0 API. Porting shouldn't be too difficult. If you get stuck hop on [gitter](https://gitter.im/junkdog/artemis-odb) for help.

#### Methods

| Before | After | 
|--------|-------|
| `Entity#edit().deleteEntity()` | `World.deleteEntity(entity)` |
| `ComponentMapper#getSafe()` | `ComponentMapper#get()` |
| `` | `` |