**RadioReceiver**
----
 This is a Django REST API supporting user to send GET request setting and fetching the RADIO module configuration settings from backend.

* **URL**

      /radioreceiver/<uuid:event_uuid>

* **Method:**

     `GET` 
  
*  **URL Params**

   **Required**

   `enable: must define, set the port on if 1, off if 0`

   **Optional**
   ```
      baudrate: Optional, default 9600
      bytesize: Optional, default 8 bits
      parity: Optional, default no parity
      stop bits: Optional, default one stop bit
      timeout: Optional, default 1 second
      fake: Optional, send fake data for test only
   ```

* **Success Response:**
  * **Code:** 200 <br />
  * **Content (response for GET request):** 
  ```
  {
      "enable" : <<1 means the port is enabled, while 0 means disabled>>
	    "baudrate": << baudrate configuration for Radio Module >>,
	    "bytesize": << bytesize configuration for Radio Module >>,
	    "parity" : << parity configuration for Radio Module >>,
        "stopbits" : << stopbits configuration for Radio Module >>, 
        "timeout" : << timeout configuration for Radio Module >>, 
  }
  ```
 
* **Error Response:**

  * **Code:** HTTP_400_BAD_REQUEST <br />
    **Content:** `{ error : "Missing enable value in url" }`
  * **Code:** HTTP_404_NOT_FOUND<br />
    **Content:** `{ error : "Event uuid not found" }`
  * **Code:** HTTP_503_SERVICE_UNAVAILABLE <br />
    **Content:** `{ error : "No valid ports on the backend" }`

*  **Example url and response**

   **Example url**

   ```
   https://localhost:8000/radioreceiver/d81cac8d-26e1-4983-a942-1922e54a943d?
                enable=1&baudrate=8000&bytesize=8&parity=N&stopbits=1&timeout=None&fake=1
   ```

   **Example response**

   ```
    {
        "enable" : 1
        "baudrate": 9600,
        "bytesize": 8,
        "parity" : "N",
          "stopbits" : 1, 
          "timeout" : 1, 
    }
   ```
  

**Measurement**
----
 This is a Django REST API supporting user to send POST request sending new measurement data to the backend.

* **URL**

        /measurement/<uuid:event_uuid>

* **Method:**

     `POST` 

*  **Data Params**

    JSON messages carrying sensor data will have the following format:

  ```
  {
    "sensor_id": << sensor id number >>,
    "values": {
      "value_x" : << some value >>,
      "value_y" : << some value >>,
      "value_z" : << some value >>
    }
    "date" : << ISO 8601 date/time >>
  }
  ```
* **Success Response:**
  * **Code:** 201 <br />
  * **Content:** 
  ```
  {
      "measurement_timestamp": << ISO 8601 date/time >>,
      "measurement_sensor": << sensor id number >>,
      "measurement_event": << event uuid >>,
      "measurement_value": << json string for value field>>
  }
  ```

* **Error Response:**

  * **Code:** HTTP_400_BAD_REQUEST <br />
    **Content:** `{ error : "Missing enable value in url" }`
  * **Code:** HTTP_404_NOT_FOUND<br />
    **Content(Invalid event uuid):** `{ error : "Event uuid not found" }`

    **Content(Fail to save new model):**

    ```
    {
      "measurement_sensor":["Invalid pk \\"1\\" - object does not exist."],
      "measurement_event":["Invalid pk \\"d81cac8d-26e1-4983-a942-1922e54a943d\\" - object does not exist."]
    }
    ```

*  **Example url and response**

   **Example url**

   ```
    https://localhost:8000/measurement/d81cac8d-26e1-4983-a942-1922e54a943d?
   ```

   **Example json body**

   ```
   {
      "sensor_id": 1,
      "values": {
        "power" : "1.0",
        "speed" : "2.0"
      }
      "date" : "2020-03-11T20:20+01:00"
   }
   ```

   **Example response**

   ```
    {
        "measurement_timestamp": "2020-03-11T19:20:00",
        "measurement_sensor": 1,
        "measurement_event": "d81cac8d-26e1-4983-a942-1922e54a943d",
        "measurement_value": "{\"power\":\"1.0\",\"speed\":\"2.0\"}"
    }
   ```

**Radioport Script**
----

* **Usage**

  This is a simulator script for data sender so that developer can test API without real data incoming from vehicle.

  ```
  radioport.py [-h] -u UUID [-p PORT] [-f [FAKE]] [-d DATA]
  ```

* **Required Arguments**
  ```
  -u UUID, --uuid UUID  Event_uuid for AGEvent
  -p PORT, --port PORT  Port name for serial
  -d DATA, --data DATA  Data to send, must be json string
  ```

* **Optional Arguments**
  ```
  -f [FAKE], --fake [FAKE] send the fake post request
  ```

* **Example usage**

  **Add fake data**

  The port argument is required but its value will not affect the script with --fake argument

  Make sure there have been related events and sensors in your database.

  ```
    python3 ./scripts/radioport.py --uuid d81cac8d-26e1-4983-a942-1922e54a943d --port /dev/tty.SOC --fake --data '{"sensor_id": 1, "values": {"power": "2", "speed": 1}, "date": "2020-02-02T20:21:22"}'
  ```

  **Open serial port**

  The reason why we need uuid is that we need it to call API /measurement/<uuid:event_uuid>, but the vehicle will not send it. Therefore, when we open a new serial port, we need to tell the port what the uuid is.

  ```
    python3 ./scripts/radioport.py --uuid d81cac8d-26e1-4983-a942-1922e54a943d --port /dev/tty.SOC
  ```

 