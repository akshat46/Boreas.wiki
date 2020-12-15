### Lock screen
* When a message is received and saved locally, a notification is generated (for most of the scenarios at least, this is still not happening all the time).
> * Following is the code where the notification is generation is being called inside [LocalDatabaseReference](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database/LocalDatabaseReference.java) class:

```
public void saveChatMessageLocally(final ChatMessage message){
        ...
        AsyncTask.execute(new Runnable() {
            @Override
            public void run() {
                    ...
                    if(!(temp.isMyMssg)) {
                        customNotification.sendMssgRecvdNotification(temp);
                    }
                    ...
    }
```

### CustomNotification
* This [CustomeNotification](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Notifications/CustomNotification.java) singleton class is initialized in the [MainActivity](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/MainActivity.java), and then used later, as above, to generated lock-screen notifications.