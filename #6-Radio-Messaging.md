### Android side
* The files that are used in the app for Bluetooth connection and radio message sending are BlueTerm, BluetoothSerialService, and RadioPackage.
 > * All of these files can be found in the [PhoneBluetoothRadio](https://github.com/akshat46/Boreas/tree/master/app/src/main/java/com/sjsu/boreas/PhoneBluetoothRadio) directory.
 >> * Out of these files, BlueTerm and BluetoothSerialService are used for the communication between Raspberry Pi/Linux computer using Bluetooth, while the RadioPackage class is used for dividing and putting back together divided chat message objects into and from, respectively, radio packages. 
 > * The BlueTerm and BluetoothSerialService files are taken, and modified to fit our app's needs, from the opensource app called [BlueTerm](https://github.com/johnhowe/BlueTerm).

For the hardware side of things see our [Radio-Pi repository](https://github.com/ManinderjitS/radio_rasp_python) for details. 