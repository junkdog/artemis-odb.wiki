Processes entities one at a time.

#### <a id="ExecutionFlow"></a>Execution flow

Upon calling ```world.process()```, your systems are processed in sequence. Override the following methods in your EntityProcessingSystem to integrate your game logic.

* ```Initialize()``` - Manually initialize your system. (Use [[@Wire]] instead!)
* ```Begin()``` - Called before the entities are processed.
* ```process(Entity e)``` - Called for every [[Aspect]] matching entity.
* ```End()``` - Called after the entities have been processed.
