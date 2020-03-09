**RadioReceiver**
----
 This is a Django REST API supporting user to send GET request fetching the RADIO module configuration settings from backend and to send POST request sending JSON-formatted data.

* **URL**

      /radioreceiver

* **Method:**

     `GET` | `POST` 
  
*  **URL Params**

* **Data Params**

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


  * **Code:** 200 <br />
   * **Content (response for GET request):** 
  ```
  {
	    "baudrate": << baudrate configuration for Radio Module >>,
	    "bytesize": << bytesize configuration for Radio Module >>,
	    "parity" : << parity configuration for Radio Module >>,
        "stopbits" : << stopbits configuration for Radio Module >>, 
        "timeout" : << timeout configuration for Radio Module >>, 
  }
  ```
 
* **Error Response:**

  * **Code:** HTTP_400_BAD_REQUEST <br />
  * **Code:** HTTP_401_UNAUTHORIZED <br />
  * **Code:** HTTP_404_NOT_FOUND<br />

* **Sample Call:**

 ```javascript
    $.ajax({
      url: "/radioreceiver",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }

      error : function(r) {
        console.log(r);
      } 
    });
  ```

```javascript
    $.ajax({
      url: "/radioreceiver",
      dataType: "json",
      type : "POST",
      data : {
	   "sensor_id": << sensor id number >>,
	   "values": {
		"value_x" : << some value >>,
		"value_y" : << some value >>,
		"value_z" : << some value >>
	   }
	   "date" : << ISO 8601 date/time >>
      }

      success : function(r) {
        console.log(r);
      }

      error : function(r) {
        console.log(r);
      } 
    });
  ```
  
  

* **Notes:**

 