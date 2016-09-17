What will the fluid interface expose?

1. All subclasses of `com.artemis.Component` found by the plugin on the compile time path. This includes third party jars! See [[@Fluid]] annotation how to explicitly exclude.
  1. All public fields
  1. All public setters
  1. All public getters
  1. All public methods