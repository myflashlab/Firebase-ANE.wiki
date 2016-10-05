## Firebase Crash ##
Crash Reporting creates detailed reports of the errors in your app. Errors are grouped into clusters of similar stack traces and triaged by the severity of impact on your users. In addition to automatic reports, you can log custom events to help capture the steps leading up to a crash.

Crash Reporting is currently in [beta release](https://support.google.com/firebase/answer/7011258) while we resolve some known issues on [Android](https://firebase.google.com/docs/crash/android#known-issues) and [iOS](https://firebase.google.com/docs/crash/ios#known-issues).

## Key capabilities ##
Capability | Description
------------ | -------------
Monitor fatal and non-fatal errors | Monitor fatal errors in iOS and fatal and non-fatal errors in Android. Reports are triaged by the severity of impact on users.
Collect the data you need to diagnose problems | Each report contains a full stack trace as well as device characteristics, performance data, and user circumstances when the error took place. Similar reports are automatically clustered to make it easier to identify related bugs.  
Integrate with Analytics | Errors captured are set as app_exception events in Analytics, allowing you to filter audiences based on who sees errors.
Free and easy | Crash Reporting is free to use. Once you've added Firebase to your app, it's just a few lines of code to enable comprehensive error reporting. 

## Implementation path ##
Step | Description
------------ | -------------
Connect your app | Add the Core ANE and then the Crash ANE into your project. Crash Reporting is enabled as soon as you add the necessary dependencies to your Podfile on iOS or Gradle file on Android. Once enabled, crash data will begin appearing in the Firebase console. 
Add custom logs | Custom log messages supplement the details automatically sent in a crash report. Pass custom data as a string to ```Crash.log()```, and you'll see the results in the Firebase console.

## User privacy ##
[Firebase Crash Reporting does not itself collect any personally identifiable information...](https://firebase.google.com/docs/crash/#user_privacy)

## Get started with Firebase Crash in Adobe Air ##
* [Add Crash ANE to your project](https://github.com/myflashlab/Firebase-ANE/wiki/F.1-Add-Crash)
* [How to work with the Crash ANE](https://github.com/myflashlab/Firebase-ANE/wiki/F.2-Init-Crash)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.