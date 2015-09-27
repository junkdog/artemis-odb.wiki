* We recommend using `int` entities instead of the `Entity` class.
* Small and focused components are easier to reuse.

> The advantage of having lightweight components is that it's usually more apparent what a system does by inspecting which components are included by the aspect. If I see a Position component, I know for certain that the system acts on coordinates. Otoh, a Sprite component - containing stuff like rotation, scaling, position, texture, alpha-modulation, size and whatnot - is much harder to tell at a glance what data the system specifically acts on.

* Place game logic into [[entity systems|EntitySystem]], never in Components.
* Avoid referencing assets and entities directly.
  * Entity references will go stale and cause bugs! Safely refer to entities via identifiers like [[uuid|UuidEntityManager]], [[tag|TagManager]] or [[group|GroupManager]]. 
  * Don't refer to assets directly, but use an identifier for easy persistence. Use a specialized [[entity system|EntitySystem]] to load and serve assets.
* Strive for `Serializable` components. It will make a move to persistence or networking a lot easier.
