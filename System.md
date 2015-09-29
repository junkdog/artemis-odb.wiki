Systems encapsulate game logic, typically operating on a family of entities.

- [[Creating a system]]
  - [[System types]]
- [[Interaction between systems]]

#### Skip processing

Override ```checkProcessing``` to return false if you want to skip the system during processing.

#### Entity notifications

You can override `inserted` and `removed` methods in [[EntitySystem]] and derived classes. There you will be notified about entity changes.