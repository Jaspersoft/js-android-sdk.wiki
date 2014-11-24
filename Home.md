### Install local dependency
The easiest way to install latest version is to clone repo and the switch to `develop` branch.

* git clone https://github.com/Jaspersoft/js-android-sdk.git
* cd js-android-sdk/
* git checkout develop
* gradlew install

This will install local copy of jaspersoft SDK.

### Add dependency
Next step will involve you to paste compile dependencies into your app.gradle file.

```groovy
dependencies {
    // Dependency on Java Client which is the only one responsible for consume
    compile 'com.jaspersoft.android.sdk:js-android-sdk-client:2.0-SNAPSHOT'
    // Some UI components which are the part of JasperSoft for Andorid app
    // It is not that useful for dev needs though someone can utilize some branding assets
    compile 'com.jaspersoft.android.sdk:js-android-sdk-ui:2.0-SNAPSHOT'
}
```