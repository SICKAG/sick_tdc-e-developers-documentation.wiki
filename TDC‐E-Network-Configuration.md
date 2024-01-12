Welcome to the TDC-E Network Configuration section! Here, the process of connecting your TDC-E to the network and similar services is described. See the list of described configurations below:

* [Ethernet]()
* [WiFi]()
* [Modem]()
* [GPS Service]()

# 1. Ethernet Config
The TDC-E device provides a Local Area Network (LAN) interface for networks. In this section of the documentation, the process of connecting your device to a LAN will be described. First, the setup of the physical environment will be discussed. Afterwards, an example of connecting the TDC-E device to a LAN will described. Lastly, REST API commands for working with the WLAN interface will be provided.

## 1.1. Physical Environment Setup
In this section, the setup of the physical environment that is needed for data receiving and transmission over a *Local Area Network* is described.

To be able to connect to a LAN, an Ethernet cable has to be connected to the TDC-E device. See the picture below for more details.

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/1be0b58b-6853-40b6-9bbd-95fcbc32cb7c)

The TDC-E's front has four connection plugs on the front. *Eth* can be configured on points labeled `3` and `4`. Their parameters and intended usage is listed in the table below.

| Label | Ethernet | Usage | Factory IP Address |
| --- | --- | --- | --- |
| 3 | Eth0 | Connecting Ethernet-capable sensors <br> Connecting a configuration PC | 192.168.0.100 |
| 4 | Eth1 | Sending data via LAN | assigned by DHCP |

## 1.2. LAN Network Configuration
In this section, setting up the wireless network interface on the TDC-E is described. To set up your TDC-E to connect to a specific WLAN, go to SICK's *[Device Manager](http://192.168.0.100/l4m/system)* and find the *Network* card from the drop-down menu on the left side of the screen. Here, go to the **LAN** menu. The following screen should be visible:In this section, setting up the wireless network interface on the TDC-E is described. To set up your TDC-E to connect to a specific WLAN, go to SICK's [Device Manager](http://192.168.0.100/l4m/system) and find the Network card from the drop-down menu on the left side of the screen. Here, go to the LAN menu. The following screen should be visible:

![image (1)](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/7ae68464-6e91-4f2c-aa56-b6dd024f2f8c)

The LAN menu shows all available **interfaces**, their **segments**, their **enabled** and **connection** status and **activity** in bytes. To enable or disable a device, simply check the **Enabled** option and the device should respond accordingly.

***NOTE:*** *Ports can be configured under the Network tab in the Segments menu.*

## 1.3. REST API

In this section, a list of REST APIs for working with the LAN interface is provided.

### 1.3.1. Queries

```
GET/networking/lan
GET/networking/lan/{lan}
GET/networking/lan/{lan}/details
GET/networking/lan/{lan}/statistics
```

### 1.3.2. Settings

```
PUT/networking/lan/{lan}
{
  "segment": "string",
  "segmentType": "wan",
  "name": "string",
  "type": "bridge",
  "enabled": true,
  "state": "connected"
}
```

# 2. WiFi Config


# 3. Modem Config


# 4. GPS Service Config 



