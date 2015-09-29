### System types

| Class | Extend when you want to     |
|-------|-----------------------------|
| **int** |                       |
| [[IteratingSystem]] |  Process a subset of entities each tick. |
| [[BaseEntitySystem]] | Track a subset of entities, write your own sort/iterate yourself. |
| [[IntervalIteratingSystem]] |  Process a subset of entities every x ticks. |
| [[DelayedIteratingSystem]] | Track cooldown per entity, processing entity when its timer runs out. |
| **Entity** |                       |
| [[EntityProcessingSystem]] |  Process a subset of entities each tick. |
| [[EntitySystem]] | Track a subset of entities, write your own sort/iterate yourself. |
| [[IntervalEntityProcessingSystem]] |  Process a subset of entities every x ticks. |
| [[DelayedEntityProcessingSystem]] | Track cooldown per entity, processing entity when its timer runs out. 
| **other** |                       |
| [[BaseSystem]] | A completely customizable system or manager. |