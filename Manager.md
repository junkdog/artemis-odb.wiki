Managers sit on the sidelines and help you manage and organize your entities. There are two primary managers that are core to Artemis, they are the [[EntityManager]] and [[ComponentManager]]. 

Artemis-odb provides optional managers that can be added into your world instance to provide extra functionality.
 * [[GroupManager]] - Assign entities to one or more groups.
 * [[TagManager]] - Uniquely identify entities with via distinct string tags.
 * [[TeamManager]] - Assign entities to teams. 
 * [[PlayerManager]] - Assign entities to players.
 * [[UUidEntityManager]] - Provide entities with a UUID.

### <a id="Events"></a>Events

All managers implement the EntityObserver interface, which means they receive events like added(), changed(), deleted(), disabled() or enabled(). Adding a manager into the world automatically makes it a listener for those events.