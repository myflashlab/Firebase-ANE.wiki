Thanks for your interest in our [Firebase AIR Native Extension](http://www.myflashlabs.com/product/firebase-air-native-extension/). This Wiki includes all the information you would need to setup Firebase services in your AIR app. But before talking about the tech side, let's take a few minutes and see why Firebase is such a big deal.

### What is firebase and what does it do? ###
[In Google words:](https://firebase.google.com/docs/)
>Firebase gives you the tools to develop high-quality apps, grow your user base, and earn more money. We cover the essentials so you can monetize your business and focus on your users. 

Firebase gives you the tools to develop high-quality apps, grow your user base, and earn more money. It covers the essentials so you can monetize your business and focus on your users.

We believe that the Firebase project is awesome and will help mobile app developers BIG time. It will cut down the amount of time you would spend on setting up server-side logics and besides that, it ensures that your content will always be available to your users as fast as possible. No matter how large your app would grow, your Firebase server-side configuration can also grow with that and you don't have to worry about server costs and setup troubles.

Moreover, Firebase [pricing plan](https://firebase.google.com/pricing/) is unbelievably generous! You can start with a free plan and upgrade only if your app is a hit. You pay as you go, risk free! Below is the list of all the current services which Firebase provides that we have developed AIR Native Extensions for.

* [Analytics](https://www.myflashlabs.com/product/analytics-firebase-air-native-extension/) Reimagine analytics for mobile 
* [Cloud Messaging (FCM)](https://www.myflashlabs.com/product/fcm-firebase-air-native-extension/) Deliver and receive messages across platforms reliably 
* [Authentication](https://www.myflashlabs.com/product/authentication-firebase-air-native-extension/) Reduce friction with robust authentication 
* [Firestore](https://www.myflashlabs.com/product/firestore-firebase-air-native-extension/) Store and sync app data at global scale
* [Realtime Database](https://www.myflashlabs.com/product/realtime-database-firebase-air-native-extension/) Store and sync app data in realtime 
* [Functions](https://www.myflashlabs.com/product/functions-firebase-air-native-extension/) Run backend code in response to events
* [Storage](https://www.myflashlabs.com/product/storage-firebase-air-native-extension/) Store files with ease 
* [Remote Config](https://www.myflashlabs.com/product/remote-config-firebase-air-native-extension/) Customize your app on the fly 
* [Performance](https://www.myflashlabs.com/product/performance-firebase-air-native-extension) Gain insight into your app's performance issues. 
* [Crashlytics](https://www.myflashlabs.com/product/crashlytics-firebase-air-native-extension/) Keep your app stable  
* [Dynamic Links](https://www.myflashlabs.com/product/dynamic-links-firebase-air-native-extension) Send users to the right place inside your app 
* [MLKit](https://www.myflashlabs.com/product/mlkit-firebase-air-native-extension) Empower your users to share your app 

With the Firebase Air Native Extension, we are providing you with native access to all these Firebase features.

### How should I start using Firebase in my Air app? ###
We have transpiled every Firebase library to ActionScript through our pile of Firebase ANEs. You can use only the ANEs you need. All of our Firebase ANEs will run on top of the FirebaseCore.ane. For instance, if you wish to use the Firebase Cloud Messaging service, FCM, you would need to embed the Core Firebase ANE first and then embed the FCM ane and then, you will have access to all the features that FCM provides.

To begin with, read the [**get started**](https://github.com/myflashlab/Firebase-ANE/wiki/A.-Get-Started) section on the right side of this Wiki page. Also you will enjoy watching this introduction video:  

[![Firebase introduction](https://img.youtube.com/vi/iosNuIdQoy8/0.jpg)](http://www.youtube.com/watch?v=iosNuIdQoy8)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in AdobeAIR mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of AdobeAIR community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in AdobeAIR, then you are in the right place.