![IMG_6E413CCD616D-1](https://user-images.githubusercontent.com/4082369/216140862-0f52febb-effd-4259-bd80-7a948109f3f6.jpeg)

(somehow difficult the get crisp photo of the display)

## OSC
The primary protocol served by the device.

## Bonjourname gpio6i6o*178
The name as advertised by bonjour (Multicast DNS).

The MacOS discovery tool shows the gpio 6i6o:

![Screenshot 2023-02-01 at 20 18 54](https://user-images.githubusercontent.com/4082369/216141508-e608bc0b-e1e9-4428-bc2f-5e8f8b4737e4.png)

## DHCP
Indicates Dynamic (DHCP) or Static address.

## Bank: 1
The active bankNr. Received messages need to have this bank, and outgoing messaging will carry this bankNr.

## input
IP adres of the device and listening network port (defaults to 12321).

Set the port to 0 to stop listening to incoming messages (led light will then be dim).

## Output

Target host and port that will receive OSC messages.
Set target host or port to 0 to deactivate outgoing OSC messages.