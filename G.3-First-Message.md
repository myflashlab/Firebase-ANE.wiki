## Send a notification message ##
After [initializing the FCM and retriving the token](https://github.com/myflashlab/Firebase-ANE/wiki/G.2-Init-FCM), follow the steps below to send your first notification message:

1. Install and run the app on the target device.
2. Make sure the app is in **background mode** or **killed**.
3. Open the **Notifications** tab of the [Firebase console](https://firebase.google.com/console/) and select **New Message**.
4. Enter the message text.
5. Select **Single Device** for the message target.
6. In the field labeled **FCM Registration Token**, enter the registration token you obtained in a previous section of this guide.

After you click **Send Message**, targeted client devices will receive the notification in the system notifications tray. 

**NOTICE:** There are generally two types of messages, data messages and notification messages. Please read the information on [this page](https://github.com/myflashlab/Firebase-ANE/wiki/G.8-Understanding-FCM-Messages) carefully to understand the difference between these FCM messages. These information has been customized for AIR developers. However if you wish to read the original documentation about the concept of FCM messages, check here: https://firebase.google.com/docs/cloud-messaging/concept-options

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

**NOTICE:** Firebase console (currently) sends notification messages only. If you wish to send data messages, you need to perform a POST to the following URL ```https://fcm.googleapis.com/fcm/send``` including the below headers:

```
Key: Content-Type, Value: application/json
Key: Authorization, Value: key=<your-server-key>

{
	"data": 
	{
		"key": "value"
	},
	"priority": "high",
	"registration_ids": 
	[
		"your-device-token",
		"your-device2-token",
		"your-device3-token",
		".........."
	]
}
```

**HINT:** You can find your server key in the firebase console: Your project, settings, Project settings, Cloud messaging, Server Key.

To learn more about how you should send notifications using your own server, you need to refer to Firebase original FCM documents. You may also find the information on [this issue](https://github.com/firebase/quickstart-android/issues/20) helpful.

**Moreover, we have written a very helpful post about how you can build your own FCM console for sending out FCM messages. You can [find the article here](https://www.myflashlabs.com/send-fcm-mobile-notification-computer/).**

## Receive payload data when opening the app from notification ##
When your app is closed/in background, an FCM message will result in creating a notification. When you click on the notification, your app opens and you can listen to ```InvokeEvent.INVOKE``` event to read the payload data that your message may include.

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