### Offline controller
* The  [LocalDatabaseReference](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database/LocalDatabaseReference.java) file is the controller for accessing the local database for the entire application. Any access or modification to the database is to be done through this file.

### Online controller
* Any access to the Firebase cloud platform must be done through the [FirebaseController ](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/OnlineConnectionHandlers/FirebaseController.java) class. This class manages the pushing of the different objects to Firebase.