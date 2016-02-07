# What is an Entity System?

An entity system (also known as a Entity Component System) consists of three primary items:

* Components
  - A component simply holds a piece of data and does not contain any game logic.
    Your typical component will have fields for primitive values and data objects. 
* Entities
  - An entity is a collection of components.
* Systems
  - A system is typically an implementation that iteratively operates on a group
    of entities that share a specific set of components.

##  Can you give me an example?

Let's take a simple platform game where you have characters that move around.  In this
hypothetical example, you'll need ways of dealing with the character's game physics, drawing
the character, and driving how the character moves.  To build this, we could start with
the following components:

* Motion, for driving how the character moves
* Spatial, for drawing how the character appears
* Physics, for maintaining physical information about the character for collision handling, applying physical forces, etc.
* PlayerInput, for defining player input

From this, we'd define a "player entity" and then add those components at run-time.

Next, we create systems to act on the various components.  Our systems could be:

* RenderSystem, which acts on any entities that contain Physics *and* Spatial components. We
utilize the Physics component to determine where in the physics space the character is.  We utilize
the Spatial component to determine how to draw the character.  If an entity does not have
both of these components, then it will NOT be processed by RenderSystem.

* MotionSystem, which acts on any entities that contain Physics *and* Motion components.  We
utilize the Motion component to determine what motion effects are applied to an entity (left,
right, jump, etc.)  We utilize the Physics component to apply forces to the entity based on
Motion.  As above, if an entity does not have both of these components, then it will not be
processed by MotionSystem.

* PlayerInputSystem, which acts on any entities that contain Motion *and* PlayerInput components.  The
player input component could contain info about whether the related input is "locally" or "remotely"
(via network or some other means) defined.  For a "local" player entity, keypresses
update the Motion component with information.  For a "remote" player entity, network 
commands update the Motion component with information.

An example flow of this architecture would be: local player presses the "move left" key.  PlayerInputSystem
executes and detects the keypress, updating the Motion component.  MotionSystem executes and
"sees" the Motion for the entity is to the left, applying a Physics force to the left.  The
RenderSystem executes and reads the current position of the entity, and draws it according to
the Spatial definition (which may include texture region / animation information).

## Ugh.  Seems like a lot of work.  Why not use standard OOP?

One of the advantages of the Entity System is that it helps decompose or compartmentalize
things.  You have code that operates on very specific things and does this regardless of
other components that the entity might have.  Further, it helps prevent from things degenerating
into the "blob" anti-pattern.  As the game architecture becomes more complex, you simply 
add or remove components without having to worry about massive refactoring.  

In a hierarchical approach, if two classes in very different places of the hierarchy tree require
commonality, they'll either need to be derived from the same super class which takes on the
shared qualities or copying and pasting will be required.  This is fine for shallow trees,
but games tend to evolve over time turning this into a potential chore. 

Decomposing the architecture using an entity system gives us a very easy
path for adding / extending / altering operation.  Let's say in our example above, we now wanted
to create some enemies.  Rather than deriving or cutting and pasting things, we create a new
component: EnemyAI.  We then create a new entity that consists of:

* Motion component
* Physics component
* Spatial component
* EnemyAI component

...and we create a new "EnemyAISystem" that operates on any entity with the EnemyAI, Physics,
and Motion components.  This system implements enemy behaviors that define when and how to move the
related entity, updating the Motion component in the process.

Our RenderSystem and MotionSystem will pick up new enemy entities with no further changes 
required.

## Further Reading

Some resources to get yourself familiarized with ECS:
* [Entity Systems Wiki](http://entity-systems.wikidot.com/game-design-for-es)
* [Entity Systems are the future of MMOG development - Part 1](http://t-machine.org/index.php/2007/09/03/entity-systems-are-the-future-of-mmog-development-part-1/) [Part 2](http://t-machine.org/index.php/2007/11/11/entity-systems-are-the-future-of-mmog-development-part-2/) [Part 3](http://t-machine.org/index.php/2007/12/22/entity-systems-are-the-future-of-mmog-development-part-3/) [Part 4](http://t-machine.org/index.php/2008/03/13/entity-systems-are-the-future-of-mmos-part-4/)
 [Part 5](http://t-machine.org/index.php/2009/10/26/entity-systems-are-the-future-of-mmos-part-5/)
* [Entity Systems: what makes good Components? good Entities?](http://t-machine.org/index.php/2012/03/16/entity-systems-what-makes-good-components-good-entities/)
* [Slick forums for Artemis](http://slick.ninjacave.com/forum/viewforum.php?f=28) (not specifically artemis-odb)
* [Role of systems in entity systems architecture](http://gamedev.stackexchange.com/questions/31473/role-of-systems-in-entity-systems-architecture/31491#31491)