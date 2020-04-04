There are 2 ways to connect a raspberry pi to a WiFi/ WiFi hotspot:
- Desktop/GUI: A guide to setting up wireless networking using the Raspberry Pi Desktop
- Command-line: A guide to setting up wireless networking from the command line


### Desktop/GUI
- Once the OS has been installed, start the Raspberry Pi.
- Wireless connections can be made via the network icon at the right-hand end of the menu bar. If you are using a Pi with built-in wireless connectivity, or if a wireless dongle is plugged in, left-clicking this icon will bring up a list of available wireless networks, as shown below.
- If clicking the Network Icon gives the message "Set up Wi-Fi on Localisation tab of Raspberry Pi Configuration to enable Wi-Fi", follow the **Localisation** steps before continuing

![Raspbian](https://upload.wikimedia.org/wikipedia/commons/c/c5/Raspbian_2019.04_application_menu.jpg)

- If no networks are found, it will show the message 'No APs found - scanning...'. Wait a few seconds without closing the menu, and it should find your network.
-Click the network that you want to connect to. If it is secured, a dialogue box will prompt you to enter the network key

See the [official guide](https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md) for more information.

### Localisation
- Click the Raspberry Icon on the top left
- Click "Preferences" then "Raspberry Pi Configuration"
- Click the "Localisation" tab then click "Set WiFi Country"
- WiFi networks should now be available to connect

### Command-line
The official Raspberry Pi Foundation guide on wireless connectivity via CLI is pretty good. Visit [this link](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) to view.

**Note**: If you don't have a display and cannot connect to WiFi, you can edit wireless configurations by plugging the sd card on a computer/laptop and following [this guide](https://raspberrypi.stackexchange.com/a/57023/76089).
