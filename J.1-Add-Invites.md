# Firebase Invites is deprecated. It's functionality is moved into [DynamicLinks ANE](https://github.com/myflashlab/Firebase-ANE/wiki/I.3-Create-Dynamic-Links). #

## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 
4. Make sure you have added your app SHA certificate fingerprints on the Android side. (Firebase console > select your app > on the ```Overview``` page select the ```settings``` option of your Android app > On the general tab of the settings page, scroll down and you will see a ```ADD FINGERPRINT``` button. *If you don't know how to find out your app's SHA-1 and SHA-256, [read this post](http://www.myflashlabs.com/generate-sha-signing-certificate-fingerprints-air-apps/)*

## Add Invites ANE to your app ##
Before adding Invites (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. To add Invites, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

Adding Invites is very similar to other Firebase child ANEs but it is slightly different and that's because Invites is built on top of Dynamic Links. This means that you will not be able to use this ANE unless you have already added Dynamic Links to your app. So, if you are new to firebase, leave this page here and instead go to the [Dynamic Links wiki](https://github.com/myflashlab/Firebase-ANE/wiki/I.-Dynamic-Links) and first make sure you have it all setup and ready. Then, get back here and continue with Invites.

## Add Invites iOS Resources ##
In the Firebase iOS SDK [you downloaded](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md), go to ```Invites\Resources``` and copy all the ```*.bundle``` files to the bin folder of your AIR project. (next to your main app's .swf file)
```
GINInviteResources.bundle
GoogleSignIn.bundle
GPPACLPickerResources.bundle
```

**AIR manifest .xml file**  
To setup Invites in your app, you first need to setup [Firebase Core](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app), then you must add changes explained for [Dynamic links](https://github.com/myflashlab/Firebase-ANE/wiki/I.1-Add-Dynamic-links#add-the-analytics-ane-to-your-app). Finally you need to add the following to your manifest to make sure Invites can work correctly in your app:

```xml
<iPhone>
    <InfoAdditions>
	
		<!-- 
            Other settings required by the Firebase core or other ANEs...
        -->
        
		<!-- 
			Required by firebaseInvites.ane
			Change google client id to your own. Find it in GoogleService-Info.plist
			under <key>REVERSED_CLIENT_ID</key> tag
		-->
		<key>CFBundleURLTypes</key>
		<array>
			<dict>
				<key>CFBundleTypeRole</key>
				<string>Editor</string>
				<key>CFBundleURLName</key>
				<string>google</string>
				<key>CFBundleURLSchemes</key>
				<array>
					<string>com.googleusercontent.apps.163763113291-5j7w6ara6rgafjub3636in7h8q2lgbeb</string>
				</array>
			</dict>
		</array>
		
	</InfoAdditions>
	
</iPhone>




<extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
		
		Make sure you have already added DynamicLinks to your project before trying to use the Invites.
	-->
	
	<!-- To support Firebase Invites -->
	<extensionID>com.myflashlab.air.extensions.firebase.invites</extensionID>
	
</extensions>
```

