The library offers the possibility to customize the chat view and the permission dialog information through the **UiConfiguration** class. When initializing the client you can provide an instance of **UiConfiguration** and set it up, as follows:

```java
FcmClient.initialize(new FcmClient.Builder(context)
    .setHost(host)
    .setToken(token)
    .setChannel(channel)
    .setRegistrationServiceClass(PushRegistrationService.class)
    .setUiConfiguration(new UiConfiguration()
      .setPermissionMessage(String message)
      .setTheme(@StyleRes int theme)
      .setIconResource(@DrawableRes int iconResource)
      .setIconFloatingChat(@DrawableRes int chatIcon)
      .setTitleColor(@ColorRes int color)
      .setTitleString(String title)));
```
# Setting up chat view

fcm-channel-android offers the possibility to render the chat view through a Fragment or an Activity to provide support for both cases.

To display as fragment, you can setup an activity to handle the fragment:

```java
getSupportFragmentManager().beginTransaction()
                .add(R.id.content, FcmClient.createFcmClientChatFragment())
                .commit();
```
It will create the view and set it up to receive and send messages.


Or if you want to display as an activity, you can call:
```java
FcmClient.startFcmClientChatActivity(context, token, channel);
```
Which will start an intent to open **FcmClientChatActivity**.