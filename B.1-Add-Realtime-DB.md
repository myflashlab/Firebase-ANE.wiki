## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Configure Firebase Database Rules ##
The Realtime Database provides a declarative rules language that allows you to define how your data should be structured, how it should be indexed, and when your data can be read from and written to. By default, read and write access to your database is restricted so only authenticated users can read or write data. To get started without setting up Authentication, you can [configure your rules for public access](https://firebase.google.com/docs/database/security/quickstart#sample-rules). This does make your database open to anyone, even people not using your app, so be sure to restrict your database again when you set up authentication. 

## Add the Realtime Database to your app ##
Before adding the Firebase realtime database (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the realtime database, you need to add the required ANEs and Frameworks to your project which will be explained below.

**On the Android side**  
The [firebaseDatabase.ane](http://www.myflashlabs.com/product/realtime-database-firebase-air-native-extension/) will include the necessary ActionScript API for you to initialize and use the Firebase realtime database. This Air Native Extension is depended on the following ANEs. You need to add these to your project too. You can [download them from here](https://github.com/myflashlab/common-dependencies-ANE).
* firebase_database.ane
* firebase_databaseConnection.ane

**On the iOS side**  
The [firebaseDatabase.ane](http://www.myflashlabs.com/product/realtime-database-firebase-air-native-extension/) is dependent on the following frameworks. You can download the required iOS frameworks for the realtime database [from here](https://github.com/myflashlab/Firebase-ANE/blob/master/FirebaseDatabaseFrameworks.zip). After you downloaded the frameworks, you need to copy them to the "yourAirSDK\lib\aot\stub" folder of your AdobeAir SDK.
* FirebaseDatabase.framework

**Air manifest .xml file**
If you have already added ```firebaseCore.ane``` to your manifest .xml file, then you are OK to continue with the realtime database. It does not require any extra settings to the manifest. However, you need to make sure you have added the required ANEs:

```xml
  <extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase Realtime Database -->
	<extensionID>com.myflashlab.air.extensions.firebase.realtimeDB</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.database</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.database.connection</extensionID>
	
  </extensions>
```