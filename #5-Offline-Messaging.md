# Offline Messaging

### Offline messaging is handled by the Google Nearby Connections API, which offers the ability to connect devices together to transfer data between them using both Bluetooth and Wi-Fi Direct.

## Functionalities
***
* Transfer text messages and images between users
* Send long-range messages to users whose presence on the network is unknown

## Architecture
***
* Sparse mesh connections by disabling connections between users who know of being connected to the same neighbors
* Long-range messages sent to at most 3 of the geographically closest users to the recipient for each step
* Application cycles between advertise and listen strategies, actively searching for other users then waiting for other users to find them