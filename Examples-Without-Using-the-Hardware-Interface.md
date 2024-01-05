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
[Python Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/blob/getting_started/examples/digital-input-output/direct/go-direct-py/direct.py)

[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/digital-input-output/direct/go-direct-command)

This part of the documentation touches on direct access to DIO values in Python and Go. The examples shown below indefinitely switch the light from the DIO LED on and off using the following Linux terminal commands, where The `X` part is the **GPIO** pin corresponding to a digital input and/or output. 

```plaintext
echo 1 > /sys/class/gpio/gpioX/value
```

```plaintext
echo 0 > /sys/class/gpio/gpioX/value
```

The first command sets the DIO value to 1, effectively turning on the LED. The latter command turns the DIO off as it sets the value to 0.

### 1.1. Direct Access to DIO (Python)

The following application is created to read and set the value state of the **GPIO** and is used to execute a _Linux_ TDC-E command directly on the device. It is a program that runs indefinitely and selects one of the commands specified in the `commands` array.

```python
commands = ["echo 1 > /sys/class/gpio/gpio496/value", "echo 0 > /sys/class/gpio/gpio496/value"]

while True:
    # executes a random command from the list
    execute(random.choice(commands))
    time.sleep(5)
```

It turns the DIO `ON` or `OFF` each 5 seconds. Every time the command is executed, the _Linux_ file is changed. The command is executed using the following logic:

```python
def execute(cmd):
    try:
        output = subprocess.check_output(["sh", "-c", cmd], stderr=subprocess.STDOUT, universal_newlines=True)
        print(output)
    except subprocess.CalledProcessError as e:
        print(e.output)
```

The `execute()` function takes a command specified in the script and uses the `subprocess` module to check the output of the command that is executed, then prints the output of the console. In case of an error, it prints the error.

**_NOTE:_** _The file structure of the TDC-E specifies specific paths for individual **gpios**. It's important to note that the GPIO pin 496 is specifically made for the pin labeled A. Pins with different labels will have different address and can be read from the **PWR+AIN/DIO cable** diagram or the **How to use Digital-I/O blocks** manual._

Other commands can be given to the `execute()` function. For example, reading the **gpio** value of pin **A** would require the following command:

```python
cat /sys/class/gpio/gpio496/value
```

### 1.2. Direct Access to DIO (Go)

The following application is created to read and set the value state of the **GPIO** and is used to execute a _Linux_ TDC-E command directly on the device. It is a program that runs indefinitely and selects one of the commands specified in the `commands` slice.

The program runs in an indefinite for loop, executing a random command from the `commands` slice, then sleeps for 5 seconds so the difference in DIO states can be seen clearly. The following code demonstrates how to fetch a random command from the commands slice, sending it to the `execute` function.

```go
// ON, OFF; LED is on A (496)
var commands = [2]string{"echo 1 > /sys/class/gpio/gpio496/value", "echo 0 > /sys/class/gpio/gpio496/value"}

func main() {
	// infinite loop
	for {
		// executes a random command from the slice
		// go versions before 1.20 have to use rand.Seed(time.Now().Unix())
		execute(commands[rand.Intn(len(commands))])

		time.Sleep(5 * time.Second)
	}
}
```

It's important to note that the GPIO pin 496 is specifically made for the pin labeled A. Pins with different labels will have different address and can be read from the **PWR+AIN/DIO cable** diagram or the **How to use Digital-I/O blocks** manual. 

## 2. Analog Inputs
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/analog-input/direct/go/worksp)

This part of the documentation describes directly accessing current AIN values in raw and scaled format in both voltage and current mode. 

The program functions as follows: it executes three consecutive commands, then calculates the value of the voltage and prints out the result infinitely, writing the new value of the current voltage into the terminal each second.

The following commands are used to access needed parameters:

* `cat /sys/bus/iio/devices/iio:device1/in_voltage5_raw`
* `cat /sys/bus/iio/devices/iio:device1/in_voltage5_scale`

The first command reads the current raw value of the voltage.

The path to the values change depending on the _AIN_ used as the _Output_. For `AIN_F` used in the program, the value can be found in `voltage5`. This means that the raw voltage will be found at `in_voltage5_raw`, the offset at `in_voltage5_offset`, the scale at `in_voltage5_scale` and so on. The format of the files is `in_voltageN_X`, where `N` is in range `from 0 to 7`. Below is a table of _AINs_ and their corresponding number.

AIN | Corresponding Number
-- | --
AIN_A | 0
AIN_B | 1
AIN_C | 2
AIN_D | 3
AIN_E | 4
AIN_F | 5
INT_5V | 6
VIN | 7

Those commands are all executed by the following function:

