## Fluid exit strategy

Since the plugin just generates source files you can just:

1. Copy the sources over to your main source root.
 - maven: `<module>/target/generated-sources/fluid/` 
 - gradle: `<module>/build/generated-sources-fluid/`
1. Remove the plugin
