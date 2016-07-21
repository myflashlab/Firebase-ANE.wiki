**NOTICE: Firebase ANE is currently in Beta mode and is not yet available to public. Make sure you are registered in our [newsletter](http://www.myflashlabs.com/contact/) to be notified as soon as it's ready. You may also watch the approximate release dates of each Firebase child ANE [here](https://github.com/myflashlab/Firebase-ANE/milestones) Moreover, you may participate in the beta testing program and have early access to Firebase ANEs by dropping us an email from [here](http://www.myflashlabs.com/contact/).**
--------------------------------------------------

Thanks for your interest in our [Firebase Air Native Extension](http://www.myflashlabs.com/product/firebase-air-native-extension/). This Wiki includes all the information you would need to setup Firebase services in your Air app. But before talking about the tech side, let's take a few minutes and see why Firebase is such a big deal.

### What is firebase and what does it do? ###
[In Google words](https://firebase.google.com/docs/), Firebase is:
>Firebase gives you the tools to develop high-quality apps, grow your user base, and earn more money. We cover the essentials so you can monetize your business and focus on your users. 

If you're not already familiar with Firebase, the description above would seem too abstract, too general. So, let me put it this way, Firebase is one of the most popular replacements for Parse and since [Parse shutdown](http://blog.parse.com/announcements/moving-on/), Google invested hugely on the Firebase project to improve it in the best possible way. The release of Firebase V3.x.x was huge and their main landing page moved from *firebase.com* to *firebase.google.com* with [this announcement from James Tamplin](https://firebase.googleblog.com/2016/05/firebase-expands-to-become-unified-app-platform.html).
> Firebase is expanding to become a unified app platform for Android, iOS and mobile web development.

I believe that the Firebase project is awesome and will help mobile app developers BIG time. It will cut down the amount of time you would spend on setting up server-side logics and besides that, it ensures that your content will always be available to your users as fast as possible. No matter how large your app would grow, your Firebase server-side configuration can also grow with that and you don't have to worry about server costs and setup troubles.

Moreover, Firebase [pricing plan](https://firebase.google.com/pricing/) is unbelievably generous! You can start with a free plan and upgrade only if your app is a hit. You pay as you go, risk free! Below is the list of all the current services that Firebase provides.

* [Analytics](https://firebase.google.com/docs/analytics/) Reimagine analytics for mobile 
* [Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging/) Deliver and receive messages across platforms reliably 
* [Authentication](https://firebase.google.com/docs/auth/) Reduce friction with robust authentication 
* [Realtime Database](https://firebase.google.com/docs/database/) Store and sync app data in realtime 
* [Storage](https://firebase.google.com/docs/storage/) Store files with ease 
* [Remote Config](https://firebase.google.com/docs/remote-config/) Customize your app on the fly 
* [Crash Reporting](https://firebase.google.com/docs/crash/) Keep your app stable 
* [Notifications](https://firebase.google.com/docs/notifications/) Engage with users at the right moment 
* [App Indexing](https://firebase.google.com/docs/app-indexing/) Drive organic search traffic to your app 
* [Dynamic Links](https://firebase.google.com/docs/dynamic-links/) Send users to the right place inside your app 
* [Invites](https://firebase.google.com/docs/invites/) Empower your users to share your app 
* [AdWords](https://firebase.google.com/docs/adwords/) Acquire users with the reach of Google 
* [Admob](https://firebase.google.com/docs/admob/) Monetize through engaging ads 

With the Firebase Air Native Extension, we are providing you with native access to all these Firebase features.

### Why should I use Firebase? ###
You will simply save a lot of time and money if you decide to use Firebase. Just do the calculation! Making the decision to use Firebase is entierly up to you. Though, there are a few kinds of questions you might face soon or later when you are learning more about Firebase which I try to answer them in simple words right here:

1. **[GCM is depricated](https://developers.google.com/android/reference/com/google/android/gms/gcm/GoogleCloudMessaging) in favour of FCM. Does that mean that I am forced to move to Firebase?** No, you're not forced! Our [GCM ANE](http://www.myflashlabs.com/product/gcm-ane-adobe-air-native-extension/) will continue to work as Google has said that. If you are using GCM, and you have already setup your server with that, you can continue working with that with no problem.
2. **Admob is now part of Firebase. Does it mean that I have to enable the Firebase ANE in my app?** No you don't, we have updated our [Admob ANE](http://www.myflashlabs.com/product/firebase-admob-air-native-extension/) so it can be used with or without Firebase. It's totally optional.
3. **My app is already online working with my own VPS/dedicated server, can I move to Firebase?** Of course you can! You just need to make sure you are transferring the data correctly to your Firebase database/storage. It can be a hard transition based on how your app works, but it's doable. besides that, you can move only part of your data to Firebase, for example you can move your server side files only to Firebase and leave the database as it is, or vice versa.

### How should I start using Firebase in my Air app? ###
Don't be fooled by the long list of features Firebase provides! We have transpiled every Firebase library to ActionScript through our pile of Firebase ANEs. You can use only the ANEs you need. All of our Firebase ANEs will run over the FirebaseCore.ane. For instance, if you wish to use the Firebase Cloud Messaging service, FCM, you would need to embed the Core Firebase ANE first and then embed the FCM ane and then, you will have access to all the features that FCM provides.

To begin with, read the [**get started**](https://github.com/myflashlab/Firebase-ANE/wiki/A.-Get-Started) section on the right side of this Wiki page. Also you will enjoy watching this introduction video:  

[![Firebase introduction](http://img.youtube.com/vi/O17OWyx08Cg/0.jpg)](http://www.youtube.com/watch?v=O17OWyx08Cg)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.