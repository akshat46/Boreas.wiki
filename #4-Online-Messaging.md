### To send a message online
* The following static function can be called from [FirebaseController](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/OnlineConnectionHandlers/FirebaseController.java) class:

 ```Java 
pushMessageToFirebase(ChatMessage chatMessage, Context mActivity)
```

### Receiving online messages
* The [MyFirebaseMessagingService](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/OnlineConnectionHandlers/MyFirebaseMessagingService.java) service class is instantiated in the [MainActivity](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/MainActivity.java).
 > * This class than runs in the background (the app needs to be running for this to work) listening for incoming Firebase messages.
 > * This class also uses [MessageUtility](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database/Messages/MessageUtility.java) class to parse object from json from the received Firebase message.
 > * After getting the message object from json, the class then calls the save function to store the message locally.

### Cloud functions
* For online messaging, Firebase Cloud Functions are used to forward messages from sender to recipient. 
* This Cloud Function can be seen in the following [index.js](https://github.com/ManinderjitS/radio_rasp_python/blob/master/index.js) file.  