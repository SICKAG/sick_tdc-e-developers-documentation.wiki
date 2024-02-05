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

A MySql database and table are used to store all sensor data. The following data is measured and stored into the diobase database and into the `dios` table:

`id` - identification number of the object
`duration` - duration of time the object is in the sensor's field of view
`whattime` - timestamp of occurrence

For help on how to set up the MySQL service, please refer to the [MySql Environment Setup](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/Getting-Started-%E2%80%90-Environment-Setup#5-setting-up-mysql-environment).

## 2.2. Application Implementation

The DIO LED detection program for Go is implemented by creating three separate packages which are interconnected and work together to achieve the desired functionalities. This section describes the program implementation by separating the section into subsections that explain the code logic behind the created packages. Additionally, a bash file called diosend.bat will be described.

### 2.2.1. The `main` package

The main package imports the following modules:

* `bytes`
* `database/sql`
* `dioled/webapi`
* `encoding/json`
* `fmt`
* `net/http`
* `net/url`
* `sync`
* `time`

The program is started in the `main()` function which operates by creating two wait groups, used for waiting for launched goroutines. Goroutines are lightweight threads which are managed by the Go runtime and must be synchronized since they use the same address space.

Two routines are started simultaneously:

* a goroutine running the **REST API**
* a goroutine running the **main program**

The main part of the program is located in the **main.go** file and continuously fetches the current state of the sensor. This is done by sending an authenticated request to a server, using an `http client`from `net/http`.

```
func getDio(token, url string) Dio {
	client := &http.Client{}
	req, _ := http.NewRequest("GET", url, nil)
	req.Header.Add("Authorization", "Bearer "+token)
	resp, _ := client.Do(req)

	var dio Dio
	json.NewDecoder(resp.Body).Decode(&dio)
	return dio
}
```

The client is set to create a new default `http.Client{}` struct and takes the address of the struct. A new `HTTP Request` and uses the `GET` method to send a request to the URL of the service, adds the authorization token, then waits for the response using `client.Do`. A new Dio variable is created and a JSON decoder is used to decode the response body and set it to the variable before returning it.

If the sensor is on (an object enters the sensor's field), and time has not started counting yet, the program begins counting time. Then, once the sensor is off, time is stopped and the program calculates time elapsed between the sensor registering the object and the object leaving its field. A lock from `sync` is used to assure that different routines do not access the total glowing time variable at the same time, the elapsed time is appended to the glowing time, and the resource is then unlocked.

```
// lock so only one routine may update the value

totalGlowingTimeLock.Lock()
totalGlowingTime += elapsed
totalGlowingTimeLock.Unlock()
```

Afterwards, the LED starts glowing, which is done by sending a JSON string to the server via `POST` method.

Remaining glow time is calculated and the routine sleeps for a millisecond to ensure the process is updates as soon as possible. If the total glowing time is larger than 0, the total duration of LED glowing time is inserted into the database, ensuring the variable is locked once again as it is reset to 0.

To insert into the database, the database is prepared for connections with the following line of code:

```
db, err := sql.Open("mysql", "root:TDC_arch2023@tcp(192.168.0.100:3306)/diobase")

```

An SQL query is created and the routine is completed.


### 2.2.2. Webapi package

The other goroutine that is started is running a REST API Web Service. To run, it imports the following modules:

* `database/sql`
* `fmt`
* `log`
* `net/http`
* `dioeld/middleware`
* `github.com/gin-gonic/gin`
* `github.com/gin-contrib/cors`

The REST API is created using the `gin` module, which sets up a default router, sets up a `GET` website on which the values will be presented, and fetches all DIO objects from the `diobase` database.

Additionally, the service uses `cors` which currently enables communication with the `"http://localhost:8201"` and `"http://192.168.0.100:8201"`origin. If other origins should be able to communicate with the program, add them to the slice.

```
config := cors.DefaultConfig()
config.AllowOrigins = []string{"http://192.168.0.100:8201", "http://localhost:8201"}
outer.Use(cors.New(config))

```

As an added security measure, an IP white list was implemented through the middleware package. When any whitelisted page runs on port **6001**, the application shows the fetched data in JSON format from the database.

The package is accessed through the `InitializeWebAPI()` function which is written with a capital first letter to be accessible by other packages. All other functions are private.

To see the REST Web API data, go to http://192.168.0.100:6001/api/v1/detection when running the application. To see structured data on a graphical user interface (GUI), go to the `gui` folder, then click on `index.html` to show a simple HTML page that provides data it fetches from the REST API.

### 2.2.3. Middleware Package

The middleware is a small package that uses the following modules:

* `net/http`
* `github.com/gin-gonic/gin`

It consists of a single function called `IPWhiteList()` which takes in a map of trusted web addresses, and if the IP address that is trying to access the server isn't one of the whitelisted addresses, the program aborts the process and exits with a forbidden status.

This way, only IP addresses that are written to be whitelisted can view the data. The current implementation lists the following IPs as whitelisted:

```
var IPWhitelist = map[string]bool{
	"127.0.0.1":     true,
	"192.168.0.100": true,
}
```

To add another IP address to the list, write it down into the dictionary. The dictionary is located in **webapi.go**.

# 3. MQTT MySql Go GPS Modem Application

[Link to Application Files](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/main/examples/mqtt-qos2-go-gps)

