Here is we are describing basic usage of SDK for the receiving ServerInfo data of specific JRS instance. You may use this code as part of Activity in your sample app.

### Setup service in Manifest
This one instantiate [Robospice](https://github.com/stephanenicolas/robospice) service instance which is responsible for queueing requests and processing them in background.

```xml
<service
  android:name="com.jaspersoft.android.sdk.client.async.JsXmlSpiceService"
  android:exported="false" />
```

### Setup SpiceManage
```java

    private final SpiceManager jsSpiceManager = new SpiceManager(JsXmlSpiceService.class);

    @Override
    protected void onStart() {
        if (!jsSpiceManager.isStarted())
            jsSpiceManager.start(this);
        super.onStart();
    }

    @Override
    protected void onStop() {
        if (jsSpiceManager.isStarted())
            jsSpiceManager.shouldStop();
        super.onStop();
    }

    public SpiceManager getSpiceManager() {
        return jsSpiceManager;
    }

```

### Setup profile and client

```java

    private final JsRestClient mJsRestClient = new JsRestClient();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        long profileId = -1;
        JsServerProfile serverProfile = new JsServerProfile(
                profileId , 
                "Mobile Demo",
                "http://mobiledemo.jaspersoft.com/jasperserver-pro",
                "organization_1",
                "phoneuser",
                "phoneuser"
        );
        mJsRestClient.setServerProfile(serverProfile);
    }
```

### Make a call
```java

    public void makeAcall() {
        GetServerInfoRequest request = new GetServerInfoRequest(mJsRestClient);
        GetServerInfoListener listener = new GetServerInfoListener(this);
        long cacheExpiryDuration = -1; // SettingsActivity.getRepoCacheExpirationValue(this);
        getSpiceManager().execute(request, request.createCacheKey(), cacheExpiryDuration, listener);
    }

    private class GetServerInfoListener implements RequestListener<ServerInfo> {
        private final Context mContext;

        public GetServerInfoListener(Context context) {
            mContext = context;
        }

        @Override
        public void onRequestFailure(SpiceException spiceException) {
            Toast.makeText(mContext, "ServerInfo failed: " + spiceException.getMessage(),
                    Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onRequestSuccess(ServerInfo serverInfo) {
            Toast.makeText(mContext, "ServerInfo received", Toast.LENGTH_SHORT).show();
        }
    }

```

