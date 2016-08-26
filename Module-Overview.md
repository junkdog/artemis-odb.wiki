### Supported Platforms

* [[Desktop|GettingStarted]]
* [[Android|GettingStarted]]
* Browser via [[GWT|GWT]]
* [[iOS|iOS]] via RoboVM

### Feature vs Platform

|                 |  ver  | desktop/android | gwt | ios |
|-----------------|-------|-----|-----|-----|
| `@Profile`      | 0.7.0 |  ✓  |  -  |  ✓  |
| `@PooledWeaver` | 0.5.0 |  ✓  |  -  |  ✓  |
| `@PackedWeaver` | 0.6.0 |  ✓ |  -  |  ✓  |
| Optimized ES    | 0.7.0 |  ✓  |  -  |  ✓  |
| EntityFactory   | 0.8.0 |  ✓  |  ✓  |  ✓  |
| CDM             | 0.6.0 |  ✓  |  ✓  |  ✓  |
| Multi-World     | 0.6.5 |  ✓  |  ✓  |  ✓  |
| Json Serialization | 0.11.0* |  ✓  |  ✓ |  ✓ |

? unknown, ✓ supported, X not supported, - ignored

*) GWT support was added in 0.13.0

### Feature vs Build Method

|                 |  ver  | cli | gradle | maven |
|-----------------|-------|-----|--------|-------|
| `@Profile`      | 0.7.0 |  ✓  |   ✓    |   ✓   |
| `@PooledWeaver` | 0.5.0 |  ✓  |   ✓    |   ✓   |
| ~~`@PackedWeaver`~~ | 0.6.0 - 1.4.0 |  ✓  |   ✓    |   ✓   |
| Optimized ES    | 0.7.0 |  ✓  |   ✓    |   ✓   |
| ~~`EntityFactory`~~ | 0.8.0 - 1.4.0 | N/A |   ✓    |   ✓   |
| CDM             | 0.6.0 |  ✓  |   ✓    |   ✓   |

✓ supported

**Note:** CLI tool only handles bytecode, the entity factories are created during
compilation.

### Modules

Only the core module is required.

| Module | Provides|
|--------|-------|
| **artemis** | [[Core functionality.|GettingStarted]] |
| **artemis-gwt** | [[Web platform support.|https://github.com/junkdog/artemis-odb/wiki/GWT]] |
|**artemis-maven** | [[Maven matrix and weaver support|Weave-Automation]]. |
|**artemis-gradle**| [[Gradle matrix and weaver support|Weave-Automation]]. |
|**artemis-json**| Json serialization of world state.
|**artemis-json-libgdx**| Json serialization of world state using libgdx json.
|**artemis-json-kryo**| Json serialization of world state using kryo (compact).
|**artemis-cli**| [[Commandline matrix and weaver support|Command-Line-Tool]]. |
|~~artemis-processor~~| Annotation processor for generating [[Entity Factories|EntityFactory]]. Retired since `1.4.0` |
|_artemis-weaver_| [[(Internal) Bytecode weaver.|Bytecode-weaving]] |
|_artemis-test_| (Internal) Integration tests. |
|_artemis-gwt-test_| (Internal) GWT Integration tests. |
