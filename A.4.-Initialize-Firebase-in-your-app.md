## Initialize Firebase in your app ##
Initializing Firebase in your Adobe Air project is super easy. First you should import the core Firebase class:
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

* If you want to use the [email link signin]() feature of the FirebaseAuth ANE, you need to have activated the DynamicLinks first.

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
	
	<!-- 
		Required by firebase_iid.ane 
		Change "air.com.doitflash.firebaseCore" to your own app package name
	-->
	<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
	<permission android:name="air.com.doitflash.firebaseCore.permission.C2D_MESSAGE" android:protectionLevel="signature" />
	<uses-permission android:name="air.com.doitflash.firebaseCore.permission.C2D_MESSAGE" />
	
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
				
				<!-- Change "air.com.doitflash.firebaseCore" to your own app package name -->
				<data android:scheme="air.com.doitflash.firebaseCore" />
			</intent-filter>
		</activity>
		
		<!-- 
			Required by the firebase_common.ane 
			Change "air.com.doitflash.firebaseCore" to your own app package name
		-->
		<provider
			android:name="com.google.firebase.provider.FirebaseInitProvider"
			android:authorities="air.com.doitflash.firebaseCore.firebaseinitprovider"
			android:exported="false"
			android:initOrder="100" />
			
		<service
			android:name="com.myflashlab.firebase.core.MyFirebaseInstanceIdService"
			android:exported="true">
			<intent-filter>
				<action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
			</intent-filter>
		</service>
		
		<!-- Required by the googlePlayServices_basement.ane -->
		<meta-data 
			android:name="com.google.android.gms.version" 
			android:value="@integer/google_play_services_version" />
		
		<!-- 
			Required by firebase_iid.ane 
			Change "air.com.doitflash.firebaseCore" to your own app package name
		-->
		<receiver
            android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver"
            android:exported="true"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="air.com.doitflash.firebaseCore" />
            </intent-filter>
        </receiver>
		<receiver android:name="com.google.firebase.iid.FirebaseInstanceIdInternalReceiver" android:exported="false" />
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
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.common</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.iid</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.appinvite</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.base</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.basement</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.tasks</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.androidSupport</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.overrideAir</extensionID> <!-- Required for iOS and Android -->
	
	<!-- And finally embed the Firebase core ANE -->
	<extensionID>com.myflashlab.air.extensions.firebase.core</extensionID>
	
  </extensions>
-->
```