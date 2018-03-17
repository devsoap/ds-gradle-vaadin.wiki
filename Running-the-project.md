The plugin does not come with a project runner so to run the project you will need to add a third-party runner to the project. On this page are listed some common options:

# Gretty

This is one of the most popular runners available. To add it you just need to apply their plugin.
```
plugins {
    id "org.akhikhl.gretty" version "2.0.0"
}
```
Once you have added the plugin you can run the project by running the ``appRun`` task:
```
gradle appRun
```