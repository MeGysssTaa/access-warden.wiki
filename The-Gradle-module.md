# Access Warden Gradle

### `me.darksidecode.accesswarden.gradle`

This module is a simple Gradle plugin that wraps the **[Core module](https://github.com/MeGysssTaa/access-warden/wiki/The-Core-module)**. With this module, instead of manually transforming your build application JARs each time you release a new version, **Access Warden** will do its job automatically whenever the Gradle `jar` task is has ran (*after* it has finished, to be precise). This means that all you'll have to do is basically update your code to start using **Access Warden** annotations (such as [**`@RestrictedAccess`**](https://github.com/MeGysssTaa/access-warden/wiki/RestrictedAccess)) and rebuild your application — you don't have to do any `java -jar access-warden-core` or anything like that.


### Usage

**First**, apply the `access-warden-gradle` plugin to your Gradle build script:

```groovy
buildscript {
    repositories {
        // todo
    }

    dependencies {
        classpath "me.darksidecode.accesswarden.gradle:access-warden-gradle:1.0.0"
    }
}

apply plugin: 'me.darksidecode.access-warden-gradle'

// other stuff like "... group: 'my.company.myapp' ..."
```

**Second**, add this line somewhere near the end of your Gradle build script:

```groovy
jar.finalizedBy accessWardenGradle
```

**That's it!** You can now just build your application, and **Access Warden** will do all the magic automatically.

Don't forget to include the **[API module](https://github.com/MeGysssTaa/access-warden/wiki/The-API-module)** in *`implementation`* (runtime) dependencies, though — everything in **Access Warden** is based on its API module.

