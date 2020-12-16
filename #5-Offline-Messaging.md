Offline messaging is handled by the Google Nearby Connections API, which offers the ability to connect devices together to transfer data between them using both Bluetooth and Wi-Fi Direct. Messages take the form of either a group message that is broadcasted to the users within close proximity to the sender (both geographically and device mesh-wise), or a long-range one-to-one message that hops between other devices on the mesh to reach its destination.

# Functionalities
***
##  Transfer text messages and images between users
Offline messages can contain either text or image media. The object that represents the message contains fields to store both the message text as well as the image data as a Base64 encoded String, allowing for it to be easily transferred like a message carrying mundane text.

`  //@ColumnInfo(name = "imgData")
    public String imgData;

    @ColumnInfo(name = "imgUri")
    public String imgUri;

    @ColumnInfo(name = "contains_img")
    public boolean contains_img;`

The above code displays how the image data is stored in the ChatMessage object. There is a boolean field and Image URI field to store whether or not the message contains an image, and the name of the image file. The imgData field stores the actual contents of the image. Since this class doubles as a Google Room database entity, the imgData field does not have a ColumnInfo annotation, thus it should not be stored in the database with other messages. Image data is stored separately for easier and more efficient access.
 
##  Send short-range broadcasts to close by users

Local chat functionality is based on sending a message several hops out to everyone the user is neighbors with, and each neighbor will send it to everyone they're neighbors with, and so on.

##  Send long-range messages to users whose presence on the network is unknown


##  Encrypt and Decrypt private messages so only the recipient can read them

![Public vs Private Key Strategy](https://user-images.githubusercontent.com/6497663/102312844-51485700-3f24-11eb-9d6f-ed1660ee97f6.png)

##  Limiting the connection mesh's density


##  Cycling advertise vs listen strategy



## Architecture
***
* Sparse mesh connections by disabling connections between users who know of being connected to the same neighbors
* Long-range messages sent to at most 3 of the geographically closest users to the recipient for each step
* Application cycles between advertise and listen strategies, actively searching for other users then waiting for other users to find them