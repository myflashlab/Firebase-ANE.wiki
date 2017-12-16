## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add Firestore ANE to your app ##
Before adding Firestore (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. **IMPORTANT:** To add Firestore, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**  
If you have already added ```firebaseCore.ane``` to your manifest .xml file, then you are OK to continue with Firestore. It does not require any extra settings to the manifest. However, you need to make sure you have added the required ANEs:

```xml
  <extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase Firestore -->
	<extensionID>com.myflashlab.air.extensions.firebase.firestore</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.firestore</extensionID>
	
  </extensions>
```

## Add Firestore iOS Resources ##
In the Firebase iOS SDK [you downloaded](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md), go to ```Firestore\Resources``` and copy ```gRPCCertificates.bundle``` to the bin folder of your AIR project. (next to your main app's .swf file at the root of your app) Make sure this file is included in your app package.