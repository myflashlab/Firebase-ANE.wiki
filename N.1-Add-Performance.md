## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add Performance ANE to your app ##
Before adding the Performance (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Performance, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**IMPORTANT:** FirebasePerformance ANE has many APIs dependent on RemoteConfig. You must add all the dependencies and manifest configurations of [RemoteConfig ANE](https://github.com/myflashlab/Firebase-ANE/wiki/C.2-Add-Remote-Config) before trying to run FirebasePerformance.

**AIR manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing ```firebaseCore.ane``` and ```firebaseRemoteConfig.ane```, you need to add the following changes also to make Performance ANE work properly:

```xml

<!-- Required by the firebase_perf.ane -->
<uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>




<!-- 
	Add this meta-data tag under <service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	You should have added the above service tag when you were implementing the FirebaseCore ANE.
-->

<service android:name="com.google.firebase.components.ComponentDiscoveryService" android:exported="false">

	<!--
		Other meta-data tags required by FirebaseCore and other ANEs
	-->


  <!--
		Don't forget to add all the RemoteConfig dependencies and
    manifest configurations
	-->

	<!-- Required by firebase_perf.ane -->
  <meta-data
    android:name="com.google.firebase.components:com.google.firebase.perf.FirebasePerfRegistrar"
    android:value="com.google.firebase.components.ComponentRegistrar"/>

</service>





<!--
  Required by firebase_perf.ane
  Change "air.com.doitflash.firebaseCore" to your own applicationID but keep
  ".firebaseperfprovider" at the end. [your-app-id].firebaseperfprovider
-->
<provider 
  android:name="com.google.firebase.perf.provider.FirebasePerfProvider" 
  android:authorities="air.com.doitflash.firebaseCore.firebaseperfprovider" 
  android:exported="false" 
  android:initOrder="101"/>






<extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->

  <!--
		Don't forget to add all the RemoteConfig dependencies first
		https://github.com/myflashlab/Firebase-ANE/wiki/C.2-Add-Remote-Config
	-->
	
	<!-- Firebase Performance -->
	<extensionID>com.myflashlab.air.extensions.firebase.performance</extensionID>

	<!-- Dependency ANEs for Firebase Performance -->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.perf</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.clearcut</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.phenotype</extensionID>
	
</extensions>
```