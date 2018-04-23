## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the Authentication ANE to your app ##
Before adding the Authentication (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Authentication, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the Auth ANE works properly:

```xml

<!-- 
	Add this Activity inside the main <application tag.
	https://github.com/myflashlab/Firebase-ANE/blob/master/AIR/Main-app.xml#L114-L121
-->

		<!-- Required by firebase_auth.ane -->
		<activity
			android:name="com.google.firebase.auth.internal.FederatedSignInActivity"
			android:excludeFromRecents="true"
			android:exported="true"
			android:launchMode="singleInstance"
			android:permission="com.google.firebase.auth.api.gms.permission.LAUNCH_FEDERATED_SIGN_IN"
			android:theme="@android:style/Theme.Translucent.NoTitleBar" />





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
	
  </extensions>
```