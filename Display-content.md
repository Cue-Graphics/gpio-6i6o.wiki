![IMG_1442](https://github.com/Cue-Graphics/gpio-6i6o/assets/4082369/2b1cc0ba-51e4-460b-8270-5952fe3dd2c4)

(somehow difficult the get crisp photo of the display)

## Screen content
- Upper left corner: `OSC`, the primary protocol served by the device.
- Upper right corner: device name `gpio6i6o*220` as advertised via Multicast DNS/Bonjour
- 2nd line right corner: `DHCP`, ip address was obtained via DHCP. Alternative is `Static`.
- 2nd line right corner: `Bank:1`, Message Bank this server is listening on.
- Input: `host` and `port` of this device (port 12321 is default).
- Output: `host` and `port` of remote device. If not set, this line will be empty

Change these values via the device API of via the UI of the device. Put the above ip (in this example: `http://192.168.0.220`) in a browser and press return.

## Multicast DNS/Bonjour name 

The MacOS discovery tool shows the gpio 6i6o:

![Screenshot 2024-05-20 at 17 06 12](https://github.com/Cue-Graphics/gpio-6i6o/assets/4082369/1408c5a9-e88c-4884-8d2f-1df26a255512)
## DHCP
Indicates Dynamic (DHCP) or Static address.