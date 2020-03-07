JSON format will be used for messaging in the following cases:
* Board-to-board messaging via an ethernet cable or other hardwire
* Board-to-locally-hosted app via radio messaging, to be received by the local host's serial radio
* Board-to-remotely-hosted app via internet messaging or ITTP, received by the deployed app's API endpoint

Firmware on boards will read incoming sensor data and package it into the JSON format. Both the locally and remotely hosted apps will extract the data values from a received JSON message and store them in their database.

JSON messages carrying sensor data will have the following format:

`
{
	"sensor_id": << sensor id number >>,
	"values": {
		"value_x" : << some value >>,
		"value_y" : << some value >>,
                "value_z" : << some value >>
	}
	"date" : << ISO 8601 date/time >>
}
`

The number of fields in "values" will vary with the number of relevant fields needed per update from a particular sensor (ex: gps will have 2 fields, latitude and longitude).