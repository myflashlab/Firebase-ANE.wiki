You can write Firebase Functions in JavaScript or TypeScript. Functions can be called from your AIR app and you can send out parameters to them in JSON String format and functions can return to you the results in JSON String format.

The official Firebase docs have great information about what you can do with Functions and they will also teach you how to install and setup the Firebase Functions CLI on your computer. So, below I will only link to useful information on the official docs. But feel free to study the Google docs for more information about Functions. They also have a lot of great examples on how Functions should be written and deployed.

After you are ready with writting and deploying Functions, you may add the Functions ANE to your app and start calling them.

1. [What can I do with Cloud Functions?](https://firebase.google.com/docs/functions/use-cases)
1. [Begin with Functions, video tutorial](https://youtu.be/DYfP-UIKxH0)
1.  [Installing the CLI and writting some Functions](https://firebase.google.com/docs/functions/get-started)
1. Trigger background Functions:
    * [Cloud Firestore Triggers](https://firebase.google.com/docs/functions/firestore-events)
    * [Realtime Database Triggers](https://firebase.google.com/docs/functions/database-events)
    * [Remote Config Triggers](https://firebase.google.com/docs/functions/rc-events)
    * [Authentication triggers](https://firebase.google.com/docs/functions/auth-events)
    * [Analytics Triggers](https://firebase.google.com/docs/functions/analytics-events)
    * [Crashlytics Triggers](https://firebase.google.com/docs/functions/crashlytics-events)
    * [Cloud Strorage Triggers](https://firebase.google.com/docs/functions/gcp-storage-events)
    * [Cloud Pub/Sub Triggers](https://firebase.google.com/docs/functions/pubsub-events)
1. [Monitor Functions Logs](https://firebase.google.com/docs/functions/writing-and-viewing-logs)

A simple Function for you to test with your AIR app can be the following Function written in JavaScript. This Function expects to be called from a mobile app because it is ```functions.https.onCall```. It accepts params like: ```{text:"some String"}```. and finally returns a JSON object back to AIR.

```javascript
exports.helloWorldForAIR = functions.https.onCall((data, context) => {
  // Message text passed from AdobeAIR.
  const text = data.text;
  
  // returning result.
  return {
    var1: 'value from server!',
    var2: 'value from AIR: ' + text
  };
});
```