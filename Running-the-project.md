The plugin does not come with a project runner so to run the project you will need to add a third-party runner. On this page are listed some common options:

# Gretty

This is one of the most popular runners available. To add it you just need to apply their plugin.
```
plugins {
    id "org.gretty" version "2.3.1"
}
```
Once you have added the plugin you can run the project by running the ``appRun`` task:
```
gradle jettyRun
```

# Payara

Follow the instructions on https://blog.payara.fish/deploying-to-payara-server-using-gradle to deploy up Gradle and Payara.