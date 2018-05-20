On Android, when a crash happens, you can see it in your Firebase console in 5 minutes or even less. On iOS however, although the crash will be reported to the console, you will not see its details unless Firebase console has your apps .dSYM file(s).

Crashlytics uses .dSYM file(s) to be able to read the crash reports based on your .ipa file last compilation. If you were using Crashlytics on a native iOS build with xCode, there were tools and setups to automatically upload these .dSYM files to Firebase. Unfortunately, these tools won't work on AIR builds **easily**. *(We are working on them to find a painless way to make this happen on AIR builds also)*.

So, when a crash happens but the .dSYM file(s) have not been uploaded to console, Crashlytics displays a "Missing dSYM" alert in the Firebase console to let you know that it can't display crash reports properly.

Gladly, there's an upload button in Firebase console to let you upload these .dSYM file(s) manually. And from where you can find these .dSYM file(s)? Well, from your iTunesConnect panel. Simply go to your iTunesConnect panel, select "My Apps" and "Activity". Then select the build you want to download the dSYMs for and click on "Download dSYM".

![Download .dSYM file(s) from iTunes](https://www.myflashlabs.com/wp-content/uploads/2018/05/download-dsym.png)

Once you've found your missing dSYM you can manually upload them through Firebase console. And now you will be able to see your iOS crash reports correctly.