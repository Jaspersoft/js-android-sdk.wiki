### JavaDoc Reference
We have setup inital reference page to the current version of JavaDocs you can follow them on [this page](http://jaspersoft.github.io/js-android-sdk/)

### Core classes
Jaspersoft SDK basically consists of two main classes which are tightly coupled together.
* [JsRestClient](https://github.com/Jaspersoft/js-android-sdk/blob/develop/client/src/main/java/com/jaspersoft/android/sdk/client/JsRestClient.java) the core class which is consumed by [bundled requests](https://github.com/Jaspersoft/js-android-sdk/tree/develop/client/src/main/java/com/jaspersoft/android/sdk/client/async/request). Moreover it is the only one agent responsible for cofiguration authorization side and generating proper `endpoints` for REST calls.
* [JsServerProfile](https://github.com/Jaspersoft/js-android-sdk/blob/develop/client/src/main/java/com/jaspersoft/android/sdk/client/JsServerProfile.java) keeps all basic information required for wire connection on specific JRS instance.


