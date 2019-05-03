# Themes

Vaadin comes with two base themes; *Lumo* and *Material*. If you are using ``autoconfigure()`` in your project you will be using the Lumo theme. You can change the base theme in a few ways. 

For example if you want to simply change to the Material theme you can do that by including the theme dependency like so
```
dependencies {
  implementation vaadin.materialTheme()
}
```

Please remember that if you use ``autoconfigure()`` you will already have a theme present and this may include another, non-compatible theme.

If you want to use a custom base theme, you can set the theme name using the following property
```
vaadin {
  baseTheme = 'my-custom-theme'
}
```
The base theme name should be the same as the folder name you have for your theme.

# Custom styles

Besides a base theme you most likely want to customize the theme of your application as well. 

### CSS files

By default when you create a new project a single CSS file will be created under ``src/main/webapp/frontend/styles/<project name>.css``. You can use this file to style your application however you like.

> Technical note: Any CSS file that exist in the ``styles`` folder will be wrapped into a HTML Polymer template with the ``custom-style``-tag later on so you can also use these to also style Polymer components.


You can include the CSS template files by referencing the polymer template like this:
```java
// References the file src/main/webapp/frontend/styles/my-css-styles.css
@HtmlImport("frontend://styles/my-css-styles.html")
public class MainLayout extends Div {
 ...
}
```

Alternatively you can reference the CSS file directly as well
```java
// References the file src/main/webapp/frontend/styles/my-css-styles.css
@StyleSheet("frontend://styles/my-css-styles.css")
public class MainLayout extends Div {
 ...
}
```
The downside with referencing the CSS file directly is that you will not be able to style Polymer components elements which reside in the shadow DOM.


### Polymer templates (HTML files)

Instead of having CSS files in the styles folder you can also use Polymer HTML templates with inline CSS. 

You can include the polymer template files by referencing the polymer template like this:
```java
// References the file src/main/webapp/frontend/styles/my-polymer-styles.html
@HtmlImport("frontend://styles/my-polymer-styles.html")
public class MainLayout extends Div {
 ...
}
```

### SASS files (*Coming in 1.2**)

You can also use SASS to style your application. 

To use Sass you need to add the following plugins to your project:
```groovy
plugins {
    id 'io.freefair.jsass-java' version '3.2.1'
    id 'io.freefair.jsass-war' version '3.2.1'
}
``` 

To use Sass place your Sass files (*.scss*) in ``src/main/webapp/frontend/styles``.

The plugin will automatically compile the Sass files into CSS and wrap them in a HTML polymer wrapper. 

You can include the Sass files by referencing the polymer wrapper like this:
```java
// References the file src/main/webapp/frontend/styles/my-sass-styles.scss
@HtmlImport("frontend://styles/my-sass-styles.html")
public class MainLayout extends Div {
 ...
}
```


# Polymer layout templates

If you want to build your application using Polymer templates you can place them in the ``templates`` folder. 
The templates usually looks like this:
```html
<link rel="import" href="../bower_components/polymer/polymer-element.html">

<dom-module id="${componentTag}">
    <template>
        <div id="caption" on-click="sayHello">[[caption]]</div>
    </template>
    <script>
        class ${componentName} extends Polymer.Element {
            static get is() {
                return '${componentTag}'
            }
        }
        customElements.define(${componentName}.is, ${componentName});
    </script>
</dom-module>

```

You can assign a Polymer template to a Java component by using:

```java
@Tag("my-component")
@HtmlImport("frontend://templates/my-component.html")
public class MyComponent extends PolymerTemplate<Div> {
  ...
}
```

# Groovy layout templates

If you don't want to write pure HTML you can also use Groovy templates to declaratively generate the HTML by placing the ``.tpl`` files in the ``src/main/webapp/frontend/templates/my-component.tpl`` folder. 

Here is an example of a standard Groovy template:

```groovy
link (rel:'import', href: '../bower_components/polymer/polymer-element.html')

'dom-module' ( id:'my-component') {
    template {
        div (id:'caption', 'on-click' : 'sayHello') {
            yield '[[caption]]'
        }
    }
    script('''
        class MyComponent extends Polymer.Element {
            static get is() {
                return 'my-component'
            }
        }
        customElements.define(MyComponent.is, MyComponent);
    ''')
}
```
By leveraging Groovy templates you are able to easily add dynamic elements to the templates that are generated at compile time like translations etc.

In a similar manner as raw polymer templates you can assing Groovy templates like this:

```java

// References src/main/webapp/frontend/templates/my-component.tpl
@HtmlImport("frontend://templates/my-component.html")
@Tag("my-component")
public class MyComponent extends PolymerTemplate<Div> {
  ...
}
```