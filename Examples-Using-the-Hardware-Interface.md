This is the code documentation for the examples created using the hardware interface. The following examples using the hardware interface are created:
* [Digital Inputs/Outputs (DIO)](#1-digital-inputs-outputs)
* [Analog Inputs (AIN)](#2-analog-inputs)
* Controller Area Network (CAN)
* Accelerometer/Magnetometer (ACC/MAG)
* Bluetooth
* Global Positioning System (GPS)
* Modem
* RS-232
* 1-Wire


Examples are created in Python and Go, and mostly also contain a Node-RED example of the same code as reference.


## 1. Digital Inputs Outputs
[Python Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/digital-input-output/http/python)

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/digital-input-output/http/node-red)

Two simple separate Python programs are created. The first program is used for continuously fetching the DIO value via websocket, checking whether the sensor has detected something and setting the LED on as a response. The second program is used to set the DIO state to 1 or 0, or to set the LED on or off.

Afterwards, a Node-RED application example is provided.

#### 1.1. Fetching DIO State from API (Python)

To fetch the state of a DIO in Python, the following libraries are used:

* `requests`
* `json`
* `time`

The `requests` library is needed to access the API data as requests to the server are sent though it. The `json` library is needed for working with `JSON` data from the response object, while the `time` module is used to make the program wait.

This example fetches the state of **DIO_B**. Before fetching the state of a pin, the user first needs to be authenticated with *Bearer token authentication*. The token is generated as follows:

```
# gets authentication token for http requests  
def getToken():
    tokenUrl = "http://192.168.0.100:59801/user/Service/token"
    password = "PASSWORD"
    myobj = {'password':password}
    headers = CaseInsensitiveDict()
    # setting header
    headers["Content-Type"] ="application/x-www-form-urlencoded"
    resp = requests.post(tokenUrl, data = myobj, headers=headers)
    token = json.loads(resp.text)
    return token["token"]

```

The token is fetched from the `http://192.168.0.100:59801/user/Service/token` URL and a default password is provided and added to the request's header with the `Content-Type` set to `application/x-www-form-urlencoded`. The response uses the `POST` method to send the request, then returns a response.

The program fetched the DIO state of pin B every five seconds indefinitely. It does so by calling the `fetchCurrState` method, which calls `getDio` in its body. This is how the code is implemented:

```
# fetches DIO state
def fetchCurrState(token):
    resp = getDio(token, "http://192.168.0.100:59801/tdce/dio/GetState/DIO_B")
    return resp['Value']

# gets dio_b object from url 
def getDio(token, url):
    api_response = requests.get(url, auth=BearerAuth(token))
    data = api_response.text
    resp = json.loads(data)
    return resp

```

To get the DIO_B state, the URL `http://192.168.0.100:59801/tdce/dio/GetState/DIO_B` is accessed by sending a `GET` request to the address, providing an authentication token. The data is read from the API response, then the value is extracted from it, printing the value to the terminal.

#### 1.2. Setting DIO State with API (Python)

This application was made to demonstrate setting a DIO state to 0 or 1, depending on the user input. The main program looks like this:

```
if __name__ == "__main__":
    payload = str(sys.argv[1])

    if(payload=="1"):
        js = '[{ "DioName": "DIO_A", "Value": 1, "Direction": "Output" }]'
    elif(payload=="0"):
        js = '[{ "DioName": "DIO_A", "Value": 0, "Direction": "Output" }]'
    else:
        print("Wrong value for DIO state.")
    token = getToken()
    setDios(token, js)

```
It is started by providing an argument to the Python script, which is then read into the `payload` variable. If the user input is equal to `1`, it sets the value of the **DIO** to `1`, and if it is `0`, it sets the value to `0`. It fetches the authentication token in the same way as it was fetched in the example above, then sets the state to the user input using the following code:

```
def setDios(token, js):
    #set LED state
    url = "http://192.168.0.100:59801/tdce/dio/SetStates"
    headers = CaseInsensitiveDict()
    headers["Content-Type"] = "application/json"
    requests.post(url, data=js, auth=BearerAuth(token), headers=headers)

```
It sends the created `json` string to the specified `url`, adds a `application/json` header, then posts the data using `requests.post`, successfully turning the DIOs ON and OFF.

### 1.3. Getting DIO objects from REST API (Node-RED)
This program was implemented to fetch a DIO object from the URL `http://192.168.0.100:59801/tdce/dio/GetState/DIO_B`. To do so, it uses the following nodes:

* `inject`
* `function`
* `http request`
* `json`
* `debug`

Upon injecting into the first function node, the flow gets a token from the current flow and sets a message header with the following fields:
```
msg.headers = {
    "authorization": "Bearer " + String(token)
};

```
This will create a new `authorization` header with a *Bearer authentication token*, which will be set by the function. The `http request` node is then used to send a `GET` request to the specified URL for fetching the value of the **B DIO**, and it will use the authentication provided in the previous function. The response object is formatted from a `json` object to a *Javascript* object, then printed to the *debug* panel on the right side of the screen.

Now, if the token is not set yet, or has expired, the response we get from the server will have the following: `msg.statusCode == 401`. If that is the case, the program will continue with fetching the **bearer authentication token** from the URL `http://192.168.0.100:59801/user/Service/token`.

To do so, *function 7* sets up a `msg.payload` object with a provided password for fetching the authentication token. It will be sent to a `http request` node using a `POST` method and will add the corresponding header. As response, it provides a token object whose value is extracted before the first function used for getting a DIO value is called again. After setting the token, the received object will contain a DIO object.

***NOTE:*** *In case of extending the application, make sure to check whether the DIO state is not empty when further working with the values after fetching the http response from the DIO API. The token will expire after some time, so it is recommended to set this check in order to get only functional objects.*

## 2. Analog Inputs
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/go/worksp)

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/node-red)

