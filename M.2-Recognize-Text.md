## Text Recognition ##
With ML Kit's text recognition APIs, you can recognize text in any Latin-based language (and more, with Cloud-based text recognition).

Text recognition can automate tedious data entry for credit cards, receipts, and business cards, or help organize photos. With the Cloud-based API, you can extract text from documents, which you can use to increase accessibility or translate documents. Apps can even keep track of real-world objects, such as by reading the numbers on trains.

**NOTICE:** This is a beta release of ML Kit for Firebase. This API might be changed in backward-incompatible ways and is not subject to any SLA or deprecation policy.

You can use ML Kit to recognize text in images. ML Kit has both a general-purpose API suitable for recognizing text in images, such as the text of a street sign, and an API optimized for recognizing the text of documents. The general-purpose API has both on-device and cloud-based models. Document text recognition is available only as a cloud-based model. See the overview for a comparison of the cloud and on-device models.

------------
## Beta ANE ##
This ANE is still in early beta phase and supports Text Recognition on-device only at the moment. we will be adding other features soon.

## Known bug in AIR SDK ##
There's another [known bug](https://tracker.adobe.com/#/view/AIR-4198726) in AIR SDK which prevents you from compiling your app when using Firebase MLKit ANE. While we are hoping that Adobe can fix this bug as soon as possible, there's a workaround explained in the [bug link](https://tracker.adobe.com/#/view/AIR-4198726) which you can use.  

------------

## AS3 Usage: ##
```actionscript
import com.myflashlab.air.extensions.firebase.mlkit.*;

// initialize ML Kit AFTER FirebaseCore is successfully started
Mlkit.init();

// use files at this location "File.applicationStorageDirectory"
var image:File = File.applicationStorageDirectory.resolvePath("myImageWithSomeText.jpg");

/*
    You can create VisionImage instance from BitmapData, File or ByteArray

    Mlkit.createVisionImageFromBitmapData
    Mlkit.createVisionImageFromFile
    Mlkit.createVisionImageFromBytes
*/

// create a VisionImage.
var visionImg:VisionImage = Mlkit.createVisionImageFromFile(image);

// pass the VisionImage instance to Mlkit.textDetector.process method and wait for results
Mlkit.textDetector.process(visionImg, function ($txt:VisionText, $error:Error):void
{
	if($error)
	{
		trace($error.message);
	}
				
	if($txt)
	{
		trace($txt.toString());
	}
				
	Mlkit.textDetector.close();
});
```