## artemis-odb-orion

An Actions mini-DSL for [artemis-odb](https://github.com/junkdog/artemis-odb)
entities, built on top of [libgdx](https://github.com/libgdx/libgdx). Inspired by similar
Actions APIs, especially that of libgdx. <br/>Alternatively see [[artemis-odb-contrib alternative to orion|https://github.com/DaanVanYperen/artemis-odb-contrib/wiki/Operations-Plugin]].

Provides a core collection of operations, and a simple-to-use framework for building
custom, project-specific operations.

Code ends up looking something like:
```java
Entity e = ...
sequence(
    parallel(
        sequence(
            moveTo(xy(x, y)), // project-specific
            moveBy(xy(0, type.size)), // project-specific
            moveBy(xy(0, -type.size), seconds(.6f), bounceOut)
        ),
        sequence(
            sizeTo(xy(-1, 0)), // project-specific
            delay(seconds(.2f)),
            sizeTo(xy(-1, type.size), seconds(.4f), swing)
        )
    ),
    sendEvent(POPUP_ANIMATION_DONE) // project-specific
).register(e);
```

You can find [[artemis-odb-orion|https://github.com/FEOMedia/artemis-odb-orion]] on github.