In this section, code written in the Go programming language for working with analog inputs is provided. An example in Node-RED is also provided. Fetching AIN data from a REST API, fetching from a websocket that returns new and previous values of AINs, and writing fetched data a database will be discussed.
The program shown here is written in Go fetches data from a REST API and websocket in two separate goroutines and then writes some of the data fetched from the websocket into a analog_base database.

The database's structure, called **analog_base** with the data table **analogi**, is the following:

* `id (integer)` - the identification number of the signal
* `whattime (timestamp)` - the timestamp of the object saving
* `value (float)` - the value of the analog input

Next up, a Node-RED application performing the same functions will be discussed. 

### 2.1. Fetching AIN Data from REST API (Go)
The following section describes fetching data from REST APIs using **authorized HTTP Requests**. In the first goroutine of the *main.go* program, the following data is fetched:

* all AIN states
* all AIN values
* specific AIN state
* specific AIN value

To fetch data, an **authentication token** needs to be generated and fetched so that the states and values can be accessed. Find the function that fetches the token below.
```
func getToken() string {
	tokenURL := "http://192.168.0.100:59801/user/Service/token"
	password := "PASSWORD"

	form := url.Values{}
	form.Add("password", password)

	resp, err := http.PostForm(tokenURL, form)
	if err != nil {
		fmt.Println("Error making request:", err)
		return ""
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		fmt.Println("Response status code:", resp.StatusCode)
		return ""
	}

	var tokenResp TokenResponse
	err = json.NewDecoder(resp.Body).Decode(&tokenResp)
	if err != nil {
		fmt.Println("Error decoding JSON:", err)
		return ""
	}

	return tokenResp.Token
}

```
The token *URL* and *password* are provided and added to the URL form. The form is then posted using an `http` object and the token is decoded from the received `JSON` response. This token is then used in all other **HTTP requests**.

The application then fetches all states and values before fetching the state and value of the AIN that was set up in the environment. During the making of the project, "AIN_A" was used as the analog input and was declared in the `ain` variable that can be changed according to the needed input. The code for fetching those values is very similar, the only difference being the output type and URLs, so only one example will be provided.

Below is the function for getting all analog input values.
```
type AnalogVal struct {
	AinName string  `json:"AinName"`
	Value   float64 `json:"Value"`
}

func getAllAnalogValues(token string) []AnalogVal {
	url := "http://192.168.0.100:59801/tdce/analog-inputs/GetValues"
	resp := sendRequest(token, url, "GET")
	defer resp.Body.Close()
	var analogValues []AnalogVal
	err := json.NewDecoder(resp.Body).Decode(&analogValues)
	if err != nil {
		fmt.Println("Error decoding JSON: ", err)
		return nil
	}
	return analogValues
}

```
The provided function operates as following: it sets the URL for fetching values and sends a `GET` request to the provided URL, authenticating the user with the previously generated token. It creates a list of analog values, a defined struct with an `AinName` and `Value` parameter, then decodes the `JSON` response and maps the response body to the `analogValues` type, returning it in case there are no errors.

