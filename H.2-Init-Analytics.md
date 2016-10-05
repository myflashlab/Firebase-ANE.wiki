## Initialize Firebase Analytics ##
[firebaseAnalytics.ane](http://www.myflashlabs.com/product/analytics-firebase-air-native-extension/) can be initialized similar to other Firebase child ANEs. simply by calling the [init()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/analytics/FirebaseAnalytics.html#init()) method. However, you must initialize Analytics after you [initialized the firebaseCore.ane](https://github.com/myflashlab/Firebase-ANE/wiki/A.4.-Initialize-Firebase-in-your-app) of course.

```actionscript
import com.myflashlab.air.extensions.firebase.analytics.*;

FirebaseAnalytics.init();
```
