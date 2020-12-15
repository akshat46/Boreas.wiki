### Lock screen
* When a message is received and saved locally, a notification is generated (for most of the scenarios at least, this is still not happening all the time).
> * Following is the code where the notification is generation is being called inside [LocalDatabaseReference](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database/LocalDatabaseReference.java) class:

`   public void saveChatMessageLocally(final ChatMessage message){
        Log.e(TAG, SUB_TAG+"saving chat message locally");

        AsyncTask.execute(new Runnable() {
            @Override
            public void run() {
                    ...
                    if(!(temp.isMyMssg)) {
                        customNotification.sendMssgRecvdNotification(temp);
                    }
                    event_chatmessage.trigger(cm_map);
                }
            }
        });

    }`

