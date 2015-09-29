Like [[IteratingSystem]], but uses `Entity` reference instead of `int`.

This system exists as a convenience for users migrating from other Artemis clones or older versions of odb. We recommend using the `int` systems over the `Entity` variants. `int` systems perform a lot better.