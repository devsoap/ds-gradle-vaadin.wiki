By default the plugin does not add any dependencies to the project but it provides helpers to allow you to easily add dependencies without needing to know too much of the details. This way you can, if you want to, define the dependencies fully yourself.

## Vaadin version

To set the Vaadin version to use in the project you should use the ``vaadin.version`` property. If the property is not set then the latest Vaadin 10 stable version will be used.
```
vaadin {
   version '10.0.0.beta2'
}
```
> NOTE: IF YOU DO SET THE VERSION, THEN IT NEEDS TO BE SET **BEFORE** CALLING ANY OF THE DEPENDENCY METHODS BELOW!


## Automatically configuring the repositories and dependencies

The easiest way to add all necessary repositories and dependencies is calling the ``autoconfigure()``-method of the plugin. After that you will have everyting you need.

```groovy
vaadin.autoconfigure()
```
If you want more fine-graned control in what gets included then read below.

## Repositories

The plugin provides you with easy access to both the snapshot and pre-release Vaadin repositories if you want to get the bleeding edge Vaadin artifacts. 

All Vaadin Maven repositories can be added in one go with:

```groovy
repositories {
  vaadin.repositories()
}
```

You can also add them one-by-one if you don't want to have them all included:
```groovy
repositories {
  // Add the pre-release repository
  vaadin.prereleases()
  // Add the snapshot repository
  vaadin.snapshots()
  // Add the addons repository
  vaadin.addons()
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
  compile vaadin.bom()
  compile vaadin.core()
}
```

### Platform dependencies

Vaadin provides a set of dependencies bundled into a platform that provides you with all official Vaadin components including commercial ones.
```
dependencies {
  compile vaadin.bom()
  compile vaadin.platform()
}
```

### Adding dependencies one-by-one

If you don't want to add the grouped dependencies but instead add the dependencies one-by-one, you can also do that.
```
dependencies {
   compile vaadin.bom()
   compile vaadin.dependency('core', false)
   compile vaadin.dependency('lumo-theme', false)
   compile vaadin.dependency('ordered-layout-flow', false)
   compile vaadin.dependency('button-flow', false)
}
```

> The reason you have to add them to the *compile*-configuration is so that when you enable production mode the plugin can unpack the dependencies. If you are not using production mode then you can also add them to the *implementation* configuration.

> Always add the BOM configuration if you are not using ``autoconfigure``. That will ensure the transitive dependency version are correct.