```go
func execute(cmd string) float64 {
	out, err := exec.Command("sh", "-c", cmd).Output()
	if err != nil {
		fmt.Printf("%s", err)
		return 0
	}
	output := string(out)

	/* spaces removed */
	output = strings.TrimSpace(output)

	outputFloat, err := strconv.ParseFloat(output, 32)
	if err != nil {
		fmt.Println("Problem parsing: ", err)
	}
	return outputFloat
}
```

This function executes a `shell` command, fetches the output into the `out` variable and removes any unnecessary spaces before parsing the value and returning it, providing additional checks of whether an error has occurred. The value of the current or voltage is then calculated from raw value. Whether current or voltage is to be measured is set in a `mode` variable. Accounting for voltage divisor is set to **true** in the `account` variable which can also be changed according to measurement needs.

The following code shows the initial setup of the calculation.

```go
command := "cat /sys/bus/iio/devices/iio:device1/in_voltage5_raw"
raw := execute(command)
command2 := "cat /sys/bus/iio/devices/iio:device1/in_voltage5_scale"
scale := execute(command2)
		
avg_clean := raw * scale
err := 0.0059*avg_clean - 0.013
avg_comp := avg_clean + err
```

Firstly, the commands are run. The `avg_clean` variable is set to show the clean value of the voltage or current and is calculated by multiplying raw values with the set scale. If the scale needs to be changed, the following _Linux_ command can be used to perform the task:

```go
echo 0.002500 > in_voltage6_scale
```

The error is calculated by multiplying the clean average with 0.0059, then substracting 0.013. `avg_comp` is `avg_clean` with the added error. The following code calculates the reminder of the value:

```go
switch mode {
case "voltage":
	if account {
		if avg_comp < 0 {
			vg_comp = 0
		}
		avg_comp = (avg_comp * 27.5) / 7.5
	}
	if !account {
		avg_comp = avg_clean
	}
	fmt.Printf("Current voltage: %f\n", avg_comp)
	break

case "current":
	if account {
		if avg_comp < 0 {
			avg_comp = 0
		}
		avg_comp = (avg_comp * 27.5) / 7.5
		avg_comp = avg_comp * 1000 / 100.2
	}
	if !account {
		avg_comp = avg_clean
	}
	fmt.Printf("Current voltage: %f\n", avg_comp)
	break
}
```

This code snippet shows how the value is calculated depending on the mode that is used. In the case of using `voltage` mode, and if accounting for voltage divisor, the final value is calculated by being multiplied with 27.5, then divided by 7.5 if the value is larger or equal to zero. In the case of the average being smaller than 0, the value is displayed as a 0.

If the voltage divisor is not to be accounted for, the final value is set to the clean value; `scale` multiplied by the raw `value`.

The current is calculated similarly, but an additional operation is performed. The `avg_comp` is multiplied by another 1000 and divided by 100.2 in the case of accounting for the voltage divisor. The `SICK Distance Sensor DT50-P2113` is a sensor that measures distance from **4 mA to 20mA** and uses **current** to show its values, which means it will use this form of calculation.

**_NOTE:_** _Make sure to change the value of the `mode` and `account` variables to set whether the measurement mode is voltage or current, and whether to take the voltage divisor into account depending on the device you are connecting to the TDC-E analog input to get the correct values._

## 3. CAN
[Go Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/can/raw-can/direct/go-direct-command)

The Go application example that has been chosen to represent direct access to CAN values is using the RAW CAN protocol as the logic is simpler and doesn't vary much, no matter the device.

To directly access the data when not listening on a websocket, the internal command `candump` can be used. For this, a small _Go_ application is built, containing only one function for executing data and the main function that specifies the command to be run.

```go
func execute(cmd string) {
	out, err := exec.Command("sh", "-c", cmd).Output()
	if err != nil {
		fmt.Printf("%s", err)
	}
	output := string(out[:])
	fmt.Println(output)
}

func main() {
	execute("candump | head -n 11")
}
```

So as to show the data in the terminal, the program fetches the first ten messages from the bus alongside the header as the first row of the result, specified by `candump | head -n 11`. This command is sent to the `execute` function, and `exec.Command` from the `os/exec` package is used to run the command on the system. It's also important to note that this program will work only from an environment where the CAN is connected and where the command is available. The value of the first ten packages to come is then printed to the terminal.

The command line can also be changed to specify which CAN is used. If using `can0`, the command can be replaced with `candump can0`. If using `can1`, it can be replaced with `candump can1`.

## 4. GPS

[Node-RED Application Example](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/gps/raw_data)

This GPS application uses both websockets and direct access to work with GPS data. In this section, the entire application will be shown and described to show a good example of what a GPS application in Node-RED can do, but in the [examples](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples) folder, there are two files which you can go through. The first one, called `flows (40).json` is the application in its entirety, while the second one, `gps-raw-focus.json`, is used to show the focus on the raw GPS fetching, as this is the part that implements direct TDC data access.

