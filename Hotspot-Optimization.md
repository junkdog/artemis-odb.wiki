### What is it?

This non invasive compile time operation optimizes away some costly hotspots in system invocation, decreasing Artemis overhead by up to 35%. 

<optimizeEntitySystems>true</optimizeEntitySystems>

### Summary

It is very costly for the JVM to call megamorphic methods like `EntityProcessingSystem#process(Entity)`. By performing an extra compile-time/post-compile step you can decrease Artemis overhead by 25-35%. Full benchmarks can be found at [junkdog/entity-system-benchmarks](https://github.com/junkdog/entity-system-benchmarks).

Normally, when invoking `World#process`, an `EntityProcessingSystem` is invoked as follows:
 1. `EntitySystem#process`: method is declared final so only one implementation - cheap for the JVM to call
 1. `EntitySystem#process` makes a call to abstract method `#processEntities`: since this one has several implementations, method invocation is much slower (10-20x is often cited, but regardless, it's much slower) - though it doesn't really matter since it's only called once per system and tick.
 1. `EntityProcessingSystem#processEntities` - the most common parent for concrete entity systems - declares `protected abstract void process(Entity e);`; as `EntityProcessingSystem#process(Entity)` is likely to be one of the most frequently executed methods AND has multiple implementations (one for each concrete entity processing system), the higher method invocation cost builds up
 1. In summary:
  - `EntitySystem#process`: monomorphic
  - `EntityProcessingSystem#processEntities`: megamorphic
  - `EntityProcessingSystem#process(Entity)`: megamorphic and invoked once per entity per system, every tick.

Ideally, we'd like to get rid of the expensive call to `EntityProcessingSystem#process(Entity)`, 

#### Practical
- Scans all classes, looking for those directly extending EntityProcessingSystem
- Replaces super class: `s/EntityProcessingSystem/EntitySystem`
- Injects [processEntities](https://github.com/junkdog/artemis-odb/blob/7b0892b8931988c68bad0ed97320bed139ac5a7f/artemis/src/main/java/com/artemis/systems/EntityProcessingSystem.java#L43), copied from EntityProcessingSystem. Method is already megamorphic, so it doesn't affect performance noticeably if we add a few more.
- Rewrite `#process(Entity)` as a private method
  - Since `#process(Entity)` is only declared abstract in `EntityProcessingSystem`, we are no longer invoking a polymorphic method; ie, the method is now monomorphic.


> - what are the design constraints a user has to consider.

Currently, `#process(Entity)` becomes private (there seems to be a slight perf gain from invoking it as a private method, presumably the JVM can omit de-optimization guards in the generated assembly).

It will however be fixed before the issue is closed, probably with an annotation of some sort: so if one needs to invoke `#process` from an external class, it should be possible to control.

Also, doesn't work from the CLI tool yet, but it's coming.

> - android compatibility/benefits.

Compatible, though I haven't tested it. Not sure how aggressively dalvik JITs stuff or how it does its method dispatch. I'd like to think it'd improve performance, but needs testing.

> - Any other weaving goodness currently not advertised?

Nope, apart from making this work with GWT too, but it's further down the line. `@PackedWeaver` can likely be optimized without relying on bytecode manipulation.
