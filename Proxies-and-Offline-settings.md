### HTTP/HTTPS proxy settings

The plugin uses proxy settings from system properties. These can be defined either via the command line using the -D flag or by defining them in **gradle.properties** using the ``systemProp.<property>`` notation.

For more examples see https://docs.gradle.org/current/userguide/build_environment.html#sec:accessing_the_web_via_a_proxy

#### Troubleshooting

In some cases you might see an error ``npm ERR! code SELF_SIGNED_CERT_IN_CHAIN`` ([#186](https://github.com/devsoap/gradle-vaadin-flow/issues/186)) or similar when compiling in production mode. This is due to Yarn working in strict mode. You can turn off strict mode by adding the following to your build.gradle file:
```
vaadinClientDependencies {
     customYarnProperties = ['strict-ssl' : false ],
     customNpmProperties = ['strict-ssl' : false ],
}
```

### Offline

To enable offline mode run Gradle with the ``--offline`` command line parameter. For more information about using Gradle in offline mode see https://docs.gradle.org/current/userguide/troubleshooting_dependency_resolution.html#avoiding_network_access_with_offline_mode

In production mode or if you have client dependencies the plugin also enables offline mode for client dependency resolution when the ``--offline`` parameter is given. For this to work you will need to once resolve all the dependencies online which after you will need to add ``.gradle/yarn/yarn-offline-mirror`` and ``build/frontend/yarn.lock`` to your version control so the plugin can resolve the dependencies offline from your local mirror.

