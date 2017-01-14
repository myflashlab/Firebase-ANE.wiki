## Firebase Dynamic Links ##
Firebase Dynamic Links are links that work the way you want, on multiple platforms, and whether or not your app is already installed.

With Dynamic Links, your users get the best available experience for the platform they open your link on. If a user opens a Dynamic Link on iOS or Android, they can be taken directly to the linked content in your native app. If a user opens the same Dynamic Link in a desktop browser, they can be taken to the equivalent content on your website.

In addition, Dynamic Links work across app installs: if a user opens a Dynamic Link on iOS or Android and doesn't have your app installed, the user can be prompted to install it; then, after installation, your app starts and can access the link. 

## How does it work? ##
You create a Dynamic Link either by using the Firebase console, using a REST API, or by forming a URL by adding Dynamic Link parameters to a domain specific to your app. These parameters specify the links you want to open, depending on the user's platform and whether your app is installed.

When a user opens one of your Dynamic Links, if your app isn't yet installed, the user is sent to the Play Store or App Store to install your app (unless you specify otherwise), and your app opens. You can then retrieve the link that was passed to your app and handle the link as appropriate for your app.

## Implementation path ##
Step | Description
------------ | -------------
Set up Firebase and the Dynamic Links ANE | Enable Firebase Dynamic Links for your Firebase project in the Firebase console. Then, include the Dynamic Links ANE in your app.
Create Dynamic Links | You can create Dynamic Links programmatically or by using the Firebase console.
Handle Dynamic Links in your app | When your app opens, use the Dynamic Links SDK to check if a Dynamic Link was passed to it. If so, get the link from the Dynamic Link data and handle the link as necessary.
View analytics data | Track the performance of your Dynamic Links in the Firebase console.

## Get started with Firebase Dynamic Links in Adobe Air ##
* [Add DynamicLinks to your project](https://github.com/myflashlab/Firebase-ANE/wiki/I.1-Add-Dynamic-links)
* [How to initialize DynamicLinks](https://github.com/myflashlab/Firebase-ANE/wiki/I.2-Init-Dynamic-links)
* [Create Dynamic Links](https://github.com/myflashlab/Firebase-ANE/wiki/I.3-Create-Dynamic-Links)
* [Receive Dynamic Links](https://github.com/myflashlab/Firebase-ANE/wiki/I.4-Receive-Dynamic-Links)
* [View Analytics Data](https://github.com/myflashlab/Firebase-ANE/wiki/I.5-View-Analytics-Data)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.