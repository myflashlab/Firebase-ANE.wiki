## Connect your AdobeAIR app to Firebase ##
1. Make sure you are considering the [minimum requirements](https://github.com/myflashlab/Firebase-ANE/wiki/A.1.-Prerequisites) for running Firebase.
2. [Install the Firebase SDK.](https://github.com/myflashlab/Firebase-ANE/wiki/A.2.-Add-Firebase-to-your-app)
3. In the [Firebase console](https://firebase.google.com/console/), add your app to your Firebase project. 

## Add MLKit ANE to your app ##
Before adding MLKit (or any of the other Firebase child ANEs) to your AdobeAIR app, you need to make sure you have setup the [firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.3.-Add-the-SDK) correctly in your project. **IMPORTANT:** To add MLKit, you need to add the required ANEs and Frameworks to your project. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Air manifest .xml file**  
Beside changes you need to make to your manifest .xml file when implementing the ```firebaseCore.ane``` you need to add the following changes also to make the MLKit ANE work properly:

```xml

<!--
    Optional but recommended: If you use the on-device API, configure your app to automatically
    download the ML model to the device after your app is installed from the Play Store.
-->
<meta-data
    android:name="com.google.firebase.ml.vision.DEPENDENCIES"
    android:value="ocr"/>
    <!-- To use multiple models: android:value="ocr,model2,model3" -->



  <extensions>
	
	<!-- 
		Required ANEs for the Firebase Core ANE comes here first.
		https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app
	-->
	
	<!-- Firebase MLKIT -->
    <extensionID>com.myflashlab.air.extensions.firebase.mlkit</extensionID>

    <!-- Dependency ANEs for Firebase MLKIT -->
    <extensionID>com.myflashlab.air.extensions.dependency.firebase.ml</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.tensorflow</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.vision</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.clearcut</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.phenotype</extensionID>
    <extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.flags</extensionID>
	
  </extensions>
```

## Add MLKit iOS Resources ##
In the Firebase iOS SDK [you downloaded](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md), go to ```MLVisionFaceModel/Resources``` and ```MLVisionTextModel/Resources``` then copy 

* GoogleMVFaceDetectorResources.bundle
* GoogleMVTextDetectorResources.bundle

to the bin folder of your AIR project. (next to your main app's .swf file at the root of your app) Make sure these files are included in your app package.