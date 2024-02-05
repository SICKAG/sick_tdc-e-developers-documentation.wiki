In this section, project examples are described and explained. The examples shown here contain larger, more complex files which were developed specifically for the TDC-E device. The following examples are described:

* [MQTT Node-RED GPS Application](#1-mqtt-node-red-gps-application)
* [MySql Go DIO Application](#2-mysql-go-dio-application)
* [MQTT MySql Go GPS Modem Application](#3-mqtt-mysql-go-gps-modem-application)

# 1. MQTT Node-RED GPS Application

[Link to Application Files](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/main/examples/mqtt-node-red-gps)

This application uses Node-RED to set up a connection to a MQTT broker and fetches GPS data via a dedicated websocket continuously to write the data to the TDC-E's internal memory. 

## 1.1. Environment Setup

To run the application successfully, the following interfaces and services need to be set up:

* GPS
* MQTT

If help is needed for setting up GPS, refer to the TDC-E Interface Configuration [for GPS.](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/TDC%E2%80%90E-Interface-Configuration#5-gps) The MQTT broker in the application is not set, as an MQTT server is needed. The server can easily be set up inside the Node-RED application by clicking on the `mqtt` node and adding a new broker address.

## 1.2. Application Implementation

The application that writes messages into a file, sends the message to an MQTT broker and gets GPS data is made with the following nodes:

* `websocket in`
* `function`
* `debug`
* `input`
* `write file`
* `mqtt out`

A screenshot of the application design is provided below:

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/0cf7bcc6-3c3a-49c9-9353-5da15f309ce9)

The programs listens to two inputs: those are a `websocket out` node that continuously fetches GPS data and sets the flow's GPS variable to the current value, and an `input` node that listens on port `45000` for buffer input.

The `add-gps-timestamp` node then parses the data into a readable and functional format, and the object created by the function is written into the debug screen on the right panel of the screen. The object is optionally sent to the `mqtt` broker, whose parameters should be set by the user of the application. The `MQTT broker address` and `QoS` should be set.

***NOTE:*** *Node-RED does not process QoS 2 and QoS 3 and additional functionalities need to be implemented to that effect.*


# 2. MySql Go DIO Application

[Link to Application Files](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/main/examples/mysql-go-dio/worksp)

The LED DIO application is an application that can read and write sensor status by checking a websocket that provides necessary information for DIO data. The application uses a TDC-E device, a sensor, and a LED, and utilizes websockets and a MySql database for its running. When the sensor senses an object in its field, the application waits for the duration of which the object was in the field, then turns on the connected LED which needs to glow a total of seconds that the object was in the field. If another object enters its field during the glowing, the application adds the duration of which the another object was in the field to the current duration time, keeping the LED light on for additional X seconds of time. After the LED stops glowing, the object is written into the MySql database.

## 2.1. Environment Setup

To run the application successfully, the following interfaces and services need to be set up:

* DIO
* MySql database
* LED

The LED needed for the application is connected with the Digital Input Output (DIO) interface, so DIO setup is required before turning on the application. If help for DIO setup is needed, one can refer to the [DIO section](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/TDC%E2%80%90E-Interface-Configuration#1-digital-input-output) of the TDC-E Interface Configuration.


For help on how to set up the MySQL service, please refer to the [MySql Environment Setup](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/Getting-Started-%E2%80%90-Environment-Setup#5-setting-up-mysql-environment).



# 3. MQTT MySql Go GPS Modem Application

[Link to Application Files](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/main/examples/mqtt-qos2-go-gps)