The application provides the ability to check raw data messages as they are received to check additional parameters of the geolocation data and display simplified objects on the map.

The raw format of the incoming NMEA messages feature these headers:

* GNRMC
* GNGSA
* GPGSV
* GLGSV
* GNVTG
* GNTXT

To receive the objects, an _exec_ function is used.

It starts the service for fetching the current geolocation and searches the fetched string by selecting the current message. The output is generated while the command is running (_spawn mode_). For added logging, the exit code and potential error messages _debug_ nodes are added to the _exec_ node.

When the message reaches `[CR][LF]`, which indicates the end of a NMEA message, the string is joined and split by `\r\n` and the output is cleaned. Raw output can be viewed with the debug node. The raw output is sent to a web socket which is set to listen on [ws://192.168.0.100:1880/ws/gps](ws://192.168.0.100:1880/ws/gps). Data is sent continuously by checking the _Inject once after X seconds_ option on the _inject_ node.

Below is an image of the output of the RAW format of the incoming NMEA messages. For the view, _Google Chrome's_ [Web Socket Test Client](https://chrome.google.com/webstore/detail/websocket-test-client/fgponpodhbmadfljofbimhhlengambbn?hl=de) was used.

The application provides the ability to check raw data messages as they are received to check additional parameters of the geolocation data and display simplified objects on the map. The raw format of the incoming NMEA messages feature these headers:

* GNRMC
* GNGSA
* GPGSV
* GLGSV
* GNVTG
* GNTXT

To receive the objects, an exec function is used. It starts the service for fetching the current geolocation and searches the fetched string by selecting the current message. The output is generated while the command is running (spawn mode). For added logging, the exit code and potential error messages debug nodes are added to the exec node.

To fetch the GPS data, the following command is used:

```javascript
cat /dev/ttymxc6
```

In short, this command reads everything that is on the location of `/dev/ttymxc6` on the TDC-E device, which happens to be the file into which GPS data is received and saved to.

When the message reaches [CR][LF], which indicates the end of a NMEA message, the string is joined and split by \r\n and the output is cleaned. Raw output can be viewed with the debug node. The raw output is sent to a web socket which is set to listen on ws://192.168.0.100:1880/ws/gps. Data is sent continuously by checking the Inject once after X seconds option on the inject node.

Below is an image of the output of the RAW format of the incoming NMEA messages. For the view, Google Chrome's [Web Socket Test Client](https://chrome.google.com/webstore/detail/websocket-test-client/fgponpodhbmadfljofbimhhlengambbn?hl=de) was used.

![rawformatex.PNG](uploads/81cc241b2c7ec876d31a845ac4ad9eb9/rawformatex.PNG)

The web socket can also request data. When an object is added, the program is configured to receive the message by listening on the same socket, generating an output in the _Debug_ tab.

Another feature of this program is reading specific data from different kinds of objects, turning them into JSON format and showing them on a map. All raw data can be extracted from the objects if the NMEA message format is known. As a sample, latitude and longitude was extracted from **GNGLL, GNRMC and GNGGA** NMEA messages. This is done in the _get-lat-long_ function.

This function splits the NMEA message by the ',' separator, creating an array of values whose length depends on the NMEA message type. The function then checks the first value in the array, which contains the message header, to check what kind of message the object is. JSON objects are created depending on the switch statement's cases.

As previously mentioned, the program currently created extract longitude and latitude information and stores that information in a JSON object. An internal function called _createObject_ handles this. It takes in needed parameters, converts latitude and longitude formats from degrees/minutes to decimal degrees, then returns the finished JSON object.

Raw latitude and longitude are stored in the following data format:

* latitude: **ddmm.mmmmmmm** (0-7 decimal places)
* longitude: **dddmm.mmmmmmm** (0-7 decimal places)

The function also sets a global latitude and longitude variable. The state of the variables can be checked by a three-node segment in the code under the comment _'check variable state'._ if the timestamp is injected into the _check-global-long-lat_ function, the current state of the longitude and latitude variables will be printed out in an array in the _Debug_ tab.

To expand the object information in the future, the switch statement and the _createObject_ function will need to be updated.

Lastly, the JSON object is reformatted to fit the worldmap's criteria, a name is set to the object, and the object is subsequently shown on the _Worldmap_ on [http://192.168.0.100:1880/rawworldmap](http://192.168.0.100:1880/rawworldmap).

It is important to note that the main program should not be run simultaneously with the raw data message view program, since the latter takes priority.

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
| AIN | Corresponding Number |
|-----|----------------------|
| AIN_A | 0 |
| AIN_B | 1 |
| AIN_C | 2 |
| AIN_D | 3 |
| AIN_E | 4 |
| AIN_F | 5 |
| INT_5V | 6 |
| VIN | 7 |

