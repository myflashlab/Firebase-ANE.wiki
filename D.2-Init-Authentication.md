## Initialize Firebase Authentication ##
You can initialize the Authentication by calling ```Auth.init();``` As soon as you initialized the [firebaseAuth.ane](http://www.myflashlabs.com/product/authentication-firebase-air-native-extension/) in your project, you will be ready to signup or signin users!

**NOTE:** Make sure you have already initialized the [Firebase core](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app) before trying any other Firebase child ANEs.

## Create a user ##
You create a new user in your Firebase project by calling the [createUserWithEmailAndPassword](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/Auth.html#createUserWithEmailAndPassword()) method or by verifying her phone number using [Auth.verifyPhoneNumber()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/Auth.html#verifyPhoneNumber()) or by signing in a user for the first time using a federated identity provider, such as Google Sign-In or Facebook Login. You can also create new password-authenticated users from the Authentication section of the [Firebase console](https://firebase.google.com/console/), on the Users page.

```actionscript
Auth.listener.addEventListener(AuthEvents.CREATE_NEW_USER_RESULT, onCreateNewUserResult);
Auth.createUserWithEmailAndPassword("email@myflashlabs.com", "123456");

function onCreateNewUserResult(e:AuthEvents):void
{
	trace("onCreateNewUserResult result=" + e.result, "     msg=" + e.msg);
}
```

```actionscript
Auth.listener.addEventListener(AuthEvents.PHONE_VERIFICATION_RESULT, onPhoneVerificationResult);
Auth.listener.addEventListener(AuthEvents.PHONE_CODE_SENT, onPhoneCodeSent);

// phone number format: +(country code)(mobile number with no initial zero)
Auth.verifyPhoneNumber("+11222222222");

private function onPhoneVerificationResult(e:AuthEvents):void
{
	// You don't need to do anything when the verification is successful
	// On a successful verification, the ANE will try to sign-in the user automatically.
	trace("PHONE_VERIFICATION_RESULT, smsCode = " + e.smsCode);
	trace("PHONE_VERIFICATION_RESULT, msg = " + e.msg);
}

private function onPhoneCodeSent(e:AuthEvents):void
{
	// On most Android devices, the ANE reads the sms automatically so you don't have to
	// pass the verificationId + the user input (the sms code) to the signIn method.
	// But on iOS, and sometimes on Android, you MUST save the verificationId and later
	// pass it to Auth.signIn(authProvider.getCredential());
	trace("PHONE_CODE_SENT, verificationId = " + e.verificationId);
}
```

## Anonymous Authentication ##
You can use Firebase Authentication to create and use temporary anonymous accounts to authenticate with Firebase. These temporary anonymous accounts can be used to allow users who haven't yet signed up to your app to to work with data protected by security rules. If an anonymous user decides to sign up to your app, you can [link](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/FirebaseUser.html#linkWithCredential()) their sign-in credentials to the anonymous account so that they can continue to work with their protected data in future sessions.

Before you begin make sure you have enable anonymous auth on the Sign-in Methods page.

```actionscript
Auth.init();
Auth.listener.addEventListener(AuthEvents.SIGN_IN_RESULT, onSignInResult);
Auth.signIn(null); // instead of passing the login credential, just pass null

function onSignInResult(e:AuthEvents):void
{
	trace("onSignInResult result=" + e.result, "     msg=" + e.msg);
}
```

## Get the currently signed-in user ##
The recommended way to get the current user is by setting a listener on the Auth object:

```actionscript
Auth.listener.addEventListener(AuthEvents.AUTH_STATE_CHANGED, onAuthStateChanged);

function onAuthStateChanged(e:AuthEvents):void
{
	// check if the user info is available or not
	if (FirebaseUser.isAvailable)
	{
		trace("user is logged in");
		getUserInfo();
		
		// when you are logged in, it's a good time to add user listeners
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.RELOAD_USER_INFO, 		onReloadUserInfo);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.REAUTHENTICATE_RESULT, 	onReauthenticate);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.GET_USER_TOKEN, 			onGetUserToken);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.UNLINK_RESULT, 			onUnlink);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.LINK_WITH_RESULT, 		onLink);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.PROFILE_UPDATE_RESULT, 	onProfileUpdate);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.PASSWORD_UPDATE_RESULT, 	onPassUpdate);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.EMAIL_UPDATE_RESULT, 		onEmailUpdate);
		FirebaseUser.listener.addEventListener(FirebaseUserEvents.DELETE_USER_RESULT, 		onDeleteUser);
	}
	else
	{
		trace("user is NOT logged in");
		
		// When logged out, it's a good idea to remove the user listeners
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.RELOAD_USER_INFO, 			onReloadUserInfo);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.REAUTHENTICATE_RESULT, 	onReauthenticate);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.GET_USER_TOKEN, 			onGetUserToken);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.UNLINK_RESULT, 			onUnlink);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.LINK_WITH_RESULT, 			onLink);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.PROFILE_UPDATE_RESULT, 	onProfileUpdate);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.PASSWORD_UPDATE_RESULT, 	onPassUpdate);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.EMAIL_UPDATE_RESULT, 		onEmailUpdate);
		FirebaseUser.listener.removeEventListener(FirebaseUserEvents.DELETE_USER_RESULT, 		onDeleteUser);
	}
}

function getUserInfo():void
{
	trace("displayName = " + 		FirebaseUser.displayName);
	trace("email = " + 				FirebaseUser.email);
	trace("photoUrl = " + 			FirebaseUser.photoUrl);
	trace("phoneNumber = " + 		FirebaseUser.phoneNumber);
	trace("providerId = " + 		FirebaseUser.providerId);
	trace("userId = " + 			FirebaseUser.userId);
	trace("isEmailVerified = " +	FirebaseUser.isEmailVerified);
	
	var userInfoOnProviders:UserInfo;
	for (var i:int = 0; i < FirebaseUser.providersData.length; i++) 
	{
		userInfoOnProviders = FirebaseUser.providersData[i];
		trace("-------------")
		trace("providerId = " + 	userInfoOnProviders.providerId);
		trace("displayName = " + 	userInfoOnProviders.displayName);
		trace("email = " + 			userInfoOnProviders.email);
		trace("photoUrl = " + 		userInfoOnProviders.photoUrl);
		trace("phoneNumber = " + 	userInfoOnProviders.phoneNumber);
		trace("userId = " + 		userInfoOnProviders.userId);
		trace("-------------")
	}
}
```
By using a listener, you ensure that the Auth object isn't in an intermediate state such as initialization when you get the current user.

There are some cases where FirebaseUser will return a non-null FirebaseUser but the underlying token is not valid. This can happen, for example, if the user was deleted on another device and the local token has not refreshed. In this case, you may get a valid user but subsequent calls to authenticated resources will fail. If you attach an ```AuthEvents.AUTH_STATE_CHANGED``` you will get a callback every time the underlying token state changes. This can be useful to react to edge cases like those mentioned above.

## Update a user's profile ##
You can update a user's basic profile information the user's display name and profile photo URL with the [updateProfile](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/FirebaseUser.html#updateProfile()) method. For example:

```actionscript
FirebaseUser.listener.addEventListener(FirebaseUserEvents.PROFILE_UPDATE_RESULT, onProfileUpdate);
FirebaseUser.updateProfile("Jane Q. User", "https://example.com/jane-q-user/profile.jpg");

function onProfileUpdate(e:FirebaseUserEvents):void
{
	trace("onProfileUpdate result=" + e.result, "     msg=" + e.msg);
}
```

## Set a user's email address ##
You can set a user's email address with the [updateEmail](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/FirebaseUser.html#updateEmail()) method. For example:

```actionscript
FirebaseUser.listener.addEventListener(FirebaseUserEvents.EMAIL_UPDATE_RESULT, onEmailUpdate);
FirebaseUser.updateEmail("email@myflashlabs.com");

function onEmailUpdate(e:FirebaseUserEvents):void
{
	trace("onEmailUpdate result=" + e.result, "     msg=" + e.msg);
	
	// when receiving this result, you have to call FirebaseUser.reauthenticate to resolve it. 
	// and then try your operation again.
	if (e.result == Auth.RESULT_AUTH_RECENT_LOGIN_REQUIERD)
	{
		/*
			Important: To set a user's email address, the user must have signed in recently. 
			See Re-authenticate a user section.
		*/
	}
}
```

## Set a user's password ##
You can set a user's password with the [updatePassword](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/FirebaseUser.html#updatePassword()) method. For example:

```actionscript
FirebaseUser.listener.addEventListener(FirebaseUserEvents.PASSWORD_UPDATE_RESULT, onPassUpdate);
FirebaseUser.updatePassword("SOME-SECURE-PASSWORD");

function onPassUpdate(e:FirebaseUserEvents):void
{
	trace("onPassUpdate result=" + e.result, "     msg=" + e.msg);
	
	// when receiving this result, you have to call FirebaseUser.reauthenticate to resolve it. 
	// and then try your operation again.
	if (e.result == Auth.RESULT_AUTH_RECENT_LOGIN_REQUIERD)
	{
		/*
			Important: To set a user's password address, the user must have signed in recently. 
			See Re-authenticate a user section.
		*/
	}
}
```

## Send a password reset email ##
You can send a password reset email to a user with the [sendPasswordResetEmail](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/Auth.html#sendPasswordResetEmail()) method. For example:

```actionscript
Auth.listener.addEventListener(AuthEvents.SEND_PASSWORD_RESET_EMAIL_RESULT, onPassResetResult);
Auth.sendPasswordResetEmail("email@myflashlabs.com");

function onPassResetResult(e:AuthEvents):void
{
	trace("onPassResetResult result=" + e.result, "     msg=" + e.msg);
}
```

You can customize the email template that is used in Authentication section of the [Firebase console](https://firebase.google.com/console/), on the Email Templates page. See [Email Templates](https://support.google.com/firebase/answer/7000714) in Firebase Help Center.

You can also send password rest emails from the Firebase console.

## Delete a user ##
You can delete a user account with the [deleteUser](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/auth/FirebaseUser.html#deleteUser()) method. For example:

```actionscript
FirebaseUser.listener.addEventListener(FirebaseUserEvents.DELETE_USER_RESULT, onDeleteUser);
FirebaseUser.deleteUser();

function onDeleteUser(e:FirebaseUserEvents):void
{
	trace("onDeleteUser result=" + e.result, "     msg=" + e.msg);
	
	// when receiving this result, you have to call FirebaseUser.reauthenticate to resolve it. 
	// and then try your operation again.
	if (e.result == Auth.RESULT_AUTH_RECENT_LOGIN_REQUIERD)
	{
		/*
			Important: To delete a user, the user must have signed in recently. 
			See Re-authenticate a user section.
		*/
	}
}
```

You can also delete users from the Authentication section of the [Firebase console](https://firebase.google.com/console/), on the Users page.

## Re-authenticate a user ##
Some security-sensitive actions such as *deleting an account*, *setting a primary email address*, and *changing a password* require that the user has recently signed in. If you perform one of these actions, and the user signed in too long ago, the action fails with a ```RESULT_AUTH_RECENT_LOGIN_REQUIERD``` result. When this happens, re-authenticate the user by getting new sign-in credentials from the user and passing the credentials to reauthenticate. For example:

```actionscript
// create a new authProvider object first
var authProvider:AuthProvider = new AuthProvider();

// decide what kind of credential this authProvider instance will hold
authProvider.setEmailAuthProvider("email@myflashlabs.com", "123456");

// and finally feed in the FirebaseUser.reauthenticate method with the parsed credential info from the authProvider instance.
FirebaseUser.listener.addEventListener(FirebaseUserEvents.REAUTHENTICATE_RESULT, onReauthenticate);
FirebaseUser.reauthenticate(authProvider.getCredential());

function onReauthenticate(e:FirebaseUserEvents):void
{
	trace("onReauthenticate result=" + e.result, "     msg=" + e.msg);
}
```

## Authentication with phone ##
You can use Firebase Authentication to sign in a user by sending an SMS message to the user's phone. The user signs in using a one-time code contained in the SMS message.

Phone numbers that end users provide for authentication will be sent and stored by Google to improve our spam and abuse prevention across Google services, including but not limited to Firebase. Developers should ensure they have appropriate end-user consent prior to using the Firebase Authentication phone number sign-in service.

Authentication using only a phone number, while convenient, is less secure than the other available methods, because possession of a phone number can be easily transferred between users. Also, on devices with multiple user profiles, any user that can receive SMS messages can sign in to an account using the device's phone number.

If you use phone number based sign-in in your app, you should offer it alongside more secure sign-in methods, and inform users of the security tradeoffs of using phone number sign-in.

To sign in users by SMS, you must first enable the Phone Number sign-in method for your Firebase project.

1. In the Firebase console, open the Authentication section.
2. On the Sign-in Method page, enable the Phone Number sign-in method.

Firebase's phone number sign-in request quota is high enough that most apps won't be affected. However, if you need to sign in a very high volume of users with phone authentication, you might need to upgrade your pricing plan. See the [pricing](https://firebase.google.com/pricing/) page.

**Send a verification code to the user's phone**
To initiate phone number sign-in, present the user an interface that prompts them to type their phone number. Legal requirements vary, but as a best practice and to set expectations for your users, you should inform them that if they use phone sign-in, they might receive an SMS message for verification and standard rates apply.

Then, pass their phone number to the ```Auth.verifyPhoneNumber``` method to request that Firebase verify the user's phone number. For example:

```actionscript
Auth.listener.addEventListener(AuthEvents.PHONE_VERIFICATION_RESULT, onPhoneVerificationResult);
Auth.listener.addEventListener(AuthEvents.PHONE_CODE_SENT, onPhoneCodeSent);
Auth.listener.addEventListener(AuthEvents.PHONE_AUTO_RETRIEVAL_TIME_OUT, onPhoneTimeout);

// phone number format: +(country code)(mobile number with no initial zero)
Auth.verifyPhoneNumber("+11222222222");

private function onPhoneVerificationResult(e:AuthEvents):void
{
	// You don't need to do anything when the verification is successful
	// On a successful verification, the ANE will try to sign-in the user automatically.
	trace("PHONE_VERIFICATION_RESULT, smsCode = " + e.smsCode);
	trace("PHONE_VERIFICATION_RESULT, msg = " + e.msg);
}

private function onPhoneCodeSent(e:AuthEvents):void
{
	// On most Android devices, the ANE reads the sms automatically so you don't have to
	// pass the verificationId + the user input (the sms code) to the signIn method.
	// But on iOS, and sometimes on Android, you MUST save the verificationId and later
	// pass it to Auth.signIn(authProvider.getCredential());
	trace("PHONE_CODE_SENT, verificationId = " + e.verificationId);
}

private function onPhoneTimeout(e:AuthEvents):void
{
	trace("PHONE_AUTO_RETRIEVAL_TIME_OUT, verificationId = " + e.verificationId);
}
```

On most Android devices, the ANE reads the SMS automatically but in cases that this process can't happen automatically or if the user is using an iOS device, you need to save the ```verificationId``` and pass it to the ```Auth.signIn``` method along with the received SMS code:

```actionscript
// create a new authProvider object first
var authProvider:AuthProvider = new AuthProvider();
				
// decide what kind of credential this authProvider instance will hold
authProvider.setPhoneAuthProvider("verificationId", "SMS-code");
				
// and finally feed in the Auth.signIn method with the parsed credential info from the authProvider instance.
Auth.signIn(authProvider.getCredential());
```

When you are using the signIn method, you should be listening to the ```AuthEvents.SIGN_IN_RESULT``` event to receive the sign-in result.