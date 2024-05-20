The primary interface for Ethernet to GPO and GPI to Ethernet is done through OSC. The basic syntax for sending and receiving OSC messages (actually, the device uses OSC bundles, more efficient when multiple commands are being sent) is:

 `/press/button/<bankNr>/<index>` 

You might recognize this format, it is exactly the same as the [companion](https://bitfocus.io/companion) interface - that allows for some nifty interacting between the two.

## Bank number
Similar to a `channel`, a way to set multiple devices on the same network apart. Be default the Bank number is 1. This could be any number, larger than zero and less that 65535. This number is checked again for incoming messages and is included in outgoing messages (so the same bankNr for in~ and output). Incoming messages with a different bank number will be ignored.

Set bank number in the web interface.

![Screenshot 2023-02-01 at 16 03 47](https://user-images.githubusercontent.com/4082369/216079638-0101a87f-f759-4895-bf8b-6f54accbcc4f.png)

Hit the `Save` button and changes will take effect immediately (no reboot needed).

## Ethernet to GPO

### Listening port:
Defaults to 12321, could be any number between 1024 and 65535. Set it through the web interface. A factory reset puts this number back to 12321.

When the port is set to zero, all incoming messages will be ignored and the first 6 leds will not be lit.

### _Argumentless_ message and 'auto open'
An OSC message without an argument (`/press/bank/1/1`) will close a contact and automatically open it again after the set time. This time by default 15 milliseconds. Set it through the web interface.

### OSC message with argument
When an argument is provided (either 1 or 0), the contact is kept closed (1) or opened (0) permanently until another message is received.

![Screenshot 2023-02-01 at 16 18 48](https://user-images.githubusercontent.com/4082369/216083512-fe36e670-36bf-46d5-aaae-0cef9667508c.png)

## GPI to Ethernet

### Target Host and Port
When a contact is closed on the gpio 6i6o port, it generates an OSC message and sent to a `host` on a `port`.

Example: if contact 4 is closed, OSC bundle `/press/bank/1/4` is sent to `192.168.0.100` on port `12321`.

By default, these values are not set and no outgoing messages will be sent when a GPI contact closes. The leds on the front of the device will not be lit. When you provide a host and port, the leds will light up. 

### Contact changes
By default, a OSC bundle is sent when contact closes, not when it opens again. This behaviour can be changed in the web interface, generating also a message when the contact opens again.

## Using CURL to set the settings

All the above setting can be sent to the device using CURL, Insomnia or Postman (or any other REST API tool).

Example: 

```
curl --request POST \
  --url http://192.168.0.178/osc \
  --header 'Content-Type: application/json' \
  --data '{
{
  'bank': 1,
  'ethernet_to_gpo': {
    'port': 12321,
    'autoUpDuration': 15
  },
  'gpi_to_ethernet': {
    'host': '0.0.0.0',
    'port': 12321,
    'reactOnContactClosed': true,
    'reactOnContactOpen': false
  }
}
```