This system has an no aspect and therefore processes no entities, but it still gets invoked. You can use this system if you need to execute some game logic and not have to concern yourself about aspects or entities.

#### <a id="ExecutionFlow"></a>Execution flow

Upon calling ```world.process()```, your systems are processed in sequence. Override the following methods to integrate your game logic.

* ```initialize()``` - Manual initialization of your system, typically things not covered by [[dependency injection|@Wire]].
* ```processSystem()``` - Called once per cycle.