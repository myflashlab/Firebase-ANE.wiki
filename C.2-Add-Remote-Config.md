## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Set parameter values on the server (as needed) ##
1. In the [Firebase console](https://firebase.google.com/console/), open your project.
2. Select **Remote Config** from the menu to view the Remote Config dashboard.
3. Define parameters with the same names as the parameters that you defined in your app. For each parameter, you can set a default value (which will eventually override the in-app default value) and you can also set conditional values. To learn more, see [Remote Config Parameters and Conditions](https://firebase.google.com/docs/remote-config/parameters).

## Add the Remote Config ANE to your app ##
Before adding the Remote Config (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Remote Config, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the RemoteConfig ANE work properly:

```xml

<!-- 
	Add this meta-data tag under <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	You should have added the above service tag when you were implementing the FirebaseCore ANE.
-->

<service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	<!--
		Other meta-data tags required by other ANEs.
	-->

	<!-- Required by firebase_config.ane -->
	<meta-data
		android:name="com.google.firebase.components:com.google.firebase.remoteconfig.RemoteConfigRegistrar"
		android:value="com.google.firebase.components.ComponentRegistrar"/>

	<!-- Required by firebase_abt.ane -->
	<meta-data
		android:name="com.google.firebase.components:com.google.firebase.abt.component.AbtRegistrar"
		android:value="com.google.firebase.components.ComponentRegistrar"/>

</service>




  <extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase Remote Config -->
	<extensionID>com.myflashlab.air.extensions.firebase.remoteConfig</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.config</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.abt</extensionID>
	
  </extensions>
```