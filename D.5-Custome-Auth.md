## Authenticate with Firebase Using a Custom Authentication System ##
You can integrate Firebase Authentication with a custom authentication system by modifying your authentication server to produce custom signed tokens when a user successfully signs in. Your app receives this token and uses it to authenticate with Firebase. 

## Before you begin ##
1. Go to the [Service Accounts](https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk) page in your project's settings.
2. Click Generate New Private Key at the bottom of the Firebase Admin SDK section of the Service Accounts page.
3. The new service account's public/private key pair is automatically saved on your computer. Copy this file to your authentication server. 

When users sign in to your app, send their sign-in credentials (for example, their username and password) to your authentication server. Your server checks the credentials and returns a [custom token](https://firebase.google.com/docs/auth/admin/create-custom-tokens) if they are valid. 

After you receive the custom token from your authentication server, pass it to ```Auth.signInWithCustomToken``` to sign in the user:
```actionscript
Auth.listener.addEventListener(AuthEvents.SIGN_IN_RESULT, onSignInResult);
Auth.signInWithCustomToken("custom_token");

function onSignInResult(e:AuthEvents):void
{
	if(e.result == Auth.RESULT_SUCCESS)
	{
		trace("signed in successfully");
		
		/*
			When sign in is successful, the AUTH_STATE_CHANGED event will be dispatched which
			you can use to read user's information.
		*/
	}
	else
	{
		trace("onSignInResult: " + e.msg);
	}
}
```

## Next steps ##
After a user signs in for the first time, a new user account is created and linked to the credentials—that is, the user name and password, phone number, or auth provider information—the user signed in with. This new account is stored as part of your Firebase project, and can be used to identify a user across every app in your project, regardless of how the user signs in. 

1. In your apps, you can get the user's basic profile information from the FirebaseUser object. See Manage Users.
2. In your Firebase Realtime Database and Cloud Storage [Security Rules](https://firebase.google.com/docs/database/security/user-security), you can get the signed-in user's unique user ID from the auth variable, and use it to control what data a user can access.

You can allow users to sign in to your app using multiple authentication providers by linking auth provider credentials to an existing user account.