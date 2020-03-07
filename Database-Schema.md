# Database Schema
The database schema will be composed of 3 models:
* sensors: contains sensor id's, names, and descriptions
* events: contains event id's, names, descriptions, and start/end dates
* data: contains all data elements, as well as associated id's and timestamps

The `data` model houses all sensor data. The data field is a jsonfield, a field in which a JSON object can be stored using Django's ORM. The JSON object stored in the jsonfield is the `values` element extracted from a given sensor message in the [JSON Messaging Format](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/JSON-Messaging-Format).

## Converting JSON Message to Database Record

Entry of a record into the database follows this pattern:
1. JSON message is received by the app
2. Relevant `sensor_id` is determined from the JSON message
3. `values` field is extracted from the JSON message
4. Current active event (if any) is determined for `event_id`
5. `sensor_id`, `value`, `time`, and `event_id`, along with a timestamp `time`, are entered into

## Database Models Diagram
![db_schema](https://i.ibb.co/PrWNNsy/Screen-Shot-2020-03-07-at-1-42-10-AM.png)

## JSONField Explained
A jsonfield in the `data` model will capture the one or more data values relevant to a given telematic message. Though stored in a single row, or record, in the database, a single JSON field can represent several logically grouped data elements.

For example, a jsonfield representing a message from a GPS sensor would contain 2 data elements: latitude and longitude. However, a jsonfield representing a message from a temperature sensor would only contain 1 data element: temperature.