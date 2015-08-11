Managers sit on the sidelines and help you manage and organize your entities.

### When?

Managers are used to resolve, manage and organize objects and assets (fonts, graphics, sounds, but also components, entities) during their lifetime. While Managers can observe entity events, they do not tick during world processing and as such are mostly reactive or passive.

If you have an active process you need to model, or If you need to step over entities that match a certain [[component profile|Aspect]], use one of the available [[EntitySystems|EntitySystem]] instead.

### Overview

 * Default
   * **[[ComponentManager]]**: Component lifecycle manager.
   * **[[EntityManager]]**: Entitiy lifecycle, and calculates compositionId:s from entity component anatomy.
   * **[[AspectSubscriptionManager]]**: On-demand active lists holding all entities matching an [[Aspect]]. Internally used by all EntitySystems.
 * Optional
   * [[GroupManager]] - Assign entities to one or more groups.
   * [[TagManager]] - Uniquely identify entities with via distinct string tags.
   * [[TeamManager]] - Assign players to teams. 
   * [[PlayerManager]] - Assign entities to players.
   * [[UUidEntityManager]] - Provide entities with a UUID.

### <a id="Events"></a>Events

Managers are informed of entity lifecycle changes in the [[world]]. `added()`, `changed()`, `deleted()`.