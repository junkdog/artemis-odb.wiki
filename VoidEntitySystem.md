This system has an empty aspect so it processes no entities, but it still gets invoked. You can use this system if you need to execute some game logic and not have to concern yourself about aspects or entities.

#### <a id="ExecutionFlow"></a>Execution flow

Upon calling ```world.process()```, your systems are processed in sequence. Override the following methods in your VoidEntitySystem to integrate your game logic.

* ```Initialize()``` - Manually initialize your system. (Use [[@Wire]] instead!)
* ```processSystem()``` - Called once per cycle.