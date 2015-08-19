Systems encapsulate game logic, typically operating on a family of entities.

#### When?

For an active process you need to model, or stepping over entities that match a certain [[profile|Aspect]], implement an [[EntityProcessingSystem]], `EntitySystem`, or any of the other systems.

If you need to serve or organize objects and assets (components, entities, fonts, graphics, sounds), use [[managers|Manager]] instead. Utility methods can be implemented as either managers or [[Base entity systems|BaseSystem]].

### How?

Implement one of these:

  * [[BaseSystem]] - Blank, invoked by `world.process()`
    * [[EntitySystem]] - Subscribes to [[matching entities|Aspect]].
      * [[EntityProcessingSystem]] - Iterates over [[matching entities|Aspect]].
        * [[IntervalEntityProcessingSystem]] - .. with fixed interval.
        * [[DelayedEntityProcessingSystem]] - .. with varied interval.

Register with [[WorldConfiguration#setSystem|WorldConfiguration]] before passing it to [[World]].

### Good to know

#### Order of operation

Your registered systems are called in the order added to [[WorldConfiguration]].

#### <a id="InterSystemCommunication"></a>Inter-system communication

Systems can access other systems. Simply expose methods and use [[@Wire]].

#### Initializing your system

Override `#initialize()` to initialize your system, not your constructor. Initialize is called after dependency injection.

```java
class MySystem extends BaseSystem {
   @Override 
   public initialize() 
   {
      // custom initialization.
   }
}
```

#### Skip processing

Override ```checkProcessing``` to return false if you want to skip the system during processing.

#### <a id="Events"></a>Entity notifications

You can override `inserted` and `removed` methods in each system. There you will be notified about entity changes. See [[EntitySystem]] and derived classes.