![IMG_1442](https://github.com/Cue-Graphics/gpio-6i6o/assets/4082369/2b1cc0ba-51e4-460b-8270-5952fe3dd2c4)

(somehow difficult the get crisp photo of the display)

## OSC
The primary protocol served by the device.

## Bonjourname gpio6i6o*178
The name as advertised by bonjour (Multicast DNS).

The MacOS discovery tool shows the gpio 6i6o:

![Screenshot 2024-05-20 at 17 06 12](https://github.com/Cue-Graphics/gpio-6i6o/assets/4082369/1408c5a9-e88c-4884-8d2f-1df26a255512)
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