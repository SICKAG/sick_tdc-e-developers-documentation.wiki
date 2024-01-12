Welcome to the TDC-E Network Configuration section! Here, the process of connecting your TDC-E to the network and similar services is described. See the list of described configurations below:

* [Digital Input Output (DIO)](#1-digital-input-output)
* [Analog Input (AIN)](#2-analog-input)
* [Accelerometer / Magnetometer](#3-accelerometer-and-magnetometer)
* [CAN](#4-can)
* [GPS](#5-gps)
* [Bluetooth](#6-bluetooth)
* [RS 232](#7-rs-232)
* [RS 4xx](#8-rs-4xx)
* [1Wire](#9-1wire)

# 1. Digital Input Output
This section describes the setup of the environment in which DIOs can be tested, checked and used. The setup for digital inputs and outputs usage will be discussed.
To set up a DIO, go to SICK's [Interface Manager](http://192.168.0.100:56000/) and login with provided credentials.

This enables TDC-E component editing. The components that can be edited can be found on the right panel of the screen. Select DIO from the panel. This will open a window on which all the available DIOs are listed. Choose a DIO that isn't used by another service and change its direction to Output, then set the value to 1. Then choose another DIO which must be set to Input. Connect your wanted devices with the corresponding wires on the TDC-E device by checking the PWR+AIN/DIO cable diagram.
An alternate method of setting the DIO devices is using internal Linux commands. To set a device as an output, type:

```
echo out > /sys/class/gpio/gpio496/direction
```

The X part is the GPIO pin corresponding to a digital input and/or output. Consult the How to use Digital-I/O blocks manual for finding the correct gpio for your use case. To set a gpio's mode to input, use the following line:

```
echo in > /sys/class/gpio/gpio36/direction
```


# 2. Analog Input



# 3. Accelerometer and Magnetometer



# 4. CAN



# 5. GPS



# 6. Bluetooth 



# 7. RS 232



# 8. RS 4xx


# 9. 1Wire