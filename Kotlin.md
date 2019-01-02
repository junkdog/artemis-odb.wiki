### Kotlin support

Kotlin is a statically typed programming language that runs on the Java virtual machine.

Artemis-odb does not specifically support Kotlin. If you want to use Kotlin anyway, this page provides some Kotlin resources to get you started.

#### Resources

- [[Ore-infinium|https://github.com/sreich/ore-infinium]], Open Source multiplayer Terraria-inspired Sci-fi game, focused on technology, devices and researching. Written in Kotlin (JVM), LibGDX. Cross platform. 
- [[Hestia|https://github.com/hestia-rsps/hestia]], an open-source Kotlin game server.
- [[DigitalJumper|https://github.com/sf17k/digitaljumper]] game.

#### Known Issues
- The HTMl5 target requires java source and will not work with Kotlin.
- [[#541|https://github.com/junkdog/artemis-odb/issues/541]] `@EntityId` causes `ReflectionException: Illegal access to field`.
    - Can be solved by making fields public by adding `@JvmField`. See [[EntityLinkManager]], .