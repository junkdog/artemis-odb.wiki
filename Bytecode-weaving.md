Artemis-odb can be augmented through bytecode instrumentation and weaving to provide extra performance, benchmarking and a project overview. 

These facilities are provided via the maven plugin, gradle plugin and the [[Command Line Tool]]. Annotations are commonly used for more granular control, but no other considerations, code-wise, are required in order to use these features.

The bytecode weaving features are applied at compilation time. Runtime transformations are not supported.

#### Performance
- [[Optimizing Entity Systems]], decreasing Artemis' overhead by 25-30% in most scenarios.
- Transmute vanilla component types
  - [@PackedWeaver](https://github.com/junkdog/artemis-odb/wiki/Packed-Weaver) allocates components contiguously in memory.
  - [@PooledWeaver](https://github.com/junkdog/artemis-odb/wiki/Pooled-Weaver) recycle object instances to mitigate garbage collection stutter.

#### Information
- Generate a project overview with the [[Component Dependency Matrix]].
- Inject custom logging classes into entity systems with [[@Profile]].
