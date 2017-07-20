## Add the SDK ##
If you would like to integrate any of the Firebase ANEs into your Air app, the first thing you should do is to download and implement the [firebaseCore.ane](http://www.myflashlabs.com/product/firebase-air-native-extension/) in your app. If you are new to implementing ANEs into Adobe Air projects, [this playlist on YouTube](https://www.youtube.com/playlist?list=PL_mmSjScdnxnSDTMYb1iDX4LemhIJrt1O) should help you.

Every Firebase ANE is dependent on some other different ANEs or iOS Frameworks. These dependencies are explained in details in [this document](https://github.com/myflashlab/Firebase-ANE/blob/master/Dependencies.md).

**Note1**: When adding an ANE dependency to your project, you don't need to initialize it in your AS3 code. All you have to make sure of is that the dependency ANEs are embedded in your project. To do that, check your manifest .xml file and you must see them indexed. [something like this](https://github.com/myflashlab/Firebase-ANE/blob/master/AIR/Main-app.xml#L276-L300)  

**Note2**: Another method to make sure you have added all the dependency ANEs required for your Android build, is to use the [ANE Inspector Tool](https://github.com/myflashlab/ANE-Inspector-Tool). This tool will check if all the dependency ANEs are available and if they are not, it will tell you which ANEs are missing exactly.

**Note3:** Dependency Frameworks for the iOS side, must be copied to your AdobeAir SDK to the following path: "yourAirSDK\lib\aot\stub"  

**Note4:** Some Firebase child ANEs (Invites ANE at the moment) may need additional iOS resource files. These resources have ```.bundle``` as their file name. In case a child ANE includes such resources, you need to copy the ```.bundle``` files to the root of your project next to your main .swf file. Which is accessible from ```File.applicationDirectory```.

After you correctly added the *core* Firebase ANE, you can add any other features which the required setup for each of them will be explained individually in their own documentation.