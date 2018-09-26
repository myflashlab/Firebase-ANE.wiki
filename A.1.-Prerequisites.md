## Prerequisites ##
Before you begin, you need a few things set up in your environment.

**On the Android side**
* Minimum Android API version to support apps with Firebase is 15+
* Any Google Play Services or Firebase dependency ANEs you use in your project must match the version number [described in this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**On the iOS side**
* Minimum iOS version to support apps with Firebase is 8.0+
* For Cloud Messaging:
	- APNs certificate with Push Notifications enabled. (You'll need this only for supporting the FCM)
	- Make sure your .mobileprovision file is renewed after you added APNs to your app settings in Apple console. **NOTICE:** Since Firebase ANE V5.0.0, we are supporting Phone authentication. This feature on iOS works only if you have setup your APNs certificate with Push Notification. To know how to do that, you can refer to [this page](https://firebase.google.com/docs/auth/ios/phone-auth#start-receiving-apns-notifications).

**On the Air side**
* AIR SDK 30+
* Run on a real device not a simulator.
* There's a [known bug](https://tracker.adobe.com/#/view/AIR-4198557) in AIR SDK which will prevent you from compiling your app when using the Firebase Auth ANE. While we are waiting for Adobe to fix the bug in the SDK, there's a workaround explained in [this video](https://www.youtube.com/watch?v=m4bwZRCvs2c).
* There's another [known bug](https://tracker.adobe.com/#/view/AIR-4198726) in AIR SDK which prevents you from compiling your app when using Firebase MLKit ANE. While we are hoping that Adobe can fix this bug as soon as possible, there's a workaround explained in the [bug link](https://tracker.adobe.com/#/view/AIR-4198726) which you can use.  