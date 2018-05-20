## Firebase Crashlytics ##
Get clear, actionable insight into app issues with this powerful crash reporting solution for Android and iOS. Firebase Crashlytics is a lightweight, realtime crash reporter that helps you track, prioritize, and fix stability issues that erode your app quality. Crashlytics saves you troubleshooting time by intelligently grouping crashes and highlighting the circumstances that lead up to them.

Find out if a particular crash is impacting a lot of users. Get alerts when an issue suddenly increases in severity. Figure out which lines of code are causing crashes.

## Key capabilities ##
Capability | Description
------------ | -------------
Curated crash reports | Crashlytics synthesizes an avalanche of crashes into a manageable list of issues, provides contextual information, and highlights the severity and prevalence of crashes so you can pinpoint the root cause faster. 
Cures for the common crash | Crashlytics offers Crash Insights, helpful tips that highlight common stability problems and provide resources that make them easier to troubleshoot, triage, and resolve. 
Integrated with Analytics | Crashlytics can capture your app's errors as app_exception events in Analytics. The events simplify debugging by giving you access a list of other events leading up to each crash, and provide audience insights by letting you pull Analytics reports for users with crashes. 
Realtime alerts | Get realtime alerts for new issues, regressed issues, and growing issues that might require immediate attention.   

## Implementation path ##
Step | Description
------------ | -------------
Connect your app | Start by adding Firebase to your app in the Firebase console. 
Integrate the SDK | Add the ANE just like all ANEs and setup your manifest .xml file to support Crashlytics
Check reports in the Firebase console | Visit the Firebase console to track, prioritize, and fix issues in your app. 

## Get started with Firebase Crashlytics in Adobe Air ##
* [Add Crashlytics ANE to your project](https://github.com/myflashlab/Firebase-ANE/wiki/L.1-Add-Crashlytics)
* [Test your implementation](https://github.com/myflashlab/Firebase-ANE/wiki/L.2-Test-Implementation)
* [Customize Crash Reports](https://github.com/myflashlab/Firebase-ANE/wiki/L.3-Customize-Reports)
* [Upload .dSYM files for iOS apps](https://github.com/myflashlab/Firebase-ANE/wiki/L.4-Upload-Dsym)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.