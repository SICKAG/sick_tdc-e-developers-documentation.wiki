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

**_NOTE:_** _The file structure of the TDC-E specifies specific paths for individual **gpios**. Consult the manual linked above for working with your desired DIO._

Other commands can be given to the `execute()` function. For example, reading the **gpio** value of pin **A** would require the following command:

```python
cat /sys/class/gpio/gpio496/value
```

It's important to note that the GPIO pin 496 is specifically made for the pin labeled A. Pins with different labels will have different address and can be read from the **PWR+AIN/DIO cable** diagram or the **How to use Digital-I/O blocks** manual. 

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
