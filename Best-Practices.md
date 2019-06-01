## Entities

- Use `int` entities and API calls, instead of the legacy `Entity` API calls.

## Components

- Avoid logic in components, use [[entity systems|EntitySystem]] instead.
- Strive for reusability in your components.
  - Limit the amount of fields to the smallest amount possible. A component with position, rotation, sprite hurts re usability.
  - Avoid repeating the same information across multiple components.
- Strive for primitives, strings and simple data as component fields. This is easier to persist and network.
- Use entity references judiciously. They go stale when you delete them elsewhere and cause bugs.
    - Consider letting [[odb manage entity references|https://github.com/junkdog/artemis-odb/wiki/EntityLinkManager]] for you.
    - Consider referring to entities via identifiers like [[tag|TagManager]] or [[group|GroupManager]]. 
    - Or manage the references via a system or manager by listening in on the EntitySubscription.
- Prefer component mappers over [[Entity-Transmuter]].
- Use [[prefabs]] or [[Entity-Transmuter]] for high volume creation of entities, like particles.
- Consider using [[IDE Code Templates]] for adding component mappers quickly.
- You'll be typing component names a lot, avoid the `Component` class name suffix.
- Mark components with unserializable information with `@Transient`.