## Basic concepts

A short introduction to the basic concepts in artemis-odb in a nutshell.

### Entity Component System (ECS)

ECS is an architectural pattern that attempts to solve the issues with deep and wide hierarchies. It separates data from behavior and prefers composition over inheritance. It is considered to make code easier to extend and maintain. This has several other [[advantages|benefits]]. Read more about ECS [[here|Introduction-to-Entity-Systems]].

### Artemis-odb

Artemis is a high performance Entity System framework for games, written in Java, and is a framework to manage entities in a game world. It is inspired by [Entity Systems are the future of MMORPG](http://t-machine.org/index.php/2007/09/03/entity-systems-are-the-future-of-mmog-development-part-1/) blog series by Adam Martin. We also borrowed ideas from Ted Brown who implemented a [simple high-performance Entity System in Processing](http://www.openprocessing.org/visuals/?visualID=18023) based on Adam Martin's blog.

### World

World is an isolated container for all entities, systems and components.

![](https://user-images.githubusercontent.com/6305602/58385795-3aff4100-7ff6-11e9-8b69-cf2114015ece.png)

### Entity

Entities are unique identifiers, and solely the sum of its related components. Entities have no data or behavior by themselves. 

### Component

Components are minimal, pure data classes that are plugged into entities to support some behavior. Components give entities data. A component itself implements no behavior.

### Aspect

Aspects define a component pattern, allowing match entities with certain entities.

### System 

Systems run continuously and iterate over entities that match a certain Aspect. Systems give entities behavior. System read and write the state of components, resulting in behavior.

Artemis-odb allows systems to be used as a natural extension point for your game logic with `BaseSystem`.

### ComponentMapper

ComponentMappers provide high performance component access and mutation from within a System.