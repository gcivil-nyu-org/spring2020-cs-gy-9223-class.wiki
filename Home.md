Welcome to the Mercury Telemetry wiki!

# Mercury Telemetry

This project is an open source, general purpose telemetry application intended for university and amateur vehicle competition teams. Mercury Telemetry can be used to collect remote measurements from competition vehicles, then relay and display them to inform the vehicle's crew of key status indicators.

Collection of basic, generally useful data points like speed, acceleration, orientation, and GPS location will be covered in the project. If other data points not covered in this project would be useful for a vehicle team, Mercury Telemetry's modular design is intended to be easy to modify to fit new data collection use cases.

# Project Structure

Mercury Telemetry is comprised of two main systems: Hardware and Software. Hardware covers data collection sensors, structuring of the data, and transmission off of the vehicle. Software covers reception of the transmitted data, storage in a database, and useful data visualization.

### Hardware Overview

Raspberry Pis are Mercury's main computers. Mercury's base structure uses two Raspberry Pis: one Pi reads and formats sensor data, the other transmits the data off-vehicle. The Pi's can transmit data either via a line-of-sight radio or over the internet; both methods can be received by Mercury's software.

### Software Overview

The software for this project is a Django web app that can be hosted either on a local device (laptop, desktop, etc.) or on a remote server, to be accessed by laptops and tablets via the internet. The software receives data sent from the Raspberry Pis and stores it in a database. The web app can be used to reconfigure the database models to add or remove sensors.

The app leverages Grafana, a data analytics and monitoring tool, to visualize incoming data in useful charts. Data like speed and acceleration can be shown over time.

# Resources

The following links are useful resources for developing on and using Mercury Telemetry.

### Data Structure

[JSON Messaging Format](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/JSON-Messaging-Format): A standard JSON format is used for sending and receiving data messages. Sensor readings are encapsulated into this format on the Pi and are unpacked into the database model when received by the telemetry web app.

[Database Schema](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Database-Schema) : Mercury's database follows a unique structure to allow new sensors to be added without remigrating associated Django models.

### Software Guides

[PostgreSQL Setup Guide](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/PostgreSQL-Setup-Guide) : Step-by-step instructions for installing PostgreSQL, creating a database table, and migrating the database.

[RadioReceiver API Documentation](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/RadioReceiver-API-documentation): Documentation for using a custom Django REST API tool to get and receive JSON data messages.

[Geckodriver Install Instructions](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Geckodriver---Install-instructions) : Install instructions for the Geckodriver tool

### Hardware Guides

[Connecting Raspberry Pi to WiFi](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Connecting-Raspberry-Pi-to-WiFi-hotspot) : Step-by-step instructions for setting up a Raspberry Pi to automatically connect to a WiFi network.

[XBee Radio Configuration & Test](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/XBee-Radio-Configuration-&-Test) : Step-by-step instructions on connecting XBee radio modules to a Raspberry Pi and enabling line-of-sight radio communications between a Raspberry Pi and a laptop.

[Hardware Prerequisites](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Hardware-Prerequisites) : Necessary hardware for Mercury Telemetry.

### Development Info

[Backend Team](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Backend-Team)

[Backend Team Development Process](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Backend-Team-Development-Process)

[Hardware Team Modified Gitflow](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/Hardware-Team-Modified-GitFlow)