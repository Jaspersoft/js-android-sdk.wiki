### Install Pre-requisites
1. Install Java SDK. Minimum version 1.7. For details follow this [link](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
2. Install Android SDK. For details follow this [link] (https://developer.android.com/sdk/index.html#Other)
3. Install Android build tools version 21.1.2.
4. Install target SDK version 21.

### Install local dependency
The easiest way to install the latest version is to clone a repo and the switch to `develop` branch.

* git clone https://github.com/Jaspersoft/js-android-sdk.git
* cd js-Android-SDK/
* git checkout develop
* grad law install

This will install the local copy of Jaspersoft SDK as maven artifact.
If you look for any other version you may switch to tag.

### Add dependency on CLIENT
Next step will involve you to paste compile dependencies into your app.gradle file.

```groovy
buildscript {
    repositories {
        jcenter()
        maven { url 'https://raw.github.com/xujiaao/mvn-repository/master/releases' }
    }
}
dependencies {
    // Dependency on Java Client that is the only one responsible for consuming REST endpoints
    compile 'com.jaspersoft.android.sdk:js-android-sdk-client:1.9'
}
```

### Optional Javadocs from IDE
The most convenient way to add Javadoc support in IDE is by using plugin `aarLinkSources`([source](https://github.com/xujiaao/AARLinkSources)).


```groovy
buildscript {
    repositories {
        jcenter()
        maven { url 'https://raw.github.com/xujiaao/mvn-repository/master/releases' }
    }
    dependencies {
       classpath 'com.github.xujiaao:aarLinkSources:1.0.0'
    }
}

dependencies {
    caarLinkSources "com.jaspersoft.android.sdk:js-android-sdk-client:1.9:sources@jar"
}
```

### Optional dependency on UI module
In regard to UI module we are not going to support it anymore. Though you can still apply dependency if need.
```groovy
buildscript {
    repositories {
        jcenter()
        maven { url 'https://raw.github.com/xujiaao/mvn-repository/master/releases' }
    }
}
dependencies {
    // Some UI components which are the part of JasperSoft for Android app
    // It is not that useful for dev needs though someone can utilize some branding assets
    compile 'com.jaspersoft.android.sdk:js-android-sdk-ui:1.9'
}
```