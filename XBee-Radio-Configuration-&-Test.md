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
