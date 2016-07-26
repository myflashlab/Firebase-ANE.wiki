## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the Authentication ANE to your app ##
Before adding the Authentication (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Authentication, you need to add the required ANEs and Frameworks to your project which will be explained below.

**On the Android side**  
The [firebaseAuth.ane](http://www.myflashlabs.com/product/authentication-firebase-air-native-extension/) will include the necessary ActionScript API for you to initialize and use the Firebase Authentication SDK. This Air Native Extension is depended on the following ANEs. You need to add these to your project too. You can [download them from here](https://github.com/myflashlab/common-dependencies-ANE).
* firebase_auth.ane
* firebase_authCommon.ane
* firebase_authModule.ane

**On the iOS side**  
The [firebaseAuth.ane](http://www.myflashlabs.com/product/authentication-firebase-air-native-extension/) is dependent on the following frameworks. You can download the required iOS frameworks for the Authentication [from here](https://github.com/myflashlab/Firebase-ANE/blob/master/FirebaseAuthFrameworks.zip). After you downloaded the frameworks, you need to copy them to the "yourAirSDK\lib\aot\stub" folder of your AdobeAir SDK.
* FirebaseAuth.framework
* GoogleNetworkingUtilities.framework

**Air manifest .xml file**
If you have already added ```firebaseCore.ane``` to your manifest .xml file, then you are OK to continue with the realtime database. It does not require any extra settings to the manifest. However, you need to make sure you have added the required ANEs:

```xml
  <extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase Authentication -->
	<extensionID>com.myflashlab.air.extensions.firebase.auth</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.auth</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.auth.common</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.auth.module</extensionID>
	
  </extensions>
```