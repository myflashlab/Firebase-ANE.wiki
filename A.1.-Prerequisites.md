## Prerequisites ##
Before you begin, you need a few things set up in your environment.

**On the Android side**
* Minimum Android OS version must be 15 or higher.
* Any Google Play Services ANE dependencies or any Firebase dependency ANEs that you may use must be at least V11.0.2

**On the iOS side**
* Minimum iOS version must be 8.0 or higher.
* For Cloud Messaging:
	- APNs certificate with Push Notifications enabled. (You'll need this only for supporting the FCM)
	- Make sure your .mobileprovision file is renewed after you added APNs to your app settings in Apple console. **NOTICE:** Since Firebase ANE V5.0.0, we are supporting Phone authentication. This feature on iOS works only if you have setup your APNs certificate with Push Notification. To know how to do that, you can refer to [this page](https://firebase.google.com/docs/auth/ios/phone-auth#start-receiving-apns-notifications).

**On the Air side**
* Adobe Air SDK 25+
* Run on a real device not a simulator.