### 2.2. Fetching AIN Data from Websocket (Go)
The websocket that is implemented in the second goroutine listens for any kind of change between values of analog inputs. Whenever the value changes, the program fetches a `JSON` object from the websocket and writes the ID, timestamp of the event and the new value of the object into the database. A change happens any time the DIO and AIN wire are connected or disconnected. The change will then be written into the database. This is an example of the records in the **analogi** table in analog_base.
```
mysql> select * from analogi;
+----+---------------------+--------+
| id | whattime            | value  |
+----+---------------------+--------+
|  1 | 2023-09-11 10:04:31 |  11.93 |
|  2 | 2023-09-11 10:04:31 |  3.032 |
|  3 | 2023-09-11 10:04:31 | 11.856 |
|  4 | 2023-09-11 10:04:31 |  0.054 |
|  5 | 2023-09-11 10:04:43 | 11.921 |
|  6 | 2023-09-11 10:04:43 |  0.026 |
|  7 | 2023-09-11 10:04:43 | 11.939 |
|  8 | 2023-09-11 10:04:43 |  0.035 |
|  9 | 2023-09-11 10:04:45 | 11.939 |
| 10 | 2023-09-11 10:04:45 |  1.059 |
| 11 | 2023-09-11 10:04:45 |  0.026 |
+----+---------------------+--------+
11 rows in set (0.00 sec)

```
The websocket is implemented in an infinite for loop to fetch all incoming changes. It listens indefinitely until a signal interrupt is provided by the user, after which it cleanly exits. The expected return result is in the following format:
```
{
    "AinName":"AIN_A",
    "PreviousValue":0,
    "NewValue":11.939
}

```
It returns the name of the analog input, its previous value and the new value of the input. To fetch this data, the program firstly has to create a `serverUrl` variable from the `url` object to specify the path to listen to.
```
serverUrl := url.URL{
		Scheme: "ws",
		Host:   "192.168.0.100:31768",
		Path:   "/ws/tdce/analog-inputs/value",
	}

```
The scheme is set to `ws` as websocket, the host is `192.168.0.100:31768` and the path is `/ws/tdce/analog-inputs/value/`. This is the equivalent of the websocket's address: `ws://192.168.0.100:31768/ws/tdce/analog-inputs/value` . The connection is then set up using the following lines of code:
```
conn, _, err := websocket.DefaultDialer.Dial(serverUrl.String(), nil)
	if err != nil {
		log.Fatal("Error connecting to WebSocket: ", err)
	}
defer conn.Close()

```
The URL specified previously is dialed by a default websocket dialer. An internal go function is created in which an infinite for loop is nestled. It reads messages indefinitely and saves each message as an `AnalogValueChange` struct type.
```
type AnalogValueChange struct {
	AinName       string  `json:"AinName"`
	PreviousValue float64 `json:"PreviousValue"`
	NewValue      float64 `json:"NewValue"`
}

```
```
go func() {
	for {
		_, message, err := conn.ReadMessage()
		if err != nil {
			log.Println("Error reading message: ", err)
			return
		}
		var avchange AnalogValueChange
		errM := json.Unmarshal(message, &avchange)
		if errM != nil {
			fmt.Println("Error decoding JSON: ", errM)
			continue
		}
		fmt.Printf("Received AnalogValueChange: %+v\n", avchange)
		addToDb(avchange.NewValue)
	}
}()

```
It then maps the JSON message to the defined struct type and prints out the fetched data before adding the object to the database. The following lines of code demonstrate how the program writes the values into the database:
```
func addToDb(value float64) {
	db, err := connect()
	if err != nil {
		fmt.Println(err)
		return
	}
	defer db.Close()

	_, err = db.Exec("INSERT INTO analogi (value, whattime) VALUES (?, CURRENT_TIMESTAMP())", value)
	fmt.Println("\n1 record inserted.")
}

```
The program first connects to the database by opening a `mysql` connection using the following connection string: `root:TDC_arch2023@tcp(192.168.0.100:3306)/analog_base`. By deferring `db.Close()`, the database connection is closed once all operations with it are done. The `db.Exec` method is used to insert the values and timestamps of the changed objects into the database. This is done by creating an `INSERT` SQL statement which specifies the columns that will be affected and providing a `value` variable to replace the `?` in the statement. The `value` will be inserted into the `value` column in the table while the `CURRENT_TIMESTAMP()` will fetch the current timestamp of the TDC-E device and insert it into the `whattime` column of the table. The `id` of the row is set to be `AUTO_INCREMENT` and thus this value will be automatically generated by incrementing each new object ID by one.

The process is then repeated until user interruption, executed by e.g. `CTRL + C`.

### 2.3. Fetching AIN Data from Websocket (Node-RED)
A small Node-RED application is created to listen to the specified websocket, printing the response object in the *Debug* panel. It consists of three nodes:

* a `websocket` node
* a `json` node
* a `debug` node

The websocket node is configured to listen on `ws://192.168.0.100:31768/ws/tdce/analog-inputs/value`. When an *AIN* value changes, it returns a JSON object in the previously specified format. The `json` node turns the response into an object, and the `debug` node catches the object and makes it readable in the *Debug* panel. The following can be seen after generating a change.