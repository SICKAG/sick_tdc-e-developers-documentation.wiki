Welcome to the TDC-E Network Configuration section! Here, the process of connecting your TDC-E to the network and similar services is described. See the list of described configurations below:

* [Ethernet](#1-ethernet-config)
* [WiFi](#2-wifi-config)
* [Modem](#3-modem-config)
* [GPS](#4-gps-config)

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

The TDC-E device provides a WLAN interface for networks. In this section of the documentation, the process of connecting your device to a wireless LAN will be described. First, the setup of the physical environment will be discussed. Afterwards, an example of connecting the TDC-E device to a WLAN via WiFi will described. Lastly, REST API commands for working with the WLAN interface will be provided.

## 1.1. Physical Environment Setup
In this section, the setup of the physical environment that is needed for data receiving and transmission over WiFi is described.

To be able to connect to WiFi, a WLAN antenna is needed. The WLAN antenna is labeled with a `1` on the picture below. The WLAN isn't mounted at the factory and must be screwed on by **turning it clockwise** before commissioning the devices.

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/132e8bbb-82e7-411c-976f-9dd676def33c)

After attaching the antenna, you can proceed to the network configuration.

## 1.2. WLAN Network Configuration
In this section, setting up the wireless network interface on the TDC-E is described. To set up your TDC-E to connect to a specific WLAN, go to SICK's *[Device Manager](http://192.168.0.100/l4m/system)* and find the *Network* card from the drop-down menu on the left side of the screen. Here, go to the **WLAN** menu. The following screen should be visible:In this section, setting up the wireless network interface on the TDC-E is described. To set up your TDC-E to connect to a specific WLAN, go to SICK's [Device Manager](http://192.168.0.100/l4m/system) and find the Network card from the drop-down menu on the left side of the screen. Here, go to the WLAN menu. The following screen should be visible:

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/287299d4-82be-443e-a51f-8c1093877eef)

The *Operating Mode* of the interface can be configured to *client* or *Access Point*. To set up the interface, select your operating mode and set the **Status** to **Enabled**.

### 1.2.1. Client Configuration
Set the **Periodic Scan** interval in the **Client area** and **Enable** it. The TDC-E device will now scan the area for wireless networks every X seconds, depending on the provided number. Your screen should now look like this:

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/10fa038c-e74f-4593-a0f2-4762e1b0d373)

The SSID, Quality of the connection, Encryption method, Connection status, Auto reconnection and Edit fields for each available wireless network is listed.

To connect to a network, select it on the left, then click **Connect**. The site will now ask you for a **Security key***.* Insert the security key and select **Connect**. The connection is now established.

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/95db0fd3-c413-4855-81ea-fa3f786404f7)

***NOTE:*** *If the connection is interrupted during operation, the TDC-E automatically attempts to **reconnect** via the **Auto reconnect** option. When the device is restarted, the WLAN will be connected automatically using the last SSID if there is no Ethernet connection available.*

### 1.2.2. Access Point Configuration

To set up the *Access Point* area, configure the WLAN access point via **SSID**, the **network key** and the **channel number**.

***NOTE:*** *The access point can be configured via the **Segments** tab.*

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/beaf1c51-458b-42f4-9b20-282802e542c5)

## 1.3. REST API

In this section, a list of REST APIs for working with the WLAN interface is provided.

### 1.3.1. Queries

```
GET/networking/{wlan}
GET/networking/wlan
GET/networking/wlan/{wlan}
GET/networking/wlan/{wlan}/details
GET/networking/wlan/{wlan}/statistics
GET/networking/wlan/{wlan}/scans
GET/networking/wlan/{wlan}/networks/{ssid}
```

### 1.3.2. Settings

```
PUT/networking/wlan/{wlan}/networks
{
  "state": "connected",
  "ssid": "string",
  "username": "string",
  "passphrase": "string",
  "reconnect": true
}
```

```
POST/networking/wlan/{wlan}/networks
{
  "state": "connected",
  "ssid": "string",
  "username": "string",
  "passphrase": "string",
  "reconnect": true
}
```

```
PUT/networking/wlan/{wlan}
{
  "name": "string",
  "segment": "string",
  "segmentType": "wan",
  "enabled": true,
  "state": "connected",
  "ap": {
    "enabled": true,
    "hidden": true,
    "restricted": true,
    "channel": 0,
    "encryption": "string",
    "passphrase": "string",
    "ssid": "string"
  }
}
```

```
PUT/networking/wlan/{wlan}/scans
{
  "active": true,
  "interval": 0,
  "duration": 0
}
```

```
PUT/networking/wlan/{wlan}/networks/{ssid}
{
  "ssid": "string",
  "username": "string",
  "passphrase": "string",
  "reconnect": true
}
```

# 3. Modem Config


# 4. GPS Service Config 



