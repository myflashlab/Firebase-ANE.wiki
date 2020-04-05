## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add Firestore ANE to your app ##
Before adding Firestore (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. **IMPORTANT:** To add Firestore, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the Firestore ANE work properly:

```xml

<!-- 
	Add this meta-data tag under <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	You should have added the above service tag when you were implementing the FirebaseCore ANE.
-->

<service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	<!--
		Other meta-data tags required by FirebaseCore or FirebaseAuth ANE.
	-->

	<!-- Required by firebase_firestore.ane -->
  <meta-data
    android:name="com.google.firebase.components:com.google.firebase.firestore.FirestoreRegistrar"
    android:value="com.google.firebase.components.ComponentRegistrar" />

</service>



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
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.database.collection</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.firestore</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.addons.firestore</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.addons.squareup</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.auth</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.gson</extensionID>
	
  </extensions>
```

## Add Firestore iOS Resources ##
In the Firebase iOS SDK you downloaded from [this page](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md), go to ```Firestore\Resources``` and copy ```gRPCCertificates-Cpp.bundle``` to the assets folder of your AIR project. (next to your main app's .swf file at the root of your app) Make sure this file is included in your app package.