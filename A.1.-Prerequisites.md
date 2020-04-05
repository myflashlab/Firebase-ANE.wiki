## Prerequisites ##
Before you begin, you need a few things set up in your project environment.

**On the Android side**
* Minimum Android API version to support apps with Firebase is 19+
* Any Google Play Services or Firebase dependency ANEs you use in your project must match the version number [described in this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**On the iOS side**
* Minimum iOS version to support apps with Firebase is 10.0+
* For Cloud Messaging (FCM):
	- APNs certificate with Push Notifications enabled. (You'll need this only for supporting the FCM)
	- Make sure your .mobileprovision file is renewed after you added APNs to your app settings in Apple console. **NOTICE:** Firebase Phone authentication feature on iOS works only if you have setup your APNs certificate with Push Notification. To know how to do that, you can refer to [this page](https://firebase.google.com/docs/auth/ios/phone-auth#start-receiving-apns-notifications).
* For DynamicLinks, you must enable **Associated Domains** in your apple developer console.

**On the AIR side**
* AIR SDK 33+
* Run on a real device not a simulator.
* There's a [known bug](https://tracker.adobe.com/#/view/AIR-4198557) in AIR SDK which will prevent you from compiling your app when using Firebase ANEs. While we are waiting for Adobe to fix the bug in the SDK, there's a workaround explained in [this video](https://www.youtube.com/watch?v=m4bwZRCvs2c).
	* How to fix: copy the file framework *lclang_rt* from xcode *10.1* to your AIR SDK.