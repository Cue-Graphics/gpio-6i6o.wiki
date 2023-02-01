The gpio 6i6o device will start, out-of-the-box, with a dynamic address (DHCP).

## Set a static IP address

Start situation: the device has started with an address obtained from a DHCP server, and you would like to change that to a static address.

### Web Landing Page
Go to the device http landing page: note the ip address in the display of the device, just under the word 'Input'. Surf to that address and you will get the following screen:

![Screenshot 2023-02-01 at 11 02 32](https://user-images.githubusercontent.com/4082369/216064538-b7a4bfa2-7bc3-4432-bb36-c3d1830c90bb.png)

### Network
Go to the tab `network`

![Screenshot 2023-02-01 at 15 05 31](https://user-images.githubusercontent.com/4082369/216064719-c36e6497-67ba-4a7a-abae-e7bc3cc9b909.png)

Click on the `use static IP address:` radio button and fill out the given IP address, subnetmask, gateway and DNS.

![Screenshot 2023-02-01 at 15 11 35](https://user-images.githubusercontent.com/4082369/216066192-0ec26a00-ea51-44e5-b96c-de99b3b30a5e.png)

### Save
Then hit the Save button. The system indicate that the changes are accepted and that they will take effect after Reboot. Hit the `Reboot` button.

![Screenshot 2023-02-01 at 15 29 14](https://user-images.githubusercontent.com/4082369/216074057-0d7e2d74-04e5-467f-b5ac-d8707ea81863.png)

### Reboot
After reboot, the device will be available on its new address (change the address in the browser if you would like to access it again).

## Change to a Dynamic IP address (1)

When you know the static address of device.

### Web Landing Page
Go to the device http landing page: note the ip address in the display of the device, just under the word 'Input'. Surf to that address and you will get the following screen:

![Screenshot 2023-02-01 at 11 02 32](https://user-images.githubusercontent.com/4082369/216064538-b7a4bfa2-7bc3-4432-bb36-c3d1830c90bb.png)

### Network
Go to the tab `network`

Hit the `Use dynamic IP address (DHCP)` button.

![Screenshot 2023-02-01 at 15 45 39](https://user-images.githubusercontent.com/4082369/216074787-1ff5464e-a766-40ec-9c9d-13568d879d34.png)

### Save
Hit the save button

![Screenshot 2023-02-01 at 15 46 31](https://user-images.githubusercontent.com/4082369/216075006-9b1b1416-b72c-4aab-8d54-aeffc8190d66.png)

### Reboot
Hit the `Reboot` button. You're back at DHCP.

## Change to a Dynamic IP address (2)

When you do not know the static IP address.

### Reset to factory settings

But a sharp pointy object gently into the little hole at the front, under the word `Reset`. You will feel a little click and the machine will reset to factory settings. That is: Get the IP address from the DHCP server.
