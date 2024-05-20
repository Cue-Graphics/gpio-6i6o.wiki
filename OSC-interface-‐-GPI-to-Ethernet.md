## GPI to Ethernet

### Target Host and Port
When a contact is closed on the gpio 6i6o port, it generates an OSC message and sent to a `host` on a `port`.

Example: if contact 4 is closed, OSC bundle `/press/bank/1/4` is sent to `192.168.0.100` on port `12321`.

By default, these values are not set and no outgoing messages will be sent when a GPI contact closes. The leds on the front of the device will not be lit. When you provide a host and port, the leds will light up. 

![Screenshot 2024-05-20 at 19 40 04 (1)](https://github.com/Cue-Graphics/gpio-6i6o/assets/4082369/a44ca78b-d91e-4a09-ac19-e2a2f9907191)

Hit the `Save` button and changes will take effect immediately (no reboot needed).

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