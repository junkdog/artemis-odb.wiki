### Bytecode weaving

Enable optional performance boost by [[expanding your build process|Weave-Automation]] with weaving functionality.

These features are minimally invasive, will degrade gracefully, and can be enabled/disabled with a toggle.

- [[Get started with weaving|Weave-Automation]]
- Features
  - [[Hotspot Optimization]]: decrease overhead by up to 30% in most scenarios.
  - [Component Pooling](https://github.com/junkdog/artemis-odb/wiki/%40PooledWeaver): recycle component instances to  mitigate garbage collection stutter with `@PooledWeaver`.
  - [[EntityLinkManager]]: Replaces reflection code with optimized bytecode.  Always enabled by plugin.
  - [[System Profiling|@Profile]]: inject custom logging classes into your entity systems with `@Profile`. It is probably better to integrate profiling into a custom [SystemInvocationStrategy](http://junkdog.github.io/javadoc/artemis-odb/2.2.0/com/artemis/SystemInvocationStrategy.html).
