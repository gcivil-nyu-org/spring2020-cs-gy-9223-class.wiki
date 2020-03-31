The documents how to configure XBee Pro S2C modules as transceivers and how to transmit between them while attached to a **Raspberry Pi** and a **Laptop**.

## Components

The following components are required for this test:
* (x2) XBee Pro S2C
* (x2) XBee USB Adapter board
* (x2) USB A-to-B Adapter wire
* (x1) USB-to-USB mini adapter wire
* (x1) Raspberry Pi 3
* (x1) Monitor
* (x1) HDMI Cable
* (x1) USB Mouse
* (x1) USB Keyboard

## Configure XBee Radio using XCTU

1. Download XCTU from [here](https://www.digi.com/products/embedded-systems/digi-xbee/digi-xbee-tools/xctu#productsupport-utilities)
2. Designate the radios as XB1 and XB2
3. Configure first radio ([Video Tutorial](https://www.youtube.com/watch?v=cf3RLBg4t5s))

    a. Connect XBee to adapter board, and the adapter board to laptop USB port using the USB A-to-B cable

    b. Launch XCTU

    c. Click “Discover Radio” button at the top left

    d. Select listed USB serial port (ex. On Mac: usbserial-DN05UVKN)

    e. Click Next and Finish

    f. For **ZigBee**: (XB1 & XB2) Click “Update”, select firmware “ZIGBEE TH PRO -> 4061”, then update

    (XB1) Select the radio module from the list on the left

         PID	1234
         DL	FFFF
         NI	COORDINATOR	(optional)
         CE	ENABLE

    (XB2) Select the radio module from the list on the left

        PID	1234
        DL	0
        NI	ROUTER		(optional)
        CE	DISABLE
        JV	ENABLE

    g. For **802.15.4**: (XB1 & XB2) Click “Update” and select firmware “802.15.4 TH PRO -> 2003”, then update

    (XB1) Select the radio module from the list on the left

        CH	C
        PID	1234
        DL	FFFF
        MY	0
        CE	COORDINATOR [1]

    (XB1) Select the radio module from the list on the left

        CH	C
        PID	1234
        DL	0
        MY	1
        CE	ENDDEVICE [0]

4. Test transmission

    a. Click the terminal window at the top right

    b. Click the “Close” button in both terminal tabs (one for each radio)

    c. Type messages into the console log and check to see those same messages appearing on the other radio’s terminal

## Transmit / Receive from Raspberry Pi

1. Connect the RPi to power using the USB-to-USB mini cable

2. Connect the RPi to the Monitor via the HDMI cable, and connect the mouse and keyboard to the RPi’s USB ports

3. Connect one of the configured XBee/Adapter combos to an RPi USB port

4. Open a terminal on the RPi

    a. Typing “ls /dev/tty*” should list all serial ports, and “ttyUSB0” should appear

5. Create two files on the RPi, serial_read.py and serial_write.py using the code here

    a. Modify the port line to “port=’/dev/ttyUSB0’”

6. Connect the other configured XBee/Adapter combo to the laptop

    a. Open XCTU, search for and find this XBee

    b. Open the Terminal for that device and click “Close” button

7. Test receiving on RPi (read)

    a. Run “python serial_read.py” on the RPi

    b. In XCTU, type in messages

    c. Messages should display on the terminal on the RPi

8. Test sending from RPi (write)

    a. Run “python serial_write.py” on the RPi

    b. In XCTU, the terminal should show the incoming counter messages

    c. In any terminal on the laptop “screen /dev/tty.usb*” also shows incoming messages