Steps to connect Raspberry Pis via LAN:
1. [**IMPORTANT**] Make sure that you have executed the [Raspberry Pi setup script](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/blob/master/hardware/setup/raspberrypi-common.sh) on both of the Raspberry Pis. To do the same use the following script
   ```
   curl -o- https://raw.githubusercontent.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/master/hardware/setup/raspberrypi-common.sh | bash
   ```
2. Make sure the raspberry Pis are connected to the internet via their respective WiFis.
3. Update each Pi using the following commands:
   ```
   sudo apt-get update -y && sudo apt-get upgrade -y && sudo apt-get autoremove -y
   ```
4. Connect Pis using a LAN cable. The Pis are connected.
5. To find the LAN info of each Pi, you can use `ifconfig eth0` command or you can use the following command to find the IP address of LAN connection.
   ```
   ifconfig eth0 | grep "inet " | awk '{print $2}'
   ```
   **NOTE**: If IP address of the LAN connection is not shown using the above command, reboot LAN cable and reboot both Pis

Steps to test the connection:
1. On the first Pi, run a `SimpleHTTPServer` using the following command.
   ```
   python -m SimpleHTTPServer 3322
   ```
2. On the second Pi, run the following command to ping the first Pi. Replace `<ip>` with the IP of the first Pi.
   ```
   curl <ip>:3322
   ```
   On success, you will be able to see soemthing similar to the following on the server running on first Pi.
   ```
   169.254.187.204 - - [08/Apr/2020 14:51:34] "GET / HTTP/1.1" 200 -
   ```

   And on the second Pi, you will be able to see a text view of HTML file.