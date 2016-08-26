WIP

### Upgrading from older versions to odb `2.0.0`

2.0.0 is a rework with minimal API impact. Porting should be relatively easy, unless you use entity factories. If you get stuck hop on [gitter](https://gitter.im/junkdog/artemis-odb) for help.

#### checklist

- [ ] Replace `ComponentMapper#getSafe` with `ComponentMapper#get()`, which is now safe.
- [ ] Replace `Entity#edit().deleteEntity()` with `World.deleteEntity(entity)`.
- [ ] Migrate away from `EntityFactories`, see [#428](https://github.com/junkdog/artemis-odb/issues/427#issuecomment-217629020). Consider using [[entity deserialization]] instead.
- [ ] Remove usages of `PackedComponent` and `@PackedWeaver`. They had no benefit.
- [ ] Add public no-arg constructor to all components.
- [ ] maven/gradle/ide dependencies:
      - Remove dependency 'artemis-odb-processor', no longer needed.
      - Include `artemis-odb-serializer` if using any serialization.
- [ ] Consider impact of :
      - All systems are first injected, after which all systems are initialized. Previously,
        each system was injected/initialized at the same time.
      - Calling `BaseSystem#process` will now run the system, even if `setEnabled(false)`
        has been called. `SystemInvocationStrategy` now tracks which systems are enabled/disabled.
- [ ] Update custom implementations of `SystemInvocationStrategy`.
    - bag-of-systems now stored as a field, instead of being passed as a parameter
      to `InvocationStrategy::process`
    - `InvocationStrategy::updateEntityStates` must be called before processing the first system.
    - Make `SystemInvocationStrategy` responsible for skipping disabled systems.

### Notable new features

- Odb managed entity references [EntityLinkManager](https://github.com/junkdog/artemis-odb/wiki/EntityLinkManager), automating cleanup, react on state changes.
- Extend the lifecycle of component types [@DelayedComponentRemoval][dcr].
- Keep multi-subscription systems cleaner with [@AspectDescriptor][aspectd].
- [kryo serializer][kryo] thanks to [piotr-j](https://github.com/piotr-j).

 [aspectd]: https://github.com/junkdog/artemis-odb/wiki/Annotations#aspectdescriptor
 [dcr]: https://github.com/junkdog/artemis-odb/wiki/Annotations#delayedcomponentremoval
 [kryo]: https://github.com/junkdog/artemis-odb/wiki/Kryo-Serialization
 [benchmark]: https://gist.github.com/junkdog/fa28b1b9a8602090ddb717f1e3c9ce37
 [entityref]: https://github.com/junkdog/artemis-odb/wiki/Entity-References-and-Serialization
 [linklistener]: https://github.com/junkdog/artemis-odb/blob/master/artemis/src/main/java/com/artemis/link/LinkListener.java


