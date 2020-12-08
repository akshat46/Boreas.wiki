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

All these models can be found in the [/Database](https://github.com/akshat46/Boreas/blob/master/app/src/main/java/com/sjsu/boreas/Database) folder of the application's Java root.