### Bytecode weaving

Enable optional performance boost by [[expanding your build process|Weave-Automation]] with weaving functionality.

Most of these features are minimally invasive and can be enabled/disabled with a toggle.

#### Performance
- [[Hotspot Optimization]], decreasing Artemis' overhead by 25-30% in most scenarios.
- Transmute vanilla component types
  - [@PackedWeaver](https://github.com/junkdog/artemis-odb/wiki/Packed-Weaver) allocates components contiguously in memory.
  - [@PooledWeaver](https://github.com/junkdog/artemis-odb/wiki/Pooled-Weaver) recycle object instances to mitigate garbage collection stutter.

#### Other
- [[@Profile]] injects custom logging classes into your entity systems.
- [[Component Dependency Matrix]] generates a convenient project overview.