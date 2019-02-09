By default the plugin does not add any dependencies to the project but it provides helpers to allow you to easily add dependencies without needing to know too much of the details. This way you can, if you want to, define the dependencies fully yourself.

## Vaadin version

To set the Vaadin version to use in the project you should use the ``vaadin.version`` property. If the property is not set then the latest Vaadin 12 stable version will be used.
```
vaadin {
   version '12.0.0'
}
```
> NOTE: IF YOU DO SET THE VERSION, THEN IT NEEDS TO BE SET **BEFORE** CALLING ANY OF THE DEPENDENCY METHODS BELOW!


## Automatically configuring the repositories and dependencies

The easiest way to add all necessary repositories and dependencies is calling the ``autoconfigure()``-method of the plugin. After that you will have everything you need. By using ``autoconfigure`` the project uses the Lumo theme.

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
  implementation vaadin.bom()
  implementation vaadin.core()
}
```

### Platform dependencies

Vaadin provides a set of dependencies bundled into a platform that provides you with all official Vaadin components including commercial ones. The platform does not by default come with a theme, so you will need to select one.
```
dependencies {
  implementation vaadin.bom()
  implementation vaadin.platform()
  implementation vaadin.lumoTheme()
}
```

### Theme dependencies 
Vaadin comes with two base themes; **Lumo** and **Material**. Unless you are using ``autoconfigure`` you will need to select one of the themes by including their dependencies. You can do that by using the following helpers:
```
dependencies {
  implementation vaadin.lumoTheme()
  // Or
  implementation vaadin.materialTheme()
}
```

### Adding dependencies one-by-one

If you don't want to add the grouped dependencies but instead add the dependencies one-by-one, you can also do that.
```
dependencies {
   implementation vaadin.bom()
   implementation vaadin.core()
   implementation vaadin.lumoTheme()
   implementation vaadin.dependency('ordered-layout-flow')
   implementation vaadin.dependency('button-flow')
}
```
> Always add the BOM configuration if you are not using ``autoconfigure``. That will ensure the transitive dependency version are correct.
