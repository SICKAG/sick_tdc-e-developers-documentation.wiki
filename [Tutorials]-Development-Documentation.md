This section describes how to start the tutorial applications step by step. The following tutorials are made:

* Python Application Tutorial(#1-python-application-tutorial)
* C# Application Tutorial(#2-c-application-tutorial)
* Go Application Tutorial(#3-go-application-tutorial)

# 1. Python Application Tutorial

# 2. C# Application Tutorial

# 3. Go Application Tutorial 

[Link to Application Files](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/main/tutorials/go-direct-command)

The LED DIO application is a simple application that can read and writes sensor status via TDC-E which runs on ARM 32 v7. To do so, it does not use web sockets nor https, but a direct interface. The program randomly chooses whether to set the specified LED output on or off in an infinite loop.

This application is implemented relatively simply. It starts an infinite for loop which executes a function to change the LED value, then sleeps for 5 seconds before once again setting the LED to a different value.

The function is implemented so that it randomly chooses whether to start or stop the glow of the LED, then executes a shell command used to turn the LED on or off. If the value is 0, the LED is off. Otherwise, the LED is on. 

It is also important to note the **GPIO** of the LED, since each digital **input** and digital **output** has a **different values** for their GPIO. The GPIO used for the program is **496**, mapped to the **A connector**, and it is a digital output. If another configuration is needed, make sure to use the correct mapping.

The command is executed with the following _Golang_ code:

out, err := exec.Command("sh", "-c", cmd).Output()

This code executes a shell command using the `os/exec` Go package. The `cmd` parameter is the parameter for changing the LED state. The LED is set to ON using the following command:

```go
echo 1 > /sys/class/gpio/gpio496/value
```

This sets the value in the path `/sys/class/gpio/gpio496/value` to `1`, turning the LED on. To turn it off, the following command is used:

```go
echo 0 > /sys/class/gpio/gpio496/value
```


