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
Three simple separate Python programs are created. The first program is used for continuously fetching the DIO value via websocket, checking whether the sensor has detected something and setting the LED on as a response. The second program is used to set the DIO state to 1 or 0, or to set the LED on or off. Then, a program for directly setting the DIO state is provided.

#### 1.1. Fetching DIO State from API 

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
    password = "servicelevel"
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

#### 1.2. Setting DIO State with API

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

## 2. Analog Inputs
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/restapi-websocket/go/worksp)

In this section, code written in the Go programming language for working with analog inputs is provided. An example in Node-RED is also provided. Fetching AIN data from a REST API, fetching from a websocket that returns new and previous values of AINs, and writing fetched data a database will be discussed.
The program shown here is written in Go fetches data from a REST API and websocket in two separate goroutines and then writes some of the data fetched from the websocket into a analog_base database.

The database's structure, called **analog_base** with the data table **analogi**, is the following:

* `id (integer)` - the identification number of the signal
* `whattime (timestamp)` - the timestamp of the object saving
* `value (float)` - the value of the analog input

### 2.1. Fetching AIN Data from REST API 
