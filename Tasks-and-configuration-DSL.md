### Configuration
```
vaadin {
   version '10.+'  // Vaadin version to use
}

vaadin.autoconfigure() // Automatically configure the repositories and dependencies

repositories {
   vaadin.repositories() // Includes all stable repositories  
   vaadin.prereleases()  // Pre-release repository  
   vaadin.snapshots()    // Snapshot repository
   vaadin.addons()       // Addons repository
}

dependencies {
   <configuration> vaadin.core()          // Vaadin core dependencies
   <configuration> vaadin.platform()      // Vaadin platform dependencies
   <configuration> vaadin.bom()           // Vaadin Bill-of-Materials dependency
   <configuration> vaadin.dependency(..)  // Adds a single vaadin-* dependency
}

```


### Tasks

#### vaadinCreateProject 
Create a new Vaadin project
```
Usage: gradle vaadinCreateProject [ARGS]

Optional arguments:
  --name          Project name
  --package:      Base package for the project
  --baseTheme:    The base theme to use, can be either 'lumo' or 'material'
```

