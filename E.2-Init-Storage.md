## Initialize Firebase Storage ##
You can initialize the Storage by calling ```Storage.init();``` As soon as you initialized the [firebaseStorage.ane](http://www.myflashlabs.com/product/storage-firebase-air-native-extension/) in your project, you will be ready to create references to different locations of your storage.

Your files are stored in a Firebase Storage bucket. The files in this bucket are presented in a hierarchical structure, just like the file system on your local hard disk, or the data in the Firebase Realtime Database. By creating a reference to a file, your app gains access to it. These references can then be used to upload or download data, get or update metadata or delete the file. A reference can either point to a specific file or to a higher level in the hierarchy.

If you've used the [Firebase Realtime Database](https://github.com/myflashlab/Firebase-ANE/wiki/B.-Realtime-Database), these paths should seem very familiar to you. However, your file data is stored in [Google Cloud Storage](https://cloud.google.com/storage), **not** in the Realtime Database.

**NOTE:** Make sure you have already initialized the [Firebase core](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app) before trying any other Firebase child ANEs.

## Create a Reference ##
Create a reference to upload, download, or delete a file, or to get or update its metadata. A reference can be thought of as a pointer to a file in the cloud. References are lightweight, so you can create as many as you need. They are also reusable for multiple operations.

References are created from the [Storage](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/storage/Storage.html) class on your Firebase app by calling the [getReference](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/storage/Storage.html#getReference()) method. The ```getReference``` method accepts different forms of inputs which you can use to create references to the root or a child location in the storage.

```actionscript
// create a storage reference from URL
var storageRef:StorageReference = Storage.getReference(null, "gs://your-storage.appspot.com");

// create a storage reference to the root like above
var storageRef:StorageReference = Storage.getReference();
```

You can create a reference to a location lower in the tree, say 'images/space.jpg', by using the child method on an existing reference.

```actionscript
// Create a child reference. spaceRef now points to "space.jpg"
var spaceRef:StorageReference = storageRef.child("images/space.jpg");

// References can be chained together multiple times. earthRef points to "images/earth.jpg"
var earthRef:StorageReference = spaceRef.parent.child("earth.jpg");

// nilRef is null, since the parent of root is null
var nilRef:StorageReference = spaceRef.root.parent;
```

## Reference Properties ##
You can inspect references to better understand the files they point to using the path, name, and bucket properties. These properties get the file's full path, name, and bucket.

```actionscript
trace(spaceRef.path); // "images/space.jpg"
trace(spaceRef.name); // "space.jpg"
trace(spaceRef.bucket); // name of the storage bucket that the files are stored in
```

## Limitations on References ##
Reference paths and names can contain any sequence of valid Unicode characters, but certain restrictions are imposed including:

1. Total length of reference.fullPath must be between 1 and 1024 bytes when UTF-8 encoded.
2. No Carriage Return or Line Feed characters.
3. Avoid using ```#```, ```[```, ```]```, ```*```, or ```?```, as these do not work well with other tools such as the [Firebase Realtime Database](https://firebase.google.com/docs/database) or [gsutil](https://cloud.google.com/storage/docs/gsutil).