# Firebase Invites is deprecated. It's functionality is moved into [DynamicLinks ANE](https://github.com/myflashlab/Firebase-ANE/wiki/I.3-Create-Dynamic-Links). #

## Send invitations ##
Start by building an invitation using the [InvitesBuilder Class](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/invites/InvitesBuilder.html). While building the invitation object, you can customize it easily. Read the asdoc to know how you can customize it on Android and iOS.

```actionscript
var invitationBuilder:InvitesBuilder = new InvitesBuilder();
invitationBuilder.title = "my Title";
invitationBuilder.msg = "My Message";
invitationBuilder.callToAction = "Join the club!";
invitationBuilder.url = _deepLink;
invitationBuilder.img = "https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png";
```
```_deepLink``` is the DynamicLink URL which you have already created. [Read here to know how you can create Firebase deeplinks](https://github.com/myflashlab/Firebase-ANE/wiki/I.3-Create-Dynamic-Links).

If you are sending the invitation from Android and you wish to target your app's iOS version also, you must pass the OAuth 2.0 client ID of your iOS app to [otherPlatformClientId](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/invites/InvitesBuilder.html#otherPlatformClientId) while setting the [otherPlatform](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/invites/InvitesBuilder.html#otherPlatform) property to ```Invites.PROJECT_PLATFORM_IOS```.

Similarly, if you are sending the invitation from iOS and you wish to target your app's Android version, you should pass the OAuth 2.0 client ID of your Android app and set the [otherPlatform](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/invites/InvitesBuilder.html#otherPlatform) property to ```Invites.PROJECT_PLATFORM_ANDROID```.

```actionscript
if (Firebase.os == Firebase.ANDROID)
{
	invitationBuilder.otherPlatform = Invites.PROJECT_PLATFORM_IOS;
	invitationBuilder.otherPlatformClientId = "143635121902-5j7f6ara6wgafjbb3696in7q5t2lgdeb.apps.googleusercontent.com";
}
else
{
	invitationBuilder.otherPlatform = Invites.PROJECT_PLATFORM_ANDROID;
	invitationBuilder.otherPlatformClientId = "143635121902-h5hhuj015fe6atc4m7poj7pka5091fp5.apps.googleusercontent.com";
}
```

Finally call the [send](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/invites/Invites.html#send()) function and a native dialog will open for you to choose the contact(s) whom you wish to send the invitation to.

**NOTICE:** On iOS, users must be signed in using GoogleSignin ANE before the dialog can be opened.

```actionscript
Invites.send(invitationBuilder, onFirebaseInviteResult);

function onFirebaseInviteResult($invitationIds:Array):void
{
	if ($invitationIds)
	{
		trace($invitationIds);
	}
	else
	{
		trace("invitation canceled or closed or the user is not signed in with GoogleSignIn ANE");
	}
}
```