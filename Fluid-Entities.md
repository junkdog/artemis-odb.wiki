Feature currently under development for `2.1.0`, get it here [#460](https://github.com/junkdog/artemis-odb/pull/460)

The Fluid Entity API provides a convenient way to assemble and interact with your entities, making code less verbose, improving readability.

```java
  E(entityId)
      .tag("boss")
      .groups("enemy", "treasure")
      .pos(10,10)
      .animSprite("junkdog")
      .animLayer(1000)
      .invisible(true);
```


- [[Quick introduction|Fluid Entity Introduction]]
- [[Getting Started|Fluid Entity Build]] ([[Maven|Fluid-Entity-Maven]] | [[Gradle|Fluid-Entity-Gradle]])
- [[Basic API overview|Fluid Entity Interface]]
- [[Convenience API overview|Fluid Entity Convenience Interface]]

FAQ
- [[What components/fields will be exposed?|Fluid Entity Scanner Workings]]
- [[How are component/field naming clashes resolved?|Fluid Entity Ambiguity]]
- [[What if I want to move away from fluid API?|Fluid Api Brexit]]
- [[Using in library AND game?|Fluid Api In Library]]
- [[How can I have multiple different fluid interfaces?|Fluid Api In Library]]
- [[GWT Support?|Fluid Api GWT]]