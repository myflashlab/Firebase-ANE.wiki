## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add Functions ANE to your app ##
Before adding the Functions (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Functions, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**AIR manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing ```firebaseCore.ane```, you need to add the following changes also to make Functions ANE work properly:

```xml
<!-- 
	Add this meta-data tag under <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	You should have added the above service tag when you were implementing the FirebaseCore ANE.
-->

<service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	<!--
		Other meta-data tags required by FirebaseCore and other ANEs
	-->

	<!-- Required by firebase_functions.ane -->
  	<meta-data
        android:name="com.google.firebase.components:com.google.firebase.functions.FunctionsRegistrar"
        android:value="com.google.firebase.components.ComponentRegistrar"/>

</service>






<extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- FirebaseFunctions -->
	<extensionID>com.myflashlab.air.extensions.firebase.functions</extensionID>

	<!-- Dependency ANEs for Firebase Functions -->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.functions</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.auth</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.addons.squareup</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.gson</extensionID>
	
</extensions>
```