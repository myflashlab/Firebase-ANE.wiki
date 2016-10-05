## Set User Properties ##
User properties are attributes you define to describe segments of your userbase, such as language preference or geographic location.

Analytics automatically logs some [user properties](https://support.google.com/firebase/answer/6317486); you don't need to add any code to enable them. If your app needs to collect additional data, you can set up to 25 different Analytics User Properties in your app. Note that user property names are case-sensitive and that setting two user properties whose names differ only in case results in two distinct user properties being logged.

You can set Analytics User Properties to describe the users of your app. You can analyze behaviors of various user segments by applying these properties as filters to your reports.

Set a user property as follows:

1. [Register](https://support.google.com/firebase/answer/6317519?hl=en&ref_topic=6317489#create-property) the property in the **Analytics** page of the [Firebase console](https://firebase.google.com/console/).
2. Add code to set an Analytics User Property with the [setUserProperty()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/firebase/analytics/FirebaseAnalytics.html#setUserProperty()) method.

The following example adds a hypothetical favorite food property, which assigns the value in mFavoriteFood to the active user:
```actionscript
FirebaseAnalytics.setUserProperty("favorite_food", "Pizza");
```

**Note:** Once the property is registered, it can take several hours for data collected with the property to be included in reports. When the new data is available, the user property can be used as a report filter or audience definition.

You can access this data as follows:

1. In the [Firebase console](https://firebase.google.com/console/), open your project.
2. Select **Analytics** from the menu to view the Analytics reporting dashboard.

The **User Properties** tab shows a list of user properties that you have defined for your app. You can use these properties as a filter on many of the reports available in Firebase Analytics. Read more about the [Analytics reporting dashboard](https://support.google.com/firebase/answer/6317517?hl=en&ref_topic=6317489) in the Firebase Help Center.

**Note:** Data in the Analytics reporting dashboard refreshes periodically throughout the day.