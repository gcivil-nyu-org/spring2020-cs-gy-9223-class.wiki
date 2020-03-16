# Database Schema
The database schema will be composed of 5 models:
* Venue: contains venue_id, names, descriptions, latitude and longitude
* Event: contains event_id, names, date, descriptions and venue_id (foreign key)
* SensorType: contains sensorType_id, names, processing_formula, and format
* Sensor: contains sensor_id, sensor_name, sensorType_id (foreign key)
* Measurement: contains measurement_id, timestamp, sensor_id (foreign key), event_id(foreign key) and value


The `Measurement` model houses all sensor data. The value field is a jsonfield, a field in which a JSON object can be stored using Django's ORM. The JSON object stored in the jsonfield is the `values` element extracted from a given sensor message in the [JSON Messaging Format](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/JSON-Messaging-Format).

## Converting JSON Message to Database Record

Entry of a record into the database follows this pattern:
1. JSON message is received by the app
2. Relevant 'sensor_id' and 'sensorType_id' is determined from the JSON message
3. `values` field is extracted from the JSON message
4. Current active event (if any) is determined for `event_id`
5. `sensor_id`, `value`, `timestamp`, and `event_id`, along with a timestamp `time`, are entered into the database

## Database Models Diagram
![database model diagram](https://user-images.githubusercontent.com/59923559/76714840-bd7cfc80-66ff-11ea-8176-b4f051366552.png style="zoom:150%;")


## JSONField Explained
A jsonfield in the `data` model will capture the one or more data values relevant to a given telematic message. Though stored in a single row, or record, in the database, a single JSON field can represent several logically grouped data elements.

For example, a jsonfield representing a message from a GPS sensor would contain 2 data elements: latitude and longitude. However, a jsonfield representing a message from a temperature sensor would only contain 1 data element: temperature.

## formula field in SensorType model Explained
Formula is used to identify a specific handler (method) to process the data received by API.