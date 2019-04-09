The following sample implementation describes how to initialize and use the client to
send and receive messages through the Push Platform.

```java 
FcmClient.initialize(new FcmClient.Builder(context));
```
To be able to initialize properly, you must provide all needed information through the Builder instance by calling:
```java
setContext(Context context);
setToken(String token);
setHost(String host);
setChannel(String channel);
setRegistrationServiceClass(Class<? extends FcmClientRegistrationIntentService> registrationServiceClass);
setUiConfiguration(UiConfiguration uiConfiguration);
```

# Setup Token

In order to be able to communicate with Push, it's necessary to request and store a token provided by the Firebase SDK. The registration process is actually being done through Services.
```java
FcmClient.registerContact(String urn, String contactUuid) {

    Class<? extends FcmClientRegistrationIntentService> registrationIntentService =
            registrationServiceClass != null ? registrationServiceClass : FcmClientRegistrationIntentService.class;

    Intent registrationIntent = new Intent(context, registrationIntentService);
    registrationIntent.putExtra(FcmClientRegistrationIntentService.EXTRA_URN, urn);
    if (!TextUtils.isEmpty(contactUuid)) {
        registrationIntent.putExtra(FcmClientRegistrationIntentService.EXTRA_CONTACT_UUID, contactUuid);
    }
    context.startService(registrationIntent);
}
```

The service class **FcmClientRegistrationIntentService** is responsible for getting the **FirebaseInstanceId**, storing it on the preferences and registering on the Push Platform.
```java
@Override
protected void onHandleIntent(Intent intent) {
    try {
        String urn = intent.getStringExtra(EXTRA_URN);
        String contactUuid = intent.getStringExtra(EXTRA_CONTACT_UUID);

        String fcmToken = FirebaseInstanceId.getInstance().getToken();

        Preferences preferences = FcmClient.getPreferences();
        Contact contact = null;

        if (!TextUtils.isEmpty(FcmClient.getToken())) {
            Response<FcmRegistrationResponse> response = saveContactWithToken(urn, fcmToken, contactUuid);
            FcmRegistrationResponse fcmRegistrationResponse = response.body();

            preferences.setContactUuid(fcmRegistrationResponse.getContactUuid());
            preferences.setFcmToken(fcmToken);
            preferences.setUrn(urn);

            contact = new Contact();
            contact.setUuid(fcmRegistrationResponse.getContactUuid());
            contact.setUrns(Collections.singletonList(FcmClient.URN_PREFIX_FCM + urn));
        }

        preferences.commit();
        FcmClient.setPreferences(preferences);

        onFcmRegistered(fcmToken, contact);
    } catch (Exception exception) {
        Log.e(TAG, "onHandleIntent: ", exception);
    }

    Intent registrationComplete = new Intent(REGISTRATION_COMPLETE);
    LocalBroadcastManager.getInstance(this).sendBroadcast(registrationComplete);
}
```

The method **saveContactWithToken** instantiates the **RestServices** class and setup a request to register the contact.

```java
private Response<FcmRegistrationResponse> saveContactWithToken(String urn, String fcmToken,
                                                               String contactUuid) throws java.io.IOException {
    RestServices restServices = new RestServices(FcmClient.getHost(), FcmClient.getToken());
    return restServices.registerFcmContact(FcmClient.getChannel(), urn, fcmToken, contactUuid).execute();
}
```
Whoever class that extends **FcmClientRegistrationIntentService** can handle the FcmToken and the contact data.
