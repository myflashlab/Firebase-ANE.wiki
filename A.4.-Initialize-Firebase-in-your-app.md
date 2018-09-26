## Initialize Firebase in your app ##
Initializing Firebase in your AdobeAIR project is super easy. First you should import the core Firebase package:
```actionscript
import com.myflashlab.air.extensions.firebase.core.*;
```
Then, simply call:
```actionscript
Firebase.init();
```
* Firebase must be initialized in your app as soon as possible. The best location for initializing the Firebase ANE, is in the constructor function of your app document-class.

* The ```Firebase.init();``` method returns a Boolean value which indicates if the ANE has been able to correctly locate the Firebase config files. If you have not yet added the config files to your project, make sure to read [this Wiki](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app).

* If you are trying to enable DynamicLinks in your app, you need to pass ```true``` to the Firebase init method. ```Firebase.init(true);```

* FirebaseAuth ANE, has many APIs based on DynamicLinks and Invites ANEs. To avoid unpredicted errors, implement DynamicLinks and Invites to your app prior to implementing the Auth ANE.

* If you want to use the phone number authentcation with the FirebaseAuth ANE, you need to have activated the FirebaseMessaging, the FCM, ANE first.

* Run your app on a real device not on a simulator.

-----------------------
Before running your app, you should make sure your Air manifest .xml file is configured correctly. The ```firebaseCore.ane``` requires you to configure your manifest file as follow. Other Firebase features may need additional setups which will be explained in their own documentations.

```xml
<!--
FOR ANDROID:
-->
<manifest android:installLocation="auto">
	
	<uses-permission android:name="android.permission.INTERNET" />
	<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WAKE_LOCK"/>
	
	<uses-sdk android:targetSdkVersion="26" />
	
	<!-- 
		Required by firebase_iid.ane 
		Change "[YOUR_APP_PACKAGE_NAME]" to your own app package name
	-->
	<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
	<permission android:name="[YOUR_APP_PACKAGE_NAME].permission.C2D_MESSAGE" android:protectionLevel="signature" />
	<uses-permission android:name="[YOUR_APP_PACKAGE_NAME].permission.C2D_MESSAGE" />
	
	<application android:name="android.support.multidex.MultiDexApplication">
		
		<activity>
			<intent-filter>
				<action android:name="android.intent.action.MAIN" />
				<category android:name="android.intent.category.LAUNCHER" />
			</intent-filter>
			<intent-filter>
				<action android:name="android.intent.action.VIEW" />
				<category android:name="android.intent.category.BROWSABLE" />
				<category android:name="android.intent.category.DEFAULT" />
				
				<!-- Change "[YOUR_APP_PACKAGE_NAME]" to your own app package name -->
				<data android:scheme="[YOUR_APP_PACKAGE_NAME]" />
			</intent-filter>
		</activity>

		<!-- Required by the firebase_analyticsImpl.ane & firebase-analytics.ane -->
        <receiver
            android:name="com.google.android.gms.measurement.AppMeasurementReceiver"
            android:enabled="true"
            android:exported="false"/>
        <service
            android:name="com.google.android.gms.measurement.AppMeasurementService"
            android:enabled="true"
            android:exported="false"/>
        <service
            android:name="com.google.android.gms.measurement.AppMeasurementJobService"
            android:enabled="true"
            android:exported="false"
            android:permission="android.permission.BIND_JOB_SERVICE"/>
        <receiver
            android:name="com.google.android.gms.measurement.AppMeasurementInstallReferrerReceiver"
            android:enabled="true"
            android:exported="true"
            android:permission="android.permission.INSTALL_PACKAGES">
            <intent-filter>
                <action android:name="com.android.vending.INSTALL_REFERRER"/>
            </intent-filter>
        </receiver>
		
		<!-- 
			Required by the firebase_common.ane 
			Change "[YOUR_APP_PACKAGE_NAME]" to your own app package name
		-->
		<provider
			android:name="com.google.firebase.provider.FirebaseInitProvider"
			android:authorities="[YOUR_APP_PACKAGE_NAME].firebaseinitprovider"
			android:exported="false"
			android:initOrder="100" />
			
		<service android:name="com.google.firebase.components.ComponentDiscoveryService">

            <!-- Required by firebase_iid.ane -->
            <meta-data
                android:name="com.google.firebase.components:com.google.firebase.iid.Registrar"
                android:value="com.google.firebase.components.ComponentRegistrar"/>

            <!-- Required by firebase_measurementConnectorImpl.ane -->
            <meta-data
                android:name="com.google.firebase.components:com.google.firebase.analytics.connector.internal.AnalyticsConnectorRegistrar"
                android:value="com.google.firebase.components.ComponentRegistrar"/>

        </service>
		
		<!-- Required by the googlePlayServices_basement.ane -->
		<meta-data 
			android:name="com.google.android.gms.version" 
			android:value="@integer/google_play_services_version" />
		
		<!-- 
			Required by firebase_iid.ane 
			Change "[YOUR_APP_PACKAGE_NAME]" to your own app package name
		-->
		<receiver
            android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver"
            android:exported="true"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="[YOUR_APP_PACKAGE_NAME]" />
            </intent-filter>
        </receiver>
		<service android:name="com.google.firebase.iid.FirebaseInstanceIdService" android:exported="true">
            <intent-filter android:priority="-500">
                <action android:name="com.google.firebase.INSTANCE_ID_EVENT" />
            </intent-filter>
        </service>
		
		<!-- Required by googlePlayServices_base.ane -->
		<activity android:name="com.google.android.gms.common.api.GoogleApiActivity"
                  android:theme="@android:style/Theme.Translucent.NoTitleBar"
                  android:exported="false"/>
		
	</application>
</manifest>





<!--
FOR iOS:
-->
	<InfoAdditions>
		
		<!--iOS 8.0 or higher can support this ANE-->
		<key>MinimumOSVersion</key>
		<string>8.0</string>
		
	</InfoAdditions>
	
	
	
	
	
<!--
Embedding the ANE:
-->
  <extensions>
	
	<!-- FirebaseCore ANE -->
    <extensionID>com.myflashlab.air.extensions.firebase.core</extensionID>

    <!-- Dependency ANEs for FirebaseCore -->
    <extensionID>com.myflashlab.air.extensions.dependency.overrideAir</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.androidSupport.arch</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.androidSupport.core</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.androidSupport.v4</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.analytics</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.analytics.impl</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.common</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.iid</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.measurement.connector</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.measurement.connector.impl</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.ads</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.base</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.basement</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.measurementBase</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.stats</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.tasks</extensionID>
	
  </extensions>
-->
```