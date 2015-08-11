Managers sit on the sidelines and help you manage and organize your entities.

### When?

Managers are used to resolve, manage and organize objects and assets (fonts, graphics, sounds, but also components, entities) during their lifetime. While Managers can observe entity events, they do not tick during world processing and as such are mostly reactive or passive.

If you have an active process you need to model, or If you need to step over entities that match a certain [[component profile|Aspect]], use one of the available [[EntitySystems|EntitySystem]] instead.

### Overview

 * Optional
   * [[GroupManager]] - group membership of entities
   * [[TagManager]] - resolve entities by unique name
   * [[TeamManager]] - player membership of teams
   * [[PlayerManager]] - player ownership of entities
   * [[UUidEntityManager]] - Provide entities with a UUID
 * Default
   * **[[ComponentManager]]**: Component lifecycle
   * **[[EntityManager]]**: Entity lifecycle and composition
   * **[[AspectSubscriptionManager]]**: Active [[Aspect]] matching entity subscription lists.

Register with [[WorldConfiguration#setManager|WorldConfiguration]] before passing it to [[World]].

### <a id="Events"></a>Events

Managers are informed of entity lifecycle changes in the [[world]]. `added()`, `changed()`, `deleted()`.