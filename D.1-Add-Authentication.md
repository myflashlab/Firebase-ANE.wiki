## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the Authentication ANE to your app ##
Before adding the Authentication (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Authentication, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**IMPORTANT:** FirebaseAuth ANE has many APIs dependent on DynamicLinks. It is highly recommended to implement Firebase DynamicLinks prior to start with Firebase Authentication.

**AIR manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the Auth ANE work properly:

```xml
<!-- Android -->


<!-- 
	Add this meta-data tag under <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	You should have added the above service tag when you were implementing the FirebaseCore ANE.
-->

<service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	<!--
		Other meta-data tags required by other ANEs.
	-->

	<!-- Required by firebase_auth.ane -->
	<meta-data
    	android:name="com.google.firebase.components:com.google.firebase.auth.FirebaseAuthRegistrar"
    	android:value="com.google.firebase.components.ComponentRegistrar"/>

</service>





<!-- 
	Add this Activity inside the main <application tag of your Android section.
-->

<!-- Required by firebase_auth.ane -->
<activity
	android:name="com.google.firebase.auth.internal.FederatedSignInActivity"
	android:excludeFromRecents="true"
	android:exported="true"
	android:launchMode="singleTask"
	android:permission="com.google.firebase.auth.api.gms.permission.LAUNCH_FEDERATED_SIGN_IN"
	android:theme="@android:style/Theme.Translucent.NoTitleBar"/>








<!-- iOS -->

<!-- Add REVERSED_CLIENT_ID from the GoogleService-Info.plist file -->
<key>CFBundleURLTypes</key>
<array>
	<dict>
		<key>CFBundleTypeRole</key>
		<string>Editor</string>
		<key>CFBundleURLName</key>
		<string>google</string>
		<key>CFBundleURLSchemes</key>
		<array>
			<string>{REVERSED_CLIENT_ID}</string>
		</array>
	</dict>
</array>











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
	<extensionID>com.myflashlab.air.extensions.dependency.gson</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.flags</extensionID>
	
  </extensions>
```