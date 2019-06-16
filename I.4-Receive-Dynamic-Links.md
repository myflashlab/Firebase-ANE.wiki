## Receive Dynamic Links ##
As soon as you initialized the DynamicLinks ANE, (```DynamicLinks.init();```) you must listen to the ```DynamicLinksEvents.INVOKE``` event. This listener will tell you if your app has been opened manually or because of a dynamic link click.

```actionscript
DynamicLinks.listener.addEventListener(DynamicLinksEvents.INVOKE, onDynamicLinksInvoke);

function onDynamicLinksInvoke(e:DynamicLinksEvents):void
{
	trace("e.link = " + e.link);
	trace("e.invitationId = " + e.invitationId);
}
```

if ```e.link``` is not null, then you can decided where to take your users based on the deeplink address.

if ```e.invitationId``` is available, you will know that this link is sent by someone inviting you to use the app. You can sue this id to identify that.

If your app has been launched because of a dynamic link, this event will be called but you you need to make sure you are listening to this event very soon. If you are initializing DynamicLinks too late in your app, you may miss the startup dispatch of this event! The best place to initialize dynamic links is in the constructor of your app documentClass right after you initialized the Firebase Core ANE.