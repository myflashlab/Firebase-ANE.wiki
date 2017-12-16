## Initialize Firebase Firestore ##
You can initialize Firestore by calling ```Firestore.init();``` As soon as you initialized the firebaseFirestore.ane in your project, you will be ready to read and write data to your the Firestore.

**NOTE:** Make sure you have already initialized the [Firebase core](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app) before trying any other Firebase child ANEs.

## Add data ##
Cloud Firestore stores data in Documents, which are stored in Collections. Cloud Firestore creates collections and documents implicitly the first time you add data to the document. You do not need to explicitly create collections or documents.

Create a new collection and a document using the following example code.

```actionscript
// Create a new user with a first and last name
var user:Object = {
	first: "Ada",
	last: "Lovelace",
	born: 1815
};

// Add a new document with a generated ID
var collection:CollectionReference = Firestore.collection("users");
collection.addEventListener(FirestoreEvents.COLLECTION_ADD_SUCCESS, onCollectionAddSuccess);
collection.addEventListener(FirestoreEvents.COLLECTION_ADD_FAILURE, onCollectionAddFailure);
collection.add(user);

function onCollectionAddSuccess(e:FirestoreEvents):void
{
	var c:CollectionReference = e.target as CollectionReference;
	c.removeEventListener(FirestoreEvents.COLLECTION_ADD_SUCCESS, onCollectionAddSuccess);
	c.removeEventListener(FirestoreEvents.COLLECTION_ADD_FAILURE, onCollectionAddFailure);
	
	trace("DocumentSnapshot added with ID: " + e.documentReference.documentId);
}

function onCollectionAddFailure(e:FirestoreEvents):void
{
	var c:CollectionReference = e.target as CollectionReference;
	c.removeEventListener(FirestoreEvents.COLLECTION_ADD_SUCCESS, onCollectionAddSuccess);
	c.removeEventListener(FirestoreEvents.COLLECTION_ADD_FAILURE, onCollectionAddFailure);
	
	trace("Error adding document: " + e.msg);
}
```
Now add another document to the users collection. Notice that this document includes a key-value pair (middle name) that does not appear in the first document. Documents in a collection can contain different sets of information.

```actionscript
// Create a new user with a first, middle, and last name
var user:Object = {
	first: "Alan",
	middle: "Mathison",
	last: "Turring",
	born: 1912
};

// Add a new document with a generated ID
var collection:CollectionReference = Firestore.collection("users");
collection.addEventListener(FirestoreEvents.COLLECTION_ADD_SUCCESS, onCollectionAddSuccess);
collection.addEventListener(FirestoreEvents.COLLECTION_ADD_FAILURE, onCollectionAddFailure);
collection.add(user);
```

## Read Data ##
To quickly verify that you've added data to Cloud Firestore, use the data viewer in the Firebase console.

You can also use the "read" method to retrieve the entire collection.

```actionscript
var collection:CollectionReference = Firestore.collection("users");
collection.addEventListener(FirestoreEvents.QUERY_GET_SUCCESS, onCollectionReadSuccess);
collection.addEventListener(FirestoreEvents.QUERY_GET_FAILURE, onCollectionReadFailure);
collection.read();

function onCollectionReadSuccess(e:FirestoreEvents):void
{
	var c:CollectionReference = e.target as CollectionReference;
	c.removeEventListener(FirestoreEvents.QUERY_GET_SUCCESS, onCollectionReadSuccess);
	c.removeEventListener(FirestoreEvents.QUERY_GET_FAILURE, onCollectionReadFailure);
	
	for(var i:int=0; i < e.querySnapshot.documents.length; i++)
	{
		var doc:DocumentSnapshot = e.querySnapshot.documents[i];
		trace(doc.snapshotId + " => " + JSON.stringify(doc.data));
	}
}

function onCollectionReadFailure(e:FirestoreEvents):void
{
	var c:CollectionReference = e.target as CollectionReference;
	c.removeEventListener(FirestoreEvents.QUERY_GET_SUCCESS, onCollectionReadSuccess);
	c.removeEventListener(FirestoreEvents.QUERY_GET_FAILURE, onCollectionReadFailure);
	
	trace("Error getting documents: " + e.msg);
}
```

## Secure your data ##
* If you're using the Web, Android, or iOS SDK, use [Firebase Authentication](https://github.com/myflashlab/Firebase-ANE/wiki/D.-Authentication) and [Cloud Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started) to secure your data in Cloud Firestore.
