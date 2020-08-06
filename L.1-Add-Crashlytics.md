## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add the Crashlytics ANE to your app ##
Before adding the Crashlytics (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add Crashlytics, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the Crashlytics ANE work properly:

### Android
```xml
<android>
    <manifestAdditions>
...
    <!-- 
	Add these inside the main <application tag of your Android section.
	Change "[air.com.site.app]" to your own package name
    -->

    <!-- avoid auto initialization so YOU can decide when to start Crashlytics in your app -->
    <meta-data android:name="firebase_crashlytics_collection_enabled" android:value="false"/>
    <activity android:name="com.myflashlab.firebase.crashlytics.CrashlyticsActivity"/>
...
    </manifestAdditions>
</android>
```

### iOS

```xml
<iPhone>
    <InfoAdditions>    
...
    <!-- avoid auto initialization so YOU can decide when to start Crashlytics in your app -->
    <key>firebase_crashlytics_collection_enabled</key>
    <false/>
...
    </InfoAdditions>    
</iPhone>
```

### Extensions
```xml
<extensions>
...
    <!-- 
        Required ANEs for the Firebase Core ANE comes here first.
        https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
    -->
	
    <!-- To support Firebase Crashlytics -->
    <extensionID>com.myflashlab.air.extensions.firebase.crashlytics</extensionID>
...
</extensions>
```