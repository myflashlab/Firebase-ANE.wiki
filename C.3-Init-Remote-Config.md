## Initialize Firebase Remote Config ##
You can initialize the Remote Config by calling ```RemoteConfig.init();``` As soon as you initialized the [firebaseRemoteConfig.ane](http://www.myflashlabs.com/product/remote-config-firebase-air-native-extension/) in your project, you will be ready to set default values and fetch server values from the ANE. When you are developing your app, you may wish to set the developer mode on by passing ```true``` to [RemoteConfig.setConfigSettings(true);](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#setConfigSettings())

**NOTE:** Make sure you have already initialized the [Firebase core](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app) before trying any other Firebase child ANEs.

## Set in-app default parameter values ##
You can set in-app default parameter values in the Remote Config object, so that your app behaves as intended before it connects to the Remote Config Server, and so that default values are available if none are set on the server.

* Define a set of parameter names, and default parameter values using a key/value formatted ActionScript Object.
```actionscript
var myDefaults:Object = {};
myDefaults["first_key"] = "my first default value";
myDefaults["second_key"] = "my second default value";
```
* Add these values to the Remote Config object using [RemoteConfig.setDefaults(myDefaults);](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#setDefaults())

## Get parameter values to use in your app ##
Now you can get parameter values from the Remote Config object. If you set values on the Remote Config server, [fetched](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#fetch()) them, and then [activated](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#activateFetched()) them, those values are available to your app. Otherwise, you will get the in-app parameter values configured using ```RemoteConfig.setDefaults()```. To get these values, call [RemoteConfig.getValue()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#getValue())
```actionscript
var value:String = RemoteConfig.getValue("first_key", RemoteConfig.AS_STRING) as String;
```

## Fetch and activate values from the server (as needed) ##
* To fetch parameter values from the Remote Config Server, call the [fetch()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#fetch()) method. Any values that you set on the Remote Config Server are fetched and cached in the Remote Config object.
* To make fetched parameter values available to your app, call the [activateFetched()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/remoteConfig/RemoteConfig.html#activateFetched()) method.

```actionscript
var cacheExpiration:Number = 3600; // 3600 seconds means 1 hour			
trace("isDeveloperModeEnabled = " + RemoteConfig.isDeveloperModeEnabled);
				
if (RemoteConfig.isDeveloperModeEnabled)
{
	// If in developer mode cacheExpiration is set to 0 so each fetch will retrieve values from the server.
	cacheExpiration = 0;
}
				
RemoteConfig.fetch(cacheExpiration, function ($error:Error):void
{
	if($error)
	{
		trace($error.message);
	}
	else
	{
		trace("Fetch was successful, Now, let's call RemoteConfig.activateFetched() to activate the new data");
						
		// When you fetch the new information from server, you can activate them anytime you think is appropriate in your app
		RemoteConfig.activateFetched();
	}
});
```

Because these updated parameter values affect the behavior and appearance of your app, you should activate the fetched values at a time that ensures a smooth experience for your user, such as the next time that the user opens your app.