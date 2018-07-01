### What does production mode mean?

There are 2 production modes you should be aware of when developing a Vaadin application:

1. Production mode in terms of the application 
2. Production mode in terms of the Gradle plugin

To enable full production mode, both of them needs to be turned on.

#### 1. Application production mode

This is the production mode of the Vaadin application itself and most commonly set via a system property, servlet init-parameter or via the ``@VaadinServletConfiguration(productionMode = true)``-annotation.

When this is enabled then the Vaadin application will behave in the following manner:
* Debug window is turned off when appending ``?debug`` to the application URL
* Restarting application is turned off when appending ``?restartApplication`` to the application URL
* Vaadin searches for client Javascript dependencies from ``frontend-es5`` and ``frontend-es6`` directories instead of the plain ``frontend`` directory.

#### 1. Gradle Plugin production mode

This is the production mode of the Gradle plugin which will compile the Javascript dependencies and assemble them in the correct directories for the application production mode (1.) to find them.

This is enabled by setting ``vaadin.productionMode = true`` in *build.gradle*

When production mode is enabled the Gradle plugin will do the following:
* Install the necessary tooling for compiling the Javascript dependencies
* If WebJars have been used as dependencies they are un-packed for compilation
* Download all Javascript dependencies via *Bower* or *Yarn*
* Use *polymer-cli* to compile the dependencies for both older browser (ES5) and newer browsers (ES6)
* Assemble the compilation results in ``frontend-es5`` and ``frontend-es6`` so the application production can load them

### Should I use production mode?

By enabling production mode you will make the build a lot slower as all Javascript dependencies needs to be downloaded, installed and compiled for both older and newer browsers. This is the price you pay for supporting all browsers.

Only turn on production mode if:
* You need to support older browsers which do not support ES6
* You want to disable ``?restarApplication`` and ``?debug``

If you don't need any one of those listed above, I would deploy the application in *development* mode instead.

Related links:
https://devsoap.com/production-ready-gradle-vaadin-flow-applications




