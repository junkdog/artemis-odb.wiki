# Getting started with weaving

Pick your project build automation tool:
- [[Maven|Weaving-Maven]]
- [[Gradle|Weaving-Gradle]]
- [[Other / Command Line Tool|Command Line Tool]]
- [[LibGDX example|Weaving-LibGDX]]

#### IDE Support

Most IDE editors are tightly coupled with the compiler. Eclipse tends to bail out once it notices that fields have gone missing, but still thinks that classes are trying to invoke those.

At the moment, it is recommended to only perform weaving when building the full project (ie, building from command line or similar).