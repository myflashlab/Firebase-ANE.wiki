## Transactions and Batched Writes ##
Cloud Firestore supports transactions and batched writes for atomically reading and writing data. In a set of atomic operations, either all of the operations succeed, or none of them are applied. A transaction is an atomic set of Cloud Firestore operations on one or more documents. Similarly, batched writes are sets of write operations that complete atomically.

For example, transactions are useful when you want to update a field's value based on its current value, or the value of some other field. You could increment a counter by creating a transaction that reads the current value of the counter, increments it, and writes the new value to Cloud Firestore.

## Updating data with transactions ##
Using the Cloud Firestore client libraries, you can group multiple operations into a single transaction. A transaction consists of any number of read() operations followed by any number of write operations such as write(), update(), or omit(). In the case of a concurrent edit, Cloud Firestore runs the entire transaction again. For example, if a transaction reads documents and another client modifies any of those documents, Cloud Firestore retries the transaction. This feature ensures that the transaction runs on up-to-date and consistent data.

Transactions never partially apply writes. All writes execute at the end of a successful transaction.

When using transactions, note that:

* Read operations must come before write operations.
* the ```TRANSACTION_BEGIN``` might run more than once if a concurrent edit affects a document that the transaction reads.
* Transaction functions should not directly modify application state.
* Transactions will fail when the client is offline.

Do not modify application state inside of your transaction functions. Doing so will introduce concurrency issues, because transaction functions can run multiple times and are not guaranteed to run on the UI thread. Instead, pass information you need out of your transaction functions

The following example shows how to create and run a transaction while passing information out of a transaction:

```actionscript
var myDocument:DocumentReference = Firestore.collection("data").document("one");
var myTransaction:Transaction;

function runTransaction(e:MouseEvent):void
{
	var trans:Transaction = Firestore.createTransaction();
	if(trans)
	{
		myTransaction = trans;
		
		myTransaction.addEventListener(FirestoreEvents.TRANSACTION_BEGIN, onTransactionBegin);
		myTransaction.addEventListener(FirestoreEvents.TRANSACTION_COMPLETE, onTransactionComplete);
		myTransaction.addEventListener(FirestoreEvents.TRANSACTION_FAILURE, onTransactionFailure);
		
		// to start working with the transaction, you must wait for the "TRANSACTION_BEGIN" event to happen
		myTransaction.execute();
	}
	else
	{
		/*
			Every transaction will be finished when you call either of these methods:
			myTransaction.abort();
			myTransaction.keep();
		 */
		trace("another transaction is not released yet");
	}
}

function onTransactionBegin(e:FirestoreEvents):void
{
	trace(">> onTransactionBegin");
	/*
		If you want to read more that one DocumentReference, you must read each inside the prior
		onReadComplete functions.
	 */
	
	myTransaction.read(myDocument, onReadComplete);
}

function onReadComplete($snapshot:DocumentSnapshot, $err:String):void
{
	if($err)
	{
		trace("could not read the document: " + $err);
		myTransaction.abort();
	}
	else
	{
		trace("ReadSuccess, data: " + JSON.stringify($snapshot.data));
		
		// increment the current value in database
		var newValue:int = $snapshot.data.incrementNumber + 1;
		
		
		if(newValue > 1010)
		{
			trace("value is more than what our game needs.");
			myTransaction.abort();
		}
		else
		{
			/*
				payload message will be delivered to the TRANSACTION_COMPLETE event.
				you must change your UI based on this message known as the transaction outcome.
				in our example, you must not use the "newValue" value to change your UI, instead
				you must pass it through the "keep()" method and change your UI when TRANSACTION_COMPLETE
				happens.
			 */
			myTransaction.outcome = "payload message which can be anything for example a json String";
			myTransaction.update(myDocument, {int:newValue}, onUpdateComplete);
		}
	}
}

function onUpdateComplete():void
{
	/*
		You must call the "keep" method when you are sure the "write, update or omit" commands have
		finished their job. In this example, we are calling the "keep" method when the last "update"
		method is finished through "onUpdateComplete"
	 */
	myTransaction.keep();
}

function onTransactionComplete(e:FirestoreEvents):void
{
	trace("onTransactionComplete: " + e.transactionOutcome);
	
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_BEGIN, onTransactionBegin);
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_COMPLETE, onTransactionComplete);
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_FAILURE, onTransactionFailure);
}

function onTransactionFailure(e:FirestoreEvents):void
{
	trace("onTransactionFailure: " + e.msg);
	
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_BEGIN, onTransactionBegin);
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_COMPLETE, onTransactionComplete);
	myTransaction.removeEventListener(FirestoreEvents.TRANSACTION_FAILURE, onTransactionFailure);
}
```

## Transaction failure ##
A transaction can fail for the following reasons:

* The transaction contains read operations after write operations. Read operations must always come before any write operations.
* The transaction read a document that was modified outside of the transaction. In this case, the transaction automatically runs again. The transaction is retried a finite number of times.
* You explicitly abort the operation using the ```abort()``` method.

A failed transaction returns an error and does not write anything to the database. You do not need to roll back the transaction; Cloud Firestore does this automatically.

## Batched writes ##
If you do not need to read any documents in your operation write, you can execute multiple write operations as a single batch that contains any combination of write(), update(), or omit() operations. A batch of writes completes atomically and can write to multiple documents.

Batched writes have fewer failure cases than transactions and use simpler code. They are not affected by contention issues, because they don't depend on consistently reading any documents. You can perform batched writes even when the user's device is offline. The following example shows how to build and commit a batch of writes:

```actionscript
// Get a new write batch
var batch:WriteBatch = Firestore.batch();
batch.addEventListener(FirestoreEvents.BATCH_SUCCESS, onBatchSuccess);
batch.addEventListener(FirestoreEvents.BATCH_FAILURE, onBatchFailure);

// Set the value of 'NYC'
var nycRef:DocumentReference = Firestore.collection("cities").document("NYC");
batch.write(nycRef, {name: "New York", state: "NY", country: "USA"});

// Update the population of 'LA'
var laRef:DocumentReference = Firestore.collection("cities").document("LA");
batch.update(laRef, {population: 1000000});

// Delete the city 'BJ'
var bjRef:DocumentReference = Firestore.collection("cities").document("BJ");
batch.omit(bjRef);

batch.commit();

function onBatchSuccess(e:FirestoreEvents):void
{
	var b:WriteBatch = e.target as WriteBatch;
	b.removeEventListener(FirestoreEvents.BATCH_SUCCESS, onBatchSuccess);
	b.removeEventListener(FirestoreEvents.BATCH_FAILURE, onBatchFailure);
	
	trace("onBatchSuccess");
}

function onBatchFailure(e:FirestoreEvents):void
{
	var b:WriteBatch = e.target as WriteBatch;
	b.removeEventListener(FirestoreEvents.BATCH_SUCCESS, onBatchSuccess);
	b.removeEventListener(FirestoreEvents.BATCH_FAILURE, onBatchFailure);
	
	trace("onBatchFailure: " + e.msg);
}
```

