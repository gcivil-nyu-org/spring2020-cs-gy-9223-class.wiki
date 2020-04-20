# Local grafana
## 1. Install Grafana on your machine and start the Grafana server

[Grafana installation guides](https://grafana.com/docs/grafana/latest/installation/)

### MacOS:
- [MacOS instructions](https://grafana.com/docs/grafana/latest/installation/mac/)
```
brew update
brew install grafana
brew services start grafana
```

### Debian/Ubuntu:
- [Debian/Ubuntu instructions](https://grafana.com/docs/grafana/latest/installation/debian/)  
1. Install Grafana: 
```
sudo apt-get install -y apt-transport-https
sudo apt-get install -y software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
```
2. Start the Grafana service using `systemd`, `init.d`, or by executing the binary:

- Use `systemd`:

```
# To start the service and verify that the service has started:
sudo systemctl daemon-reload
sudo systemctl start grafana-server
sudo systemctl status grafana-server

# Configure the Grafana server to start at boot:
sudo systemctl enable grafana-server.service
```

- Use `init.d`:

```
# To start the service and verify that the service has started:
sudo service grafana-server start
sudo service grafana-server status

# Configure the Grafana server to start at boot:
sudo update-rc.d grafana-server defaults
```

- Execute the binary

```
# Note: The grafana-server binary .tar.gz needs the working directory to be the root install directory where the binary and the public folder are located.
./bin/grafana-server web
```

### Windows:
[Windows instructions](https://grafana.com/docs/grafana/latest/installation/windows/)
1. [Download Open Source Edition of Grafana for Windows](https://grafana.com/grafana/download?platform=windows)
2. Install with Windows installer or install the standalone Windows binary (the instructions provide links for each).
3. To run Grafana, open your browser and go to the Grafana port (http://localhost:3000/ is default) and then follow the instructions in [Getting Started](https://grafana.com/docs/grafana/latest/guides/getting_started/).

## 2. Login to Grafana
- The default location of grafana is http://localhost:3000/
- The default login is:
```
username: admin
password: admin
``` 

## 3. Create an admin API token


## 5. Use the admin API token to create a GFConfig in mercury
## 6. How to edit the Grafana instance directly from Grafana (update/reset panels, delete dashboard). 
## 7. Useful actions in Grafana

# Remote-hosted grafana