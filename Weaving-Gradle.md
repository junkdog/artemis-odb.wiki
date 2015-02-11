## Gradle 
`1.7.1+`

### Basics

Gradle is a bit more involved. It operates in place on .class files, you will have to hook the `weave` task somewhere in your build process. See next chapter for a concrete example.

1. Add plugin dependency to your build script `classpath "net.onedaybeard.artemis:artemis-odb-gradle-plugin:0.9.0"`.
2. Apply the plugin `apply plugin: "artemis"`
3. Specify classes folder with `Weave.classesDir`
4. Use `weave.dependsOn` to have it run somewhere after building.
5. (Optional) make your final build step depend on weave (lastTask.dependsOn weave).

```groovy
weave {
    classesDir = sourceSets.main.output.classesDir
    dependsOn build
    enableArtemisPlugin = true
    enablePooledWeaving = true
    ideFriendlyPacking = true
    optimizeEntitySystems = true
}
```

See https://github.com/DaanVanYperen/libgdx-artemis-quickstart for an example.
