## Use File Metadata ##
After uploading a file to Firebase Storage reference, you can also get and update the file metadata, for example to view or update the content type. Files can also store custom key/value pairs with additional file metadata.

*Note: By default, Firebase Storage buckets require Firebase Authentication to upload files. You can [change your Firebase Storage Security Rules](https://firebase.google.com/docs/storage/security/start#sample-rules) to allow unauthenticated access. Since the default Google App Engine app and Firebase share this bucket, configuring public access may make newly uploaded App Engine files publicly accessible as well. Be sure to restrict access to your Storage bucket again when you set up authentication.*

## Get File Metadata ##
File metadata contains common properties such as name, size, and contentType (often referred to as MIME type) in addition to some less common ones like contentDisposition and timeCreated. This metadata can be retrieved from a Firebase Storage reference using the [getMetadata()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/storage/StorageReference.html#getMetadata()) method.

```actionscript
// Create a storage reference from our app
var rootRef:StorageReference = Storage.getReference();

// Get reference to the file
var imgRef:StorageReference = rootRef.child("images/img.jpg");

// you can read the metadata of any object on the Storage like this:
imgRef.getMetadata(onMetadataSuccess, onMetadataFailed);

function onMetadataFailed(e:StorageEvents):void
{
	trace("onMetadataFailed, errorCode = " + e.errorCode + " with message: " + e.msg);
}

function onMetadataSuccess(e:StorageEvents):void
{
	trace("bucket = " + 				e.metadata.bucket);
	trace("cacheControl = " + 			e.metadata.cacheControl);
	trace("contentDisposition = " + 	e.metadata.contentDisposition);
	trace("contentEncoding = " + 		e.metadata.contentEncoding);
	trace("contentLanguage = " + 		e.metadata.contentLanguage);
	trace("contentType = " + 			e.metadata.contentType);
	trace("creationTimeMillis = " + 	e.metadata.creationTimeMillis);
	trace("updatedTimeMillis = " + 		e.metadata.updatedTimeMillis);
	trace("customMetadata = " + 		e.metadata.customMetadata);
	trace("downloadUrl = " + 			e.metadata.downloadUrl);
	trace("downloadUrls = " + 			e.metadata.downloadUrls);
	trace("generation = " + 			e.metadata.generation);
	trace("metadataGeneration = " + 	e.metadata.metadataGeneration);
	trace("name = " + 					e.metadata.name);
	trace("path = " + 					e.metadata.path);
	trace("sizeBytes = " + 				e.metadata.sizeBytes);
}
```

## Update File Metadata ##
You can update file metadata at any time after the file upload completes by using the [updateMetadata()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/storage/StorageReference.html#updateMetadata()) method. Only the properties specified in the metadata are updated, all others are left unmodified.

```actionscript
// Create a storage reference from our app
var rootRef:StorageReference = Storage.getReference();

// Get reference to the file
var imgRef:StorageReference = rootRef.child("images/img.jpg");

var metadata:StorageMetadata = new StorageMetadata([{var1:"Value1"}, {var2:"Value2"}], null, null, null, null, "image/jpg");
imgRef.updateMetadata(metadata, onMetadataUpdateSuccess, onMetadataUpdateFailed);

function onMetadataUpdateFailed(e:StorageEvents):void
{
	trace("onMetadataUpdateFailed with errorCode '" + e.errorCode + "' and msg: " + e.msg);
}

function onMetadataUpdateSuccess(e:StorageEvents):void
{
	trace("onMetadataUpdateSuccess");
}
```

## Custom Metadata ##
You can specify custom metadata as an Array containing key/value objects as shown in the sample above.

```actionscript
var arr:Array = [];
arr.push({var1:"value1"});
arr.push({var2:"value2"});
arr.push({var3:"value3"});
...
```