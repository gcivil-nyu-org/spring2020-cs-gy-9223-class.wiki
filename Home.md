Welcome to the Mercury Telemetry wiki!

## Mercury Telemetry

This project is an open source, general purpose telemetry application intended for university and amateur vehicle competition teams. Mercury Telemetry can be used to collect remote measurements from competition vehicles, then relay and display them to inform the vehicle's crew of key status indicators.

Collection of basic, generally useful data points like speed, acceleration, orientation, and GPS location will be covered in the project. If other data points not covered in this project would be useful for a vehicle team, Mercury Telemetry's modular design is intended to be easy to modify to fit new data collection use cases.

## Mercury Structure

Mercury Telemetry is comprised of two main systems: Hardware and Software. Hardware covers data collection sensors, structuring of the data, and transmission off of the vehicle. Software covers reception of the transmitted data, storage in a database, and useful data visualization.

### Hardware Overview

Raspberry Pis are Mercury's main computers. Mercury's base structure uses two Raspberry Pis: one Pi reads and formats sensor data, the other transmits the data off-vehicle. The Pi's can transmit data either via a line-of-sight radio or over the internet; both methods can be received by Mercury's software.

### Software Overview

The software for this project is a Django web app that can be hosted either on a local device (laptop, desktop, etc.) or on a remote server, to be accessed by laptops and tablets via the internet. The software receives data sent from the Raspberry Pis and stores it in a database. The web app can be used to reconfigure the database models to add or remove sensors.

The app leverages Grafana, a data analytics and monitoring tool, to visualize incoming data in useful charts. Data like speed and acceleration can be shown over time.