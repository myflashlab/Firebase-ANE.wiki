## Add the SDK ##
If you would like to integrate any of the Firebase ANEs into your Air app, the first thing you should do is to download and implement the [firebaseCore.ane](http://www.myflashlabs.com/product/firebase-air-native-extension/) in your app. If you are new to implementing ANEs into Adobe Air projects, [this playlist on YouTube](https://www.youtube.com/playlist?list=PL_mmSjScdnxnSDTMYb1iDX4LemhIJrt1O) should help you.

**On the Android side**
```firebaseCore.ane``` is dependent on the following ANEs. You need to add these to your project too. You can [download them from here](https://github.com/myflashlab/common-dependencies-ANE).
* androidSupport.ane
* firebase_common.ane
* firebase_iid.ane
* googlePlayServices_base.ane
* googlePlayServices_basement.ane
* googlePlayServices_tasks.ane

**On the iOS side**
```firebaseCore.ane``` is dependent on the following frameworks. You can download the required iOS frameworks for the core [from here](https://github.com/myflashlab/Firebase-ANE/blob/master/FirebaseCoreFrameworks.zip). After you downloaded the frameworks, you need to copy them to the "yourAirSDK\lib\aot\stub" folder of your AdobeAir SDK.
* FirebaseAnalytics.framework
* FirebaseInstanceID.framework
* GoogleInterchangeUtilities.framework
* GoogleSymbolUtilities.framework
* GoogleUtilities.framework

After you correctly added the *core* Firebase ANE, you can add any other features which the required setup for each of them will be explained individually in their own documentation. Each Firebase feature may require other dependency ANEs or other ```.framework``` files. They may also need additional iOS resource ```.bundle``` files which will be all explained in their related documentation.