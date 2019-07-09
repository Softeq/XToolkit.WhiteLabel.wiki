# Push Notifications Setup:

## Core

### Setup

1. Add implementation for `IPushNotificationsHandler`, do whatever you want in:
  - `HandlePushNotificationReceived`
  - `HandlePushNotificationTapped`
  - `HandleSilentPushNotification`
> all of these methods receive `PushNotificationModel`.

2. Use default implementation(`PushTokenStorageService` which uses `IInternalSettings`) or add your own implementation for `IPushTokenStorageService`:
  - implement `PushToken` getter and setter to store the token in internal settings, for instance

3. Add implementation for `IRemotePushNotificationsService`:
  - implement methods to send push token to the server and remove it from server

4. Register your implementations in `Bootstrapper` (IPushNotificationsHandler, IRemotePushNotificationsService), also register an implementation of `ILogManager`

5. Register `PushTokenStorageService` or your implementation as `IPushTokenStorageService` in `Bootstrapper`; if you use default PushTokenStorageService then also register `IInternalSettings` implementation (possibly in platform projects)

### Optionally

- Add enum for push types and a method to convert string type to enum value

### Usage

- When you want to subscribe to notifications call `IPushNotificationsService` method `RegisterForPushNotifications`

- When you want to unsubscribe from notifications call `IPushNotificationsService` method `UnregisterFromPushNotifications`, with true parameter if you want to unsubscribe in system as well (default parameter value is false)

- When you want to clear notifications in notification center call `IPushNotificationsService` method `ClearAllNotifications`

## iOS

### Setup

1. Perform standard setup: Add Provisioning profile with Push Notifications capability and pass APNs certificates to the server-side

2. Add implementation for `INotificationsPermissionsService`:

  * you can use default implementation `IosNotificationsPermissionsService`
  * you can override `IosNotificationsPermissionsService` and provide custom authentication options as `RequiredAuthOptions`
  * you can provide your own implementation of `INotificationsPermissionsService` with `RequestNotificationsPermissions` method using toolkit `PermissionManager` for instance

3. If needed add custom subclass of `IosPushNotificationParser` where you can:

  * specify custom key for additional data part of the notification (stored as a peer for apps) - you will be able to handle it as you wish later, default key is `Data`;
  * specify custom way to obtain string type from notification, without it the type will always be an empty string, to do this you have the whole notification, the aps part and the additional data part

4. Register your implementations in `Bootstrapper` (INotificationsPermissionsService, IosPushNotificationParser or your custom subclass as IPushNotificationParser)

5. Register `IosPushNotificationsService` as `IPushNotificationsService` in `Bootstrapper`

6. In your `AppDelegate`

  * In `FinishedLaunching` method call `IPushNotificationsService` method `Initialize` with true value if you want to display foreground notifications in system notification center, `false` otherwise
  * Override `RegisteredForRemoteNotifications` method and call `IPushNotificationsService` method `OnRegisteredForPushNotificaions` with `deviceToken.Description`
  * Override `FailedToRegisterForRemoteNotifications` method and call `IPushNotificationsService` method `OnFailedToRegisterForPushNotifications` with `error.Description`

7. Additionally if needed you can add to your `Info.plist` UIBackgroundModes `remote-notification`

## Android

### Setup

1. Perform standard Firebase setup
  * Create application project in Firebase Console and pass Server Key to the server-side
  * Add `Xamarin.Firebase.Messaging` to packages
  * Add `google-services.json` to root Droid project with GoogleServicesJson Build Action
  * Add the following to your **AndroidManifet.xml** inside application tag

```xml
<receiver android:name="com.google.firebase.iid.FirebaseInstanceIdInternalReceiver" android:exported="false" />
<receiver android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver" android:exported="true" android:permission="com.google.android.c2dm.permission.SEND">
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
        <category android:name="${applicationId}" />
    </intent-filter>
</receiver>
```

  * Optionally add also the following to specify icon and color
```xml
<meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@drawable/ic_notification" />
<meta-data android:name="com.google.firebase.messaging.default_notification_color" android:resource="@color/notification_color" />
```

2. Add implementation for `INotificationsSettingsProvider`:
  * Provide a dictionary of Notification Channels ids and names for Android 8+, the importance for each channel id, the default channel id and a method that returns channel id for specific notification
  * Provide styles for manually shown notifications (return PushNotificationStyles object, where you have to specify NotificationCompat.Style and may customize other properties like an icon, etc.)
  * Provide the type of the Activity which will be opened after tapping on the notification that was shown manually

3. If needed add custom subclass of `DroidPushNotificationParser` where you can:

  * specify custom key for additional data part of the notification (stored inside RemoteMessage.Data) - you will be able to handle it as you wish later, default key is Data;
  * specify custom keys for title and body if you have them inside RemoteMessage.Data instead of RemoteMessage's Notification part
  * specify custom way to obtain string type from notification, without it the type will always be an empty string, you will have to override two methods - one gives you IDictionary which is RemoteMessage.Data, the other gives you Bundle which stores everything that was in RemoteMessage.Data

4. Register your implementations in `Bootstrapper` (INotificationsSettingsProvider, DroidPushNotificationParser or your custom subclass as IPushNotificationParser)

5. Register `DroidPushNotificationsService` as `IPushNotificationsService` in Bootstrapper

6. In your **MainApplication** in `OnCreate` method call _IPushNotificationsService_ method _Initialize_ with true value if you want to display foreground notifications in system notification center (does not apply to 'data' notifications), false otherwise

7. In your starting **activity** `OnCreate` check if _Intent?.Extras_ are not null and call _IPushNotificationsService_ method `OnMessageTapped(extras)` in this case (might require a delay or passing forward and calling OnMessageTapped later)

# To Improve:

* [ ] Fix TODOs
* [ ] iOS: Check silent push notifications (might require additional callback)
* [x] Possibly get rid of PushTokenStorageService (make it inside library)
* [x] Remove or rework copy of SafeTaskWrapper
* [ ] iOS: Handle user changing permissions in settings
* [x] Make Permissions service inside library + allow setting authorization options (UNAuthorizationOptions)
* [ ] Handle failed server registration, unregistration + way to determine subscription state
* [ ] Android: for data notifications determine if in foreground (+ check work with data notifications)
* [x] Use custom Logger inside library to log errors, etc.
* [ ] iOS: working with notifications actions
* [ ] iOS: working with badges
* [ ] Android: update notification channels names when Locale changes
* [ ] Android: check if more stylization for manually added notifications is needed +? add
* [ ] Android: try to simplify setup flow
* [ ] Create template project with setup for lib usage