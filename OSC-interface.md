The primary interface for Ethernet to GPO and GPI to Ethernet is done through OSC. The basic syntax for sending and receiving OSC messages (actually, the device uses OSC bundles, more efficient when multiple commands are being sent) is:

 `/press/button/<bankNr>/<index>` 

You might recognize this format, it is exactly the same as the [companion](https://bitfocus.io/companion) interface - that allows for some nifty interacting between the two.

## Bank number
Similar to a `channel`, a way to set multiple devices on the same network apart. Be default the Bank number is 1. This could be any number, larger than zero and less that 65535. This number is checked again for incoming messages and is included in outgoing messages (so the same bankNr for in~ and output). Incoming messages with a different bank number will be ignored.

Set bank number in the web interface.

![Screenshot 2023-02-01 at 16 03 47](https://user-images.githubusercontent.com/4082369/216079638-0101a87f-f759-4895-bf8b-6f54accbcc4f.png)

Hit the `Save` button and changes will take effect immediately (no reboot needed).