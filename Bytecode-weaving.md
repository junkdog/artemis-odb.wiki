### Bytecode weaving

Enable optional performance boost by [[expanding your build process|Weave-Automation]] with weaving functionality.

These features are minimally invasive, will degrade gracefully, and can be enabled/disabled with a toggle.

#### Performance
- [[Hotspot Optimization]]: decrease overhead by up to 30% in most scenarios.
- [Component Pooling](https://github.com/junkdog/artemis-odb/wiki/%40PooledWeaver): recycle component instances to mitigate garbage collection stutter with `@PooledWeaver`.
- __DEPRECATED__ [Struct Emulation](https://github.com/junkdog/artemis-odb/wiki/Packed-Weaver): Allocate components contiguously in memory with `@PackedWeaver`.

#### Other
- [[System Profiling|@Profile]]: inject custom logging classes into your entity systems with `@Profile`.