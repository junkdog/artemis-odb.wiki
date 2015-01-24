### Bytecode weaving

Enable optional performance boost by [[expanding your build process|Weave-Automation]] with weaving functionality.

Most of these features are minimally invasive and can be enabled/disabled with a toggle.

#### Performance
- [[Hotspot Optimization]]: decrease Artemis' overhead by 25-30% in most scenarios.
- Transmute vanilla component types
  - [Struct Emulation](https://github.com/junkdog/artemis-odb/wiki/Packed-Weaver): Allocate components contiguously in memory with `@PackedWeaver`.
  - [Component Pooling](https://github.com/junkdog/artemis-odb/wiki/%40PooledWeaver): recycle component instances to mitigate garbage collection stutter with `@PooledWeaver`.

#### Other
- [[System Profiling|@Profile]]: inject custom logging classes into your entity systems with `@Profile`.
- [[Component Dependency Matrix]]: generate a convenient project overview.