# Production Mode

Vaadin provides a special "Production mode" setting that allows you to support older browsers by compiling the code that is executed in the browser into a form that is understood by older browsers.

To enable production mode you will need to enable the following setting in your ``build.gradle``:
```
vaadin {
  productionMode = true
}
```

When you turn on production mode, all the components you have in your project that have a browser implementation will be extracted from your jars and then recompiled using front-end tools. 

To be able to do that the plugin will need to download those front-end tools using a front-end dependency manager, Yarn and Npm.

Once the tools have been downloaded, the plugin will scan through the components and create a manifest of all the components that should be included included in the resulting compilation result (bundle). 

Once the manifest is complete the plugin re-compiles the sources and finally includes any custom resources you might have in your webapp frontend directory into the result directory. 

# Troubleshooting

### Handling missing imports

If you run the application and get the following error message you might be missing some dependencies in your project:
```
Failed to find bundle 'frontend://_missing', specified in manifest 'frontend://vaadin-flow-bundle-manifest.json'. Remove file reference from the manifest to disable bundle usage or add the bundle to the path specified.
```

You can find the mentioned manifest file under ``/build/frontend/vaadin-flow-bundle-manifest.json``. Lookup the ``_missing`` property in that JSON file and you'll see what you are missing.

You can resolve this in two ways, either include the missing dependency in your project so that the compiler will find it, or exclude the dependency from the manifest by adding something like the following to your *build.gradle*:
```
vaadinTranspileDependencies {
    // Exclude missing Google Charts loader 
    bundleExcludes = ['https://www.gstatic.com/charts/loader.js']
}
```

### Handling extra imports

Sometimes you might be getting extra imports into your bundle you might want to remove to reduce the size of the bundle. In that case you can use the following to tweak the bundle imports in your *build.gradle*:
```
vaadinTranspileDependencies {
    importExcludes = [ /.*[\\\/]theme[\\\/]material[\\\/].*/ ]
}
```
The excludes are regexps that you can use to target unwanted imports.

### Javascript Heap Out Of Memory

When dealing with big applications with lots of client side dependencies you might hit the default limit of heap memory provided by Yarn to Node while transpiling the dependencies. 

In that case you can increase the amount of heap memory by adding the following to your build.gradle:
```
vaadinTranspileDependencies.yarnRunner.environment.put('NODE_OPTIONS', '--max-old-space-size=8192')
```