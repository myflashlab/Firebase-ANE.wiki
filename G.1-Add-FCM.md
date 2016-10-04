## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the FCM ANE to your app ##
Before adding the FCM (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the FCM, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**AIR manifest .xml file**
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the FCM ANE works properly:

```xml
<android>
	<manifestAdditions>
		<manifest android:installLocation="auto">
			<application>
				
				<!-- 
					Other settings required by the Firebase core or other ANEs...
				-->
				
				<activity>
					<intent-filter>
						<action android:name="android.intent.action.MAIN" />
						<category android:name="android.intent.category.LAUNCHER" />
					</intent-filter>
					<intent-filter>
						<action android:name="android.intent.action.VIEW" />
						<category android:name="android.intent.category.BROWSABLE" />
						<category android:name="android.intent.category.DEFAULT" />
						
						<!--
							You must add your full app package name starting with "air." 
							so FCM notifications can open your app when they are touched.
						-->
						<data android:scheme="air.your.app.package.name" />
					</intent-filter>
				</activity>
				
				<!-- Required by firebase_messaging.ane -->
				<service android:name="com.myflashlab.firebase.fcm.MyFirebaseMessagingService">
					<intent-filter>
						<action android:name="com.google.firebase.MESSAGING_EVENT"/>
					</intent-filter>
				</service>
				<service android:name="com.myflashlab.firebase.fcm.MyFirebaseInstanceIDService">
					<intent-filter>
						<action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
					</intent-filter>
				</service>
				
			</application>
		</manifest>
	</manifestAdditions>
</android>



<iPhone>
	<InfoAdditions>
		
		<!-- 
			Other settings required by the Firebase core or other ANEs...
		-->
		
		<!-- Required by firebase_messaging.ane -->
		<key>UIBackgroundModes</key>
		<array>
			<string>remote-notification</string>
		</array>
		
	</InfoAdditions>
	
	<requestedDisplayResolution>high</requestedDisplayResolution>
	
	<Entitlements>
	
		<!--
			Open your *.mobileprovision file with a text editor and find
			the Entitlements tag. copy it all here like the sample below.
			
			BUT, make sure you are reading the comments below to know what
			you have to change when you are trying to build for adhoc or
			distribution vs development mode.
		-->
		
		<key>keychain-access-groups</key>
		<array>
			<string>57AX1RU6SZ.*</string>		
		</array>
		
		<!-- 
			set to 'true' when debugging your app and set to 'false' when 
			building for adhoc or distribution.
		-->
		<key>get-task-allow</key>
		<true/>
		
		<key>application-identifier</key>
		<string>57AX1RU6SZ.your.app.package.name</string>
		<key>com.apple.developer.team-identifier</key>
		<string>57AX1RU6SZ</string>
		
		<!-- 
			set to 'development' when debugging your app and set to 
			'production' when building for adhoc or distribution.
		-->
		<key>aps-environment</key>
		<string>development</string>
		
		<!-- 
			Apple has silently added this key which is required ONLY 
			when you are trying to upload your binary to itunesconnect 
		-->
		<!--<key>beta-reports-active</key>
		<false/>-->	
	
	</Entitlements>
	
</iPhone>



<extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase FCM -->
	<extensionID>com.myflashlab.air.extensions.firebase.fcm</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.messaging</extensionID>
	
</extensions>
```