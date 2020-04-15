# Database Schema
The database schema will be composed of 5 models:
* Venue: contains uuid, names, descriptions, latitude and longitude
* Event: contains uuid, names, date, descriptions and venue_uuid (foreign key)
* SensorType: contains id, names, processing_formula, and format
* Sensor: contains id, name, type_id (foreign key)
* Measurement: contains uuid, timestamp, sensor_id (foreign key), event_uuid(foreign key) and value


The `Measurement` model houses all sensor data. The value field is a jsonfield, a field in which a JSON object can be stored using Django's ORM. The JSON object stored in the jsonfield is the `values` element extracted from a given sensor message in the [JSON Messaging Format](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/wiki/JSON-Messaging-Format).

## Converting JSON Message to Database Record

Entry of a record into the database follows this pattern:
1. JSON message is received by the app
2. Relevant 'sensor_id' and 'sensorType_id' is determined from the JSON message
3. `values` field is extracted from the JSON message
4. Current active event (if any) is determined for `event_id`
5. `sensor_id`, `value`, `timestamp`, and `event_id`, along with a timestamp `time`, are entered into the database

## Database Models Diagram
![Screen Shot 2020-03-15 at 22 30 11](https://user-images.githubusercontent.com/59923559/76718298-a5f84080-670c-11ea-9478-120ba3bacbd9.png)


## JSONField Explained
A jsonfield in the `data` model will capture the one or more data values relevant to a given telematic message. Though stored in a single row, or record, in the database, a single JSON field can represent several logically grouped data elements.

For example, a jsonfield representing a message from a GPS sensor would contain 2 data elements: latitude and longitude. However, a jsonfield representing a message from a temperature sensor would only contain 1 data element: temperature.

The purpose of Jsonfield in model is clearly explained above, here we also need to know that usually the Json object will be sent as String format instead of dict-like format, but that will not affect anything in our backend, we handled this properly, the dict-like object will be parsed from Json String and get processed in the following actions.

Here is an example of Json object for sensortype, the measurement data follow the same scenario.

```
    #Example for a sensortype record, refer to model.py to learn more details about this model 
    {
        "model": "ag_data.agsensortype",
        "pk": 1,
        "fields": {
            "name": "Simple Temperature Sensor",
            "processing_formula": 2,
            "format": {
                "result": {},
                "reading": {
                    "reading": {
                        "unit": "Celsius",
                        "format": "float"
                    }
                }
            }
        }
    },
```
## formula field in SensorType model Explained
Formula is used to identify a specific handler (method) to process the data received by API.