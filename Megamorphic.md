### Summary

It is very costly for the JVM to call megamorphic methods like `EntityProcessingSystem#process(Entity)`. By performing an extra compile step you can decrease Artemis overhead by up to 30%.

### Background

Copy @Junkdog's stuff here from https://github.com/junkdog/artemis-odb/issues/123 