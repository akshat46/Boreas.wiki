There are 5 data structure related models:

### User 

The base user that is used throughout the app at various occasions. It has following attributes: 

| Name | Type | Description |
| --- | --- | --- |
| `name` | String | Name of the user |
| `uid` | String | Unique hash generated using time name, time of signup, and location of sigup. |
| `latitude` | double | latitude of location where user signed up |
| `longitude` | double | longitude of location where user signed up |
| `publicKey` | String | User's publicKey |
| `lastMessage` | String | last message received by this user. Used to show this message in contacts list. |
| `newMessage` | Boolean | Whether a new/unread message has been received by this user or not. |
| `lastMessageTime` | double | Time when last message was received. |

### LoggedInUser

This model extends `User` however the SQL table that saves this model only allows one row at a time. Additional attributes:

| Name | Type | Description |
| --- | --- | --- |
| `password` | String | This user's password. |
| `privateKey` | String | This user's private key. |
| `isLoggedIn` | boolean | Whether this user is currently logged in or not. If false, this user is deleted. |

- PotentialUser
- NearbyUser
- Message

### ChatMessage

This modal is used for the chat messages which will be sent between users.

| Name | Type | Description |
| --- | --- | --- |
| `mssgId` | String | Unique ID for each chat message object |
| `mssgText` | String | The actual text that the user wants to send. |
| `time` | long | Time of the message sent. |
| `isMyMssg` | boolean | Is message a sent message or a received message. |
| `mssgType` | int | The type of the message (the different message types can be seen below and can be found in the [ChatMessage class](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database/Messages/ChatMessage.java).) |
| `imgData` | String | If the message contains an image, the string data of that image will be stored here (this is not saved in the database locally). |
| `imgUri` | String | After saving the image locally, the uri of that image is stored here. |
| `contains_img` | boolean | Flag to tell us whether a message contains image or not. | 
| `sender_` | User | Sender user object (see User table above). | 
| `receipient` | User | Receiver User object (see User table above). | 

### Different message types
`ONEONONEONLINECHAT(0),
        ONEONONEOFFLINECHAT(1),
        ONLINEGROUPCHAT(2),
        OFFLINEGROUPCHAT(3),
        GETMESSAGESFROMRADIO(4),
        ONEONONEOFFLINERADIO(5);`  

All these models can be found in the [/Database](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database) folder of the application's Java root.