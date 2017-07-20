## Connect your Adobe Air app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the Analytics ANE to your app ##
Before adding the Analytics (or any of the other Firebase child ANEs) to your Adobe Air app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add the Analytics, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**AIR manifest .xml file**
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the Analytics ANE work properly:

```xml
<android>
	<manifestAdditions>
		<manifest android:installLocation="auto">
			<application>
				
				<!-- 
					Other settings required by the Firebase core or other ANEs...
				-->
				
				<!-- Required by firebase_analyticsImpl.ane and firebase-analytics.ane -->
				<receiver
					android:name="com.google.android.gms.measurement.AppMeasurementReceiver"
					android:enabled="true" 
					android:exported="false">
				</receiver>
				<receiver 
					android:name="com.google.android.gms.measurement.AppMeasurementInstallReferrerReceiver" 
					android:permission="android.permission.INSTALL_PACKAGES" 
					android:enabled="true">
					<intent-filter>
						<action android:name="com.android.vending.INSTALL_REFERRER"/>
					</intent-filter>
				</receiver>
				<service
					android:name="com.google.android.gms.measurement.AppMeasurementService"
					android:enabled="true"
					android:exported="false"/>
					
				<service
                    android:name="com.google.android.gms.measurement.AppMeasurementJobService"
                    android:permission="android.permission.BIND_JOB_SERVICE"
                    android:enabled="true"
                    android:exported="false"/>
				
			</application>
		</manifest>
	</manifestAdditions>
</android>




<extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- To support Firebase Analytics -->
	<extensionID>com.myflashlab.air.extensions.firebase.analytics</extensionID>
	
	<!-- 
		Download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE
		These dependencies are not required on the iOS side.
	-->
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.analytics</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.firebase.analytics.impl</extensionID>
	
</extensions>
```