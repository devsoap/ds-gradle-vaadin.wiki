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

By default when you create a new project a single CSS file will be created under ``src/main/webapp/frontend/styles/<project name>.css``. You can use this file to style your application however you like.

> Technical note: Any CSS file that exist in the ``styles`` folder will be wrapped into a HTML Polymer template with the ``custom-style``-tag later on so you can also use these to also style Polymer components.

Instead of having CSS files in the styles folder you can also use Polymer HTML templates with inline CSS. 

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

# Groovy layout templates

If you don't want to write pure HTML you can also use Groovy templates to declaratively generate the HTML by placing the ``.tpl`` files in the ``templates`` folder. Here is an example of a standard Groovy template:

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