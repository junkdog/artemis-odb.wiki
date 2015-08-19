Processes entities one at a time. Note that, differently from [[EntitySystem]], you do not override `processSystem` but `process`.

#### <a id="ExecutionFlow"></a>Execution flow

Upon calling ```world.process()```, your systems are processed in sequence. Override the following methods in your EntityProcessingSystem to integrate your game logic.

* ```initialize()``` - Manually initialize your system. (Use [[@Wire]] instead!)
* ```begin()``` - Called before the entities are processed.
* ```process(Entity e)``` - Called for every [[Aspect]] matching entity.
* ```end()``` - Called after the entities have been processed.
* ```inserted(int entityId)``` - Called when a matching entity has been created (or the matching components added).
* ```removed(int entityId)``` - Called when a matching entity has been deleted (or the matching components removed).