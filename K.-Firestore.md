## Firebase Firestore ##
Cloud Firestore is a flexible, scalable database for mobile, web, and server development from Firebase and Google Cloud Platform. Like Firebase Realtime Database, it keeps your data in sync across client apps through realtime listeners and offers offline support for mobile and web so you can build responsive apps that work regardless of network latency or Internet connectivity. Cloud Firestore also offers seamless integration with other Firebase and Google Cloud Platform products, including Cloud Functions.

**Cloud Firestore is currently in beta release**. Feature availability and support for product integrations and platforms will continue to improve as the product matures. For more information on existing limitations in Cloud Firestore, see the [limits and quotas documentation](https://firebase.google.com/docs/firestore/quotas)

## Key capabilities ##
Capability | Description
------------ | -------------
Flexibility | The Cloud Firestore data model supports flexible, hierarchical data structures. Store your data in documents, organized into collections. Documents can contain complex nested objects in addition to subcollections. 
Expressive querying |  In Cloud Firestore, you can use queries to retrieve individual, specific documents or to retrieve all the documents in a collection that match your query parameters. Your queries can include multiple, chained filters and combine filtering and sorting. They're also indexed by default, so query performance is proportional to the size of your result set, not your data set. 
Realtime updates |  Like Realtime Database, Cloud Firestore uses data synchronization to update data on any connected device. However, it's also designed to make simple, one-time fetch queries efficiently. 
Offline support |  Cloud Firestore caches data that your app is actively using, so the app can write, read, listen to, and query data even if the device is offline. When the device comes back online, Cloud Firestore synchronizes any local changes back to Cloud Firestore. 
Designed to scale |  Cloud Firestore brings you the best of Google Cloud Platform's powerful infrastructure: automatic multi-region data replication, strong consistency guarantees, atomic batch operations, and real transaction support. We've designed Cloud Firestore to handle the toughest database workloads from the world's biggest apps. 

## How does it work? ##
Cloud Firestore is a cloud-hosted, NoSQL database that your iOS, Android, and web apps can access directly via native SDKs. Cloud Firestore is also available in native Node.js, Java, Python, and Go SDKs, in addition to REST and RPC APIs.

Following Cloud Firestore's NoSQL data model, you store data in documents that contain fields mapping to values. These documents are stored in collections, which are containers for your documents that you can use to organize your data and build queries. Documents support many different data types, from simple strings and numbers, to complex, nested objects. You can also create subcollections within documents and build hierarchical data structures that scale as your database grows. The Cloud Firestore [data model](https://firebase.google.com/docs/firestore/data-model) supports whatever data structure works best for your app.

Additionally, querying in Cloud Firestore is expressive, efficient, and flexible. Create shallow queries to retrieve data at the document level without needing to retrieve the entire collection, or any nested subcollections. Add sorting, filtering, and limits to your queries or cursors to paginate your results. To keep data in your apps current, without retrieving your entire database each time an update happens, add realtime listeners. Adding realtime listeners to your app notifies you with a data snapshot whenever the data your client apps are listening to changes, retrieving only the new changes.

Protect access to your data in Cloud Firestore with Firebase Authentication and Cloud Firestore Security Rules for Android, iOS, and JavaScript, or Identity and Access Management (IAM) for server-side languages.

## Implementation path ##
Step | Description
------------ | -------------
Integrate the Cloud Firestore SDKs | Quickly include clients via well polished ANEs from Myflashlabs.
Secure your data | Use Cloud Firestore Security Rules or Identity and Access Management (IAM) to secure your data for mobile/web and server development, respectively.
Add Data | Create documents and collections in your database. 
Get Data | Create queries or use realtime listeners to retrieve data from the database.

## Get started with Firestore in Adobe Air ##
* [Add Firestore to your project](https://github.com/myflashlab/Firebase-ANE/wiki/K.1-Add-Firestore)
* [Initialize Firestore API](https://github.com/myflashlab/Firebase-ANE/wiki/K.2-Init-Firestore)
* [Add Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.3-Add-Data)
* [Transactions and Batched Writes](https://github.com/myflashlab/Firebase-ANE/wiki/K.4-Transactions-Batched-Writes)
* [Delete Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.5-Delete-Data)
* [Manage Cloud Firestore with the Firebase Console](https://github.com/myflashlab/Firebase-ANE/wiki/K.6-Manage-With-Console)
* [Query - Get Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.7-Query-Get-Data)
* [Query - Get Realtime Updates](https://github.com/myflashlab/Firebase-ANE/wiki/K.7-Query-Get-Realtime-Updates)
* [Query - Simple and Compound Queries](https://github.com/myflashlab/Firebase-ANE/wiki/K.8-Simple-and-Compound-Queries)
* [Query - Order and Limit Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.9-Order-and-Limit-Data)
* [Query - Paginate Data With Query Cursors](https://github.com/myflashlab/Firebase-ANE/wiki/K.10-Paginate-with-Query-Cursors)
* [Query - Manage Indexes](https://github.com/myflashlab/Firebase-ANE/wiki/K.11-Manage-Indexes)
* [Secure Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.12-Secure-Data)
* [Offline Data](https://github.com/myflashlab/Firebase-ANE/wiki/K.13-Offline-Data)
* [Where to Go From Here](https://github.com/myflashlab/Firebase-ANE/wiki/K.14-Where-to-Go-From-Here)

--------------------------------------
**DISCRIMINATION:** Firebase SDKs are developed by Google and they own every copyright to the Firebase "native" projects. However, we have used their "compiled" native SDKs to develop the ActionScript API to be used in Adobe Air mobile projects. Moreover, as far as the documentations, we have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://firebase.google.com/docs/). But if you are interested to do things in Adobe Air, then you are in the right place.