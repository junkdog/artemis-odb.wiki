A system is typically an implementation that iteratively operates on a group of entities that share common components (typically [[EntityProcessingSystem]]), or just general game logic (typically [[VoidEntitySystem]]).

#### When?

For an active process you need to model, or stepping over entities that match a certain [[profile|Aspect]], implement an [[EntityProcessingSystem]], `EntitySystem`, or any of the other systems.

If you need to serve or organize objects and assets (components, entities, fonts, graphics, sounds), use [[managers|Manager]] instead. 

Utility methods can be implemented as either managers or [[Base entity systems|BaseSystem]].

### How?

#### Implement

  * [[BaseSystem]] - Blank, invoked by `world.process()`
    * [[EntitySystem]] - Subscribe to [[matching entities|Aspect]].
      * [[EntityProcessingSystem]] - Run operation on [[matching entities|Aspect]].
        * [[IntervalEntityProcessingSystem]] - .. with fixed interval.
        * [[DelayedEntityProcessingSystem]] - .. with varied interval.

#### Register

See [[World]] how to register systems.

### Details

#### Order of operation

Your registered systems are called in the order you added them to the world.

#### <a id="InterSystemCommunication"></a>Inter-system communication

Systems can communicate with other systems. Retrieve other systems via [[@Wire]]. You can define whatever methods you deem necessary for inter-system communication.

Manually initialize aspects of your system by overriding the Initialize method.

#### Skip processing

Override ```checkProcessing``` to return false if you want to skip the system during processing.

#### <a id="Events"></a>Entity notifications

You can override added and removed methods in each system. There you will be notified about entities that were either added into or removed from the system.