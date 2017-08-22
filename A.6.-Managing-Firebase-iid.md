## Managing Firebase Instance ID ##
Since Firebase ANE V5.1.0 you can have access to the firebase iid API to generate or revoke current instance id. You usually won't need to bother about the iid being used in Firebase because it automatically creates this id for you for example when you are using it in the FCM ANE to send out FCM messages. However, if you really need it in your app, it's available to you from now on.

To start playing with the iid API, you must first add the required listeners only after the [Firebase is successfully initialized](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app).

```actionscript
Firebase.iid.addEventListener(FirebaseEvents.IID_TOKEN, onIdTokenReceived);
Firebase.iid.addEventListener(FirebaseEvents.IID_ID, onIdReceived);
Firebase.iid.addEventListener(FirebaseEvents.IID_TOKEN_REFRESH, onIdTokenRefresh);

private function onIdTokenReceived(e:FirebaseEvents):void
{
	trace("iidToken = "+e.iidToken);
}

private function onIdReceived(e:FirebaseEvents):void
{
	trace("iid id = "+e.iidID);
}

private function onIdTokenRefresh(e:FirebaseEvents):void
{
	trace(">>>>> onIdTokenRefresh");
	Firebase.iid.getToken();
}
```

The above listeners will let you listen to possible events related to iid. One thing you you should notice is that ```FirebaseEvents.IID_TOKEN_REFRESH``` won't happen often. it usually at the following incidents: 

* App deletes Instance ID
* App is restored on a new device
* User uninstalls/reinstall the app
* User clears app data

To delete and regenerate the iid again, use the following methods:

```actionscript
/*
	this revokes the current iid. It may take a few seconds to be 
	completed but the SDK is not letting us know when it's job would 
	be over! As soon as Google changes this behavior, we will also
	update the ANE.
*/
Firebase.iid.deleteIID();

/*
	this will return the current id of the iid. If it's not available
	maybe due to a previous call to deleteIID(), a new id will be generated
	and returned.
*/
Firebase.iid.getID();

/*
	this will return the current token of the iid. If it's not available
	maybe due to a previous call to deleteIID(), a new token will be
	generated and returned.
*/
Firebase.iid.getToken();
```
For more advanced usages of the iid API, refer to the [asdoc here](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/core/FirebaseInstanceId.html#getToken()).