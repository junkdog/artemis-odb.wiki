These are really the most important aspect of the framework. Entity Systems are meant to process certain [aspects](#Aspect) of entities, or entities possessing certain components.

#### <a id="ExecutionFlow"></a>Execution flow

Each system goes through a certain execution flow, from start to end. You can override methods like initialize, begin, and end to help you execute certain game logic.

Initialize is called first and only once, when you do World.initialize(). There you can create your ComponentMappers and look up managers or other systems.

Begin is called at the beginning of processing of the system, before the entities are processed.

End is called at the end of processing of the system, after the entities have been processed.

#### <a id="CheckForProcessing"></a>Check for processing

If you wish to disable your system for some reason, e.g. if it's a debugging system that is only supposed to display debugging information when enabled, you can override a method called checkProcessing, and make it return false, or true if you wish to enable it again.
<a id="CheckForProcessing"></a>
#### <a id="Events"></a>Events

You can override added and removed methods in each system. There you will be notified about entities that were either added into or removed from the system.

#### <a id="InterSystemCommunication"></a>Inter-system communication

Entities or components do not communicate between themselves, but systems can communicate with other systems. You can retrieve other systems within your system by using the World instance. You can define whatever methods you deem necessery for inter-system communication.

#### <a id="EntitySystemImplementations"></a>EntitySystem implementations

The framework comes with a three types of EntitySystem implementations, and for each of the three an implementation that processes a single entity a time, which is typically what you want to do most of the time.

### <a id="EntitySystem2"></a>EntitySystem

The most raw entity system. It should not typically be used, but you can create your own entity system handling by extending this. It is recommended that you use the other provided entity system implementations.

#### <a id="EntityProcessingSystem"></a>EntityProcessingSystem

Use this system as your default one. It will process entities one at a time.

### <a id="IntervalEntitySystem"></a>IntervalEntitySystem

A system that processes entities at a interval in milliseconds. If you wish to fine tune your game for optimal performance you can set some systems to be processed with a longer interval to save resources.

Typical usage would be a collision system, where you would only want to check for collisions every 100 milliseconds, or a physics system that can run at 10 millisecond intervals.

They can also be used at longer intervals, seconds or minutes, to do certain tasks, like checking for game state in multiplayer game, checking if the player has killed all the monsters, etc.

#### <a id="IntervalEntityProcessingSystem"></a>IntervalEntityProcessingSystem

This system will do the same as IntervalEntitySystem, but provides you with a way of processing a single entity at a time.

### <a id="DelayedEntityProcessingSystem"></a>DelayedEntityProcessingSystem

The purpose of this class is to allow systems to execute at varying intervals. An example system would be an ExpirationSystem, that deletes entities after a certain lifetime. Instead of running a system that decrements a timeLeft value for each entity, you can simply use this system to execute in a future at a time of the shortest lived entity, and then reset the system to run at a time in a future at a time of the shortest lived entity, etc.

Another example system would be an AnimationSystem. You know when you have to animate a certain entity, e.g. in 300 milliseconds. So you can set the system to run in 300 ms. to perform the animation. This will save CPU cycles in some scenarios.

There are three methods you must implement, processDelta(..) means you have to decrement the delta for the specified entity, getRemainingDelay(..) must return the delay that remains for the specified entity, and processExpired(..) will be called when an specified entity expires.

### <a id="VoidEntitySystem"></a>VoidEntitySystem

This system has an empty aspect so it processes no entities, but it still gets invoked. You can use this system if you need to execute some game logic and not have to concern yourself about aspects or entities.
