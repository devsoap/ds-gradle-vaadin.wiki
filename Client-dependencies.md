While it is preferable to use the WebJar approach described in [Dependency Management](https://github.com/devsoap/gradle-vaadin-flow/wiki/Dependency-management) to add Web Components there is also an option to use components  directly from other client dependency management systems. Currently Bower and Yarn are supported.

You can find Web Components you can add by visiting https://www.webcomponents.org

# Creating a bower/yarn component

Say we want to add [PolymerElements/paper-slider](https://www.webcomponents.org/element/PolymerElements/paper-slider) component to our project as a component. In that case we can run the following task to download and create a Java class for our component
```bash
$ > gradle vaadinCreateWebComponent --dependency 'bower:PolymerElements/paper-slider:2.0.6' --name 'PaperSlider'
```
The important part here is the ``--dependency`` argument of the task where we first define that we want to use *Bower* by using the ``bower:`` prefix. If you want to use *Yarn* instead, then replace the prefix with ``yarn:``.

After the prefix we then give the dependency id ``PolymerElements/paper-slider`` and finally the version of the dependency ``2.0.6``. The version is optional and if it is left out the latest version is used.

The task will automatically add the following entry to the *build.gradle*:
```groovy
vaadinClientDependencies.bower('PolymerElements/paper-slider:2.0.6')
```
And finally the task  will create a new Java class (src/main/java/com/example/test/PaperSlider.java) in your project:
```java
package com.example.test;

import com.vaadin.flow.component.Component;
import com.vaadin.flow.component.Tag;
import com.vaadin.flow.component.dependency.HtmlImport;

@Tag("paper-slider")
@HtmlImport("frontend://bower_components/paper-slider/paper-slider.html")
public class PaperSlider extends Component {
    public PaperSlider() {
    }
}
```
This class ties together the downloaded Bower component and the Vaadin Framework. You can use this component as any other Vaadin component.

# Managing client dependencies

The client dependencies are managed inside a ``vaadinClientDependencies`` closure in *build.gradle*. 

If we take the example from above it would look like this:

```gradle
vaadinClientDependencies {
    bower 'PolymerElements/paper-slider'            // Use the latest version
    bower 'PolymerElements/paper-slider:2.0.6'      // Use a specific version
    yarn  '@polymer/paper-slider:0.0.3'             // Use yarn
}
```
The closure is similar to the default ``dependencies`` closure Gradle provides for standard Java dependencies. First we provide the dependency manager we want to use, Bower and Yarn are currently the only ones supported. Then we provide the dependency with an optional version.




