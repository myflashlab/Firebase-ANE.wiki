## Send a notification message ##
After [initializing the FCM and retriving the token](https://github.com/myflashlab/Firebase-ANE/wiki/G.2-Init-FCM), follow the steps below to send your first notification message:

1. Install and run the app on the target device.
2. Make sure the app is **closed** on your Android device or **in background** on your iOS device.
3. Open the **Notifications** tab of the [Firebase console](https://firebase.google.com/console/) and select **New Message**.
4. Enter the message text.
5. Select **Single Device** for the message target.
6. In the field labeled **FCM Registration Token**, enter the registration token you obtained in a previous section of this guide.

After you click **Send Message**, targeted client devices that have the app in the background receive the notification in the system notifications tray. 

**NOTICE:** There are two types of messages, data messages and notification messages. Data messages are handled via the ```FcmEvents.MESSAGE``` whether the app is in the foreground or background. Data messages are the type traditionally used with GCM. Notification messages are only received in ```FcmEvents.MESSAGE``` when the app is in the foreground. When the app is in the background (on Android) an automatically generated notification is displayed. When the user taps on the notification they are returned to the app. Messages containing both notification and data payloads are treated as notification messages. The Firebase console always sends notification messages. For more see: https://firebase.google.com/docs/cloud-messaging/concept-options

## Send messages to foregrounded apps ##
When your app is in foreground, you can listen to ```FcmEvents.MESSAGE``` to know when a notification is received. If you are sending a notification message from your Firebase console, you still can set key/value pairs of custom payload data.

```actionscript
FCM.listener.addEventListener(FcmEvents.MESSAGE, onMessage);

function onMessage(e:FcmEvents):void
{
	trace(e.msg)
	var payload:Object = FCM.parsePayloadFromString(e.msg);
	
	if (payload)
	{
		for (var name:String in payload)
		{
			trace(name + " = " + payload[name]);
		}
	}
}
```

**NOTICE:** On Android, if your app is in background, an automatic notification will be generated and if you are using the Firebase console to send messages, you should consider that your payload data will be lost if the Android app is in background. You will receive the payload data on *notification messages* only when your app is in foreground OR closed. However, on the iOS side, you will always receive the payload data. You should also notice that the Firebase console (currently) sends notification messages only. If you wish to send data messages, you need to perform a POST to the following URL ```https://fcm.googleapis.com/fcm/send``` including the below headers:

```
Key: Content-Type, Value: application/json
Key: Authorization, Value: key=<your-server-key>

{
    "data": {
        "my_custom_key" : "my_custom_value",
        "other_key" : true
     },
    "registration_ids": ["your-device-token","your-device2-token","your-device3-token"]
}
```

**HINT:** You can find your server key in the firebase console: Your project, settings, Project settings, Cloud messaging, Server Key.

To learn more about how you should send notifications using your own server, you need to refer to Firebase original FCM documents. You may also find the information on [this issue](https://github.com/firebase/quickstart-android/issues/20) helpful.

## Receive payload data when opening the app from notification ##
When your app is closed on Android or when it is closed/in background on iOS, an FCM message will result in creating a notification. When you click on the notification, your app opens and you can listen to ```InvokeEvent.INVOKE``` event to read the payload data that your message may include.

```actionscript
NativeApplication.nativeApplication.addEventListener(InvokeEvent.INVOKE, onInvoke);

function onInvoke(e:InvokeEvent):void
{
	var payload:Object = FCM.parsePayloadFromArguments(e.arguments);
	
	if (payload) // If available, it means that the Invoke listener contains FCM data
	{
		for (var name:String in payload)
		{
			trace(name + " = " + payload[name]);
		}
	}
}
```