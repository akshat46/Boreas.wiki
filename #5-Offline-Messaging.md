Offline messaging is handled by the Google Nearby Connections API, which offers the ability to connect devices together to transfer data between them using both Bluetooth and Wi-Fi Direct. Messages take the form of either a group message that is broadcasted to the users within close proximity to the sender (both geographically and device mesh-wise), or a long-range one-to-one message that hops between other devices on the mesh to reach its destination.

# Functionalities
***
##  Transfer text messages and images between users
Offline messages can contain either text or image media. The object that represents the message contains fields to store both the message text as well as the image data as a Base64 encoded String, allowing for it to be easily transferred like a message carrying mundane text.

`  
    //@ColumnInfo(name = "imgData")
    public String imgData;

    @ColumnInfo(name = "imgUri")
    public String imgUri;

    @ColumnInfo(name = "contains_img")
    public boolean contains_img;
`

The above code displays how the image data is stored in the ChatMessage object. There is a boolean field and Image URI field to store whether or not the message contains an image, and the name of the image file. The imgData field stores the actual contents of the image. Since this class doubles as a Google Room database entity, the imgData field does not have a ColumnInfo annotation, thus it should not be stored in the database with other messages. Image data is stored separately for easier and more efficient access.
 
##  Send short-range broadcasts to close by users

Local chat functionality is based on sending a message several hops out to everyone the user is neighbors with, and each neighbor will send it to everyone they're neighbors with, and so on. This allows many users within a short range to participate in a single conversation. If they so desire, they can break apart and have one-to-one messages with other users as well.

##  Send long-range messages to users whose presence on the network is unknown

Long-range messages work by sending the message to the 3 neighbors who are geographically closest to the recipient. Each step of the way, this process is repeated, with each middleman forwarding the message to the 3 of _their_ neighbors closest to the recipient. Due to the nature of a large mesh network, users won't always have full knowledge on every single device connected to it. To get around this, users are able to send such messages to any user they have come into contact with before, whether or not they are actually on the network. Such a message may not reach anyone, but in the case of an emergency, something is better than nothing.

`
int forwardCount = 0;
        NearByUsers recipient = new NearByUsers(message.recipient.uid, message.recipient.name, message.recipient.latitude, message.recipient.longitude, message.recipient.publicKey);
        List<NearByUsers> nearestUsers = localDatabaseReference.getClosestNearByUsers(recipient);
        message.addForwarder(MainActivity.currentUser.getUid());
        for(NearByUsers user : nearestUsers){
            Log.e(TAG, SUB_TAG+"Nearest user: \t" + user.name);
            //Complete message forwarding once messages have been sent to at most 3 users
            if(forwardCount >= 3)
                break;
            if(neighbors.containsKey(user.uid)){
                Log.e(TAG, SUB_TAG+"In the contains user id function");
                //Don't resend to person who sent this message here OR someone who has forwarded this message before
                //First of above is subset of second, so only need to check second clause
                if(!message.isForwarder(user.getUid())){
                    Log.e(TAG, SUB_TAG+"Message sending yo: " + neighbors.get(user.uid));
                    //Send message to user and increment
                    forwardCount++;
                    Payload forwardPayload = Payload.fromStream(handlerNearby.constructStreamFromSerializable(message));
                    getClient().sendPayload(neighbors.get(user.uid), forwardPayload);
                    return true;
                }
            }
        }
`
The above code sends the message to the 3 neighbors who are geographically closest to the recipient. The listener code for receiving such a message contains a similar algorithm, forwarding the message to its 3 closest neighbors closest to the recipient.

##  Encrypt and Decrypt private messages so only the recipient can read them

One-to-one messages are encrypted, such that only the intended recipient is able to read them. This is done through a public and private key strategy. When users are generated, they are done so with a public and private key. The private key is stored by the user locally, while the public key is distributed with their user profile to any other users they interact or connect with. The public key can be used to encrypt messages, while the private key is required to decrypt them.

![Public vs Private Key Strategy](https://user-images.githubusercontent.com/6497663/102312844-51485700-3f24-11eb-9d6f-ed1660ee97f6.png)

The above image describes the distribution strategy for public and private keys, and their uses.

##  Limiting the connection mesh's density

With too many people in close proximity, the mesh formed by default would be incredibly dense and would cause large amounts of network congestion when messages are sent. A network congestion correcting algorithm is used to prevent this. When a user joins a mesh, its neighbor shares with it a list of all of the users that it knows is in _its_ mesh. If there is any overlap, the users disconnect. This prevents users in close proximity from forming small loops, while allowing users farther away to still connect to each other as they're less likely to be aware of their shared neighbors.

![Connection mesh density control](https://user-images.githubusercontent.com/6497663/102313070-c156dd00-3f24-11eb-8aa8-79f4d2817b84.png)

See above how close by nodes who are trying to connect to each other would see that they are already part of the same mesh, and thus disconnect.

##  Cycling advertise vs listen strategy

Devices switch between advertising and listening for other devices. Advertise broadcasts to other devices that a particular device is ready to be connected to. Listen, on the other hand, allows devices to respond back to advertisements that it is open to connecting to. Switching between each of these in random intervals allows new devices to join an existing mesh, and separate meshes to merge together.

`
public void advanceConnectionState(){
        Log.e(TAG, SUB_TAG+"advanceConnectionState");
        switch(connectionState){
            case 0:
                startDiscovering();
                taskAdvertise = new TimerTask() {
                    @Override
                    public void run() {
                        connectionState = 1;
                        advanceConnectionState();
                    }
                };

                timer.schedule(taskAdvertise, ADVERTISE_PERIOD);
                break;
            case 1:
                client.stopDiscovery();
                isDiscovering = false;
                startAdvertising();
                taskAdvertise = new TimerTask() {
                    @Override
                    public void run() {
                        connectionState = 0;
                        advanceConnectionState();
                    }
                };
                timer.schedule(taskAdvertise, DISCOVER_PERIOD);
                break;
        }
`

The above code shows the cycling between advertising and listening. The method is called about every 30 seconds to 2 minutes.
