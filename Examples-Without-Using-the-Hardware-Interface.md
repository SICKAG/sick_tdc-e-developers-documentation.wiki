This is the code documentation for the examples created without using the hardware interface, so the data is accessed directly via your TDC-E device. The following examples using direct access are created:

* [Digital Inputs/Outputs (DIO)](#1-digital-inputs-outputs)
* [Analog Inputs (AIN)](#2-analog-inputs)
* [Controller Area Network (CAN)](#3-can)
* [Global Positioning System (GPS)](#4-gps)
* [Modem](#5-modem)
* [RS-232](#6-rs-232)
* [RS-4xx](#7-rs-4xx)
* [1-Wire](#8-1wire)
* [Accelerometer / Magnetometer (ACC/MAG)](#9-acc-mag)
* [Bluetooth](#10-bluetooth)

Examples are created in Python and Go, and mostly also contain a Node-RED example of the same functionalities as reference.

## 1. Digital Inputs Outputs
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/go/worksp)

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/node-red)

## 2. Analog Inputs
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/go/worksp)

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/node-red)


## 3. CAN
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/can/raw-can/websocket/go)

[Node-RED Application Example RAW CAN](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/can/raw-can/websocket/node-red)

## 4. GPS
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/gps/http/worksp)

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/gps/http/flows%20(39).json)


## 5. Modem
[Go Details and Statistics](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/modem/data_stats)

[Go Sending and Receiving Messages](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/modem/messageHandling)

# 6. RS-232
[Go Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/rs232/websocket/go)

[Node-RED Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/rs232/websocket/rs232.json)

# 7. RS-4xx
[Go Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/rs232/websocket/go)

[Node-RED Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/rs232/websocket/rs232.json)


# 8. 1Wire
[Go Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/1wire/websockets/go)

[Node-RED Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/1wire/websockets/1wire-data-info.json)

# 9. ACC MAG
[Go Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/1wire/websockets/go)

[Node-RED Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/1wire/websockets/1wire-data-info.json)

# 10. Bluetooth
[Go Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/1wire/websockets/go)

[Node-RED Application](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/1wire/websockets/1wire-data-info.json)


# Final Thoughts

The examples described here have been implemented as simple code snippets to demonstrate the usage of the described interfaces. Still, even with more complicated application needs, often times the same techniques are used, so it is beneficial to take a look at the way they work. Since most of the data is fetched from websockets and/or REST APIs, the process will mostly look the same each time one works with fetching and storing data this way, with differences in data structure and usage logic.

Make sure to check out [TDC-E Configuration](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/TDC%E2%80%90E-Configuration) to set up your working environment properly before implementing the described logic. Happy coding!
