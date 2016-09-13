## How does it work?

1. You split your components and systems in different build modules
2. You add the odb fluid maven or gradle plugin to your system build process.
3. The plugin collects all components on your classpath and generates a fluid interface for them. _(The plugin parses classes, NOT source code)_
4. You add `SuperMapper` as the first system to your world (or before the first system using `E(entityId).`.
5. Done! You can now [[start using `E(id).` within your systems|Fluid-Entity-Interface]].

## Maven & Gradle

- [[Maven instructions|Fluid Entity Maven]]
- [[Gradle instructions|Fluid Entity Gradle]]

## Other?

Only Gradle and Maven are supported at this time. You can try writing a plugin, which is beyond the scope of the wiki.