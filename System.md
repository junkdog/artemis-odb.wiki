Systems encapsulate game logic, typically operating on a family of entities.

- [[System types]]
- [[Creating a system]]
- [[Interaction between systems]]

Register with [[WorldConfiguration#setSystem|WorldConfiguration]] before passing it to [[World]].

### Good to know

#### Order of operation

Your registered systems are called in the order added to [[WorldConfiguration]].

#### <a id="InterSystemCommunication"></a>Inter-system communication

Systems can access other systems. Like all odb-native types Systems get injected automatically into your `System`. 

```java
public MySystem extends ... {
   MyOtherSystem myOtherSystem; // automatically injected.
}
```

See [[@Wire]] for details.

#### Skip processing

Override ```checkProcessing``` to return false if you want to skip the system during processing.

#### Entity notifications

You can override `inserted` and `removed` methods in [[EntitySystem]] and derived classes. There you will be notified about entity changes.