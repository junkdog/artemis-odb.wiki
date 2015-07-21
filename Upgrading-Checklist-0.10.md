# Checklist

| Before | After | 
|--------|-------|
| `w.initialize()` | remove, part of `new World();` |
| `World w=new World();`<br/>`w.setSystem(new MySystem());`<br/>`w.setManager(new MyManager());`<br/>`w.initialize()` | `WorldConfiguration config=`<br/>`new WorldConfiguration()`<br/>`  .setSystem(new MySystem)`<br/>`  .setManager(new MyManager());`<br/>`World w = new World(setup);`
| `extends VoidEntitySystem` | `extends BaseSystem` |
| `EntitySystem` with `Aspect.getEmpty()` | extend `BaseSystem` instead |

see https://github.com/junkdog/artemis-odb/blob/master/CHANGELOG.md for all breaking changes.