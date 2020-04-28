## Install Grafana
## Add a Grafana Host
## Manage Grafana Hosts
## Manage Event Dashboards
## Manage Sensor Panels
### Graph types

## Install Grafana
- You can install Grafana on your local machine or host Grafana using a hosting service. 
- Hosting options include:
    - GrafanaCloud Hosted Grafana: Hosting is done directly by Grafana. (Note: For free accounts, there is a limit of 5 dashboards.)
    - Deploy Grafana in a docker container using a hosting service like AWS Elastic Beanstalk or Heroku.
## Add a Grafana Host
1. Go to the Add Grafana Host tab.
2. Fill out the Add Grafana Host form (Fig 1):
    - Label: A name for this grafana host (e.g. Local, Remote).
    - Hostname: The Grafana hostname for this host (e.g. http://localhost:3000, http://abc123.grafana.net).
    - Username: Your Grafana username. (Grafana's default username is admin.)
    - Password: Your Grafana username. (Grafana's default password is admin.)
3. Hit Submit. 
4. Once we validate your Grafana details, we will:
    - Create an Event Dashboard for each of your events.
    - Fill each dashboard with Sensor Panels.

## Manage Grafana Hosts
1. Go to Existing Grafana Hosts to view all of your configured Grafana instances (Fig 2a)
    - Choose Show Dashboards to view and manage the dashboards and panels for a host (Fig 2b).
    - Delete: Deletes the GFConfig. Wipes the Grafana instance of all dashboards and datasources.
2. View and manage the dashboards and panels for a host (Fig 2b). 
3. Delete Dashboard: Deletes the entire dashboard from Grafana. (Once you delete a dashboard, you can create it again).
4. Update Panels: For choosing which sensor panels to display in the dashboard. Choose from the Sensor
Panels list. All of the panels will be restored to their default settings.
5. Reset Panels: Reset the dashboard to include all of the currently available sensors. All of the panels will be
restored to their default settings.
6. View Dashboard in Grafana: View and edit the dashboard in your Grafana instance.

## Manage Event Dashboards
1. Add an Event Dashboard to Grafana (Fig 3)
- Create an Event in Manage Events.
- Navigate to the event dashboard (go to Existing Grafana Hosts --> Show Dashboards for the appropriate Grafana host).
- Select an event from the dropdown and Add Dashboard for this Event.

## Manage Sensor Panels
1. Create a Sensor Panel in a Grafana Dashboard (Fig 4a)
- Create an Event Dashboard if you haven't already. 
- Create a Sensor in Configure Sensors.
- Once you add the sensor in Mercury, a sensor panel will be added to each of your Grafana dashboards. 
2. Delete a Sensor Panel from a Grafana Dashboard (Fig 4b)
- Unselect the sensor from the Sensor Panels list for the dashboard and hit Update Panels. 
3. Reset all of the Sensor Panels (Fig 4c)
- Reset Panels will reset the dashboard to contain all available sensor panels, reset to their original settings

### Graph types
- The Mercury/Grafana integration supports the following graph types: 
    - Graph: value(s) plotted vs. time
    - Map: for GPS data
    - Gauge: single-valued gauge, displays the most recent value
