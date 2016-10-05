## Firebase Storage ##
Firebase Storage is built for app developers who need to store and serve user-generated content, such as photos or videos. Firebase Storage provides secure file uploads and downloads for your Firebase apps, regardless of network quality. You can use it to store images, audio, video, or other user-generated content. Firebase Storage is backed by [Google Cloud Storage](https://cloud.google.com/storage), a powerful, simple, and cost-effective object storage service.

## Key capabilities ##
Capability | Description
------------ | -------------
Robust | Firebase Storage performs uploads and downloads regardless of network quality. Uploads and downloads are robust, meaning they restart where they stopped, saving your users time and bandwidth.
Secure | Firebase Storage integrates with Firebase Authentication to provide simple and intuitive authentication for developers. You can use our declarative security model to allow access based on filename, size, content type, and other metadata. 
Scalable | Firebase Storage is backed by Google Cloud Storage for petabyte scale when your app goes viral. Effortlessly grow from prototype to production using the same infrastructure that powers Snapchat. 

## How does it work? ##
Read Google original documentation [here](https://firebase.google.com/docs/storage/#how_does_it_work).

## Implementation path ##
Step | Description
------------ | -------------
Integrate the Firebase Storage SDKs | Add the Core ANE and then the Storage ANE into your project.
Create a Reference | Reference the path to a file, such as "images/mountains.png", to upload, download, or delete it. 
Upload or Download | Upload or download to native types in memory or on disk.
Secure your Files | Use [Firebase Storage Security Rules](https://firebase.google.com/docs/storage/security/start) to secure your files.  

## Get started with Firebase Storage in Adobe Air ##
* [Add Storage ANE to your project](https://github.com/myflashlab/Firebase-ANE/wiki/E.1-Add-Storage)
* [How to initialize Firebase Storage ANE](https://github.com/myflashlab/Firebase-ANE/wiki/E.2-Init-Storage)
* [How to upload files to Firebase Storage](https://github.com/myflashlab/Firebase-ANE/wiki/E.3-Upload-Files)
* [How to download files from Storage to your Air app](https://github.com/myflashlab/Firebase-ANE/wiki/E.4-Download-Files)
* [How to use file metadata](https://github.com/myflashlab/Firebase-ANE/wiki/E.5-Use-File-Metadata)
* [How to delete files in storage references](https://github.com/myflashlab/Firebase-ANE/wiki/E.6-Delete-Files)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.