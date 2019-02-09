### Configuration
```
vaadin {
   version '10.+'          // Vaadin version to use
   productionMode false    // Is the component built for production use
   baseTheme 'lumo'        // The base theme to use.
   submitStatistics false  // Allow sending statistics to Vaadin
}

vaadin.autoconfigure()     // Automatically configure the repositories and dependencies

repositories {
   vaadin.repositories()   // Includes all stable repositories  
   vaadin.prereleases()    // Pre-release repository  
   vaadin.snapshots()      // Snapshot repository
   vaadin.addons()         // Addons repository
}

dependencies {
   <configuration> vaadin.core()                 // Vaadin core dependencies
   <configuration> vaadin.platform()             // Vaadin platform dependencies
   <configuration> vaadin.bom()                  // Vaadin Bill-of-Materials dependency
   <configuration> vaadin.lumoTheme()            // Vaadin Lumo theme dependency
   <configuration> vaadin.materialTheme()        // Vaadin Material theme dependency
   <configuration> vaadin.springBoot()           // Vaadin Spring Boot dependency
   <configuration> vaadin.servletApi()           // Compatible Servlet API
   <configuration> vaadin.slf4j()                // Compatible SLF4J version
   <configuration> vaadin.groovy()               // Compatible Groovy version
   <configuration> vaadin.disableStatistics()    // Disable statistics dependendency (auto-applied when submitStatistics is set to false)
   <configuration> vaadin.dependency(..)         // Adds a single vaadin-* dependency
}

vaadinClientDependencies {
   compileFromSources false                  // Force compiling from sources even if only webjars are used in project
   <bower/yarn> <dependency name>[:version]  // Adds a client dependency
}

vaadinTranspileDependencies {
   bundleExcludes []                          // List of bundle excludes for excluding missing imports
   importExcludes []                          // List of exclude regex statements to exclude from bundle imports
}

vaadinAssembleClient {
   webappDir 'src/main/webapp'               // Web application directory from where the frontend is assembled.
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

#### vaadinCreateWebComponent 
Creates a new Web Component from a Bower/Yarn dependency
```
Usage: gradle vaadinCreateWebComponent [ARGS]

Optional arguments:
  --name          Component name
  --package:      Component Java package
  --tag:          HTML tag of the component
  --dependency:   Bower/Yarn dependency
```

#### vaadinCreateWebTemplate
Creates a new Polymer Web Template
```
Usage: gradle vaadinCreateWebComponent [ARGS]

Optional arguments:
  --name          Component name
  --package:      Component Java package
  --tag:          HTML tag of the component
```

#### vaadinCreateComponent
Creates a new Flow component
```
Usage: gradle vaadinCreateComponent [ARGS]

Optional arguments:
  --name          Component name
  --package:      Component Java package
  --tag:          HTML tag of the component
```

#### vaadinCreateComposite
Creates a new Vaadin Flow server side composite component
```
Usage: gradle vaadinCreateComponent [ARGS]

Optional arguments:
  --name          Component name
  --package:      Component Java package
  --baseClass:    Base class the component inherits from
```


