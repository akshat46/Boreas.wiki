# Offline Messaging

Offline messaging is handled by the Google Nearby Connections API, which offers the ability to connect devices together to transfer data between them using both Bluetooth and Wi-Fi Direct. Messages take the form of either a group message that is broadcasted to the users within close proximity to the sender (both geographically and device mesh-wise), or a long-range one-to-one message that hops between other devices on the mesh to reach its destination.

# Functionalities
***
##  Transfer text messages and images between users


##  Send short-range broadcasts to close by users


##  Send long-range messages to users whose presence on the network is unknown


##  Encrypt and Decrypt private messages so only the recipient can read them


##  Limiting the connection mesh's density


##  Cycling advertise vs listen strategy



## Architecture
***
* Sparse mesh connections by disabling connections between users who know of being connected to the same neighbors
* Long-range messages sent to at most 3 of the geographically closest users to the recipient for each step
* Application cycles between advertise and listen strategies, actively searching for other users then waiting for other users to find them