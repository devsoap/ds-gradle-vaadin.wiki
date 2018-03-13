# Dependency management

By default the plugin does not add any dependencies to the project but it provides helpers to allow you to easily add dependencies without needing to know too much of the details. This way you can, if you want to, define the dependencies fully yourself.

## Repositories

The plugin provides you with easy access to both the snapshot and pre-release Vaadin repositories if you want to get the bleeding edge Vaadin artifacts. 

The repositories can be added to the build in the following way:
```groovy
repositories {
  // Add the pre-release repository
  vaadin.prereleases()
  // Add the snapshot repository
  vaadin.snapshots()
}

```

## Dependencies

The plugin also provides easy access to include the most useful dependency requirements for a standard Vaadin project. 

In most cases you will only need to include **one** of the following to get a working project.

### Core dependencies

To add the least amount dependencies for creating a Vaadin project add the 'core' dependency. 

The core dependency only includes the framework and the basic open source components.
```
dependencies {
  implementation vaadin.core()
}
```

### Platform dependencies

Vaadin provides a set of dependencies bundled into a platform that provides you with all official Vaadin components including commercial ones.
```
dependencies {
  implementation vaadin.platform()
}
```