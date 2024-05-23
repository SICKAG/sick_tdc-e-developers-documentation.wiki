In this section, L4M configuration and connections will be discussed. Firstly, the process of connecting to your TDC-E device via `ssh` in the terminal and PuTTY are discussed. Secondly, the removal process of the Hardware Interface Container is shown and described.

# 1. Connecting to your Device

In this section, the connection to the TDC-E device for L4M version 2023.3. is discussed. The section is divided into two subsections. The first describes key generation for the TDC-E device, which is a necessary step for any kind of connection. The second subsection deals with the connection process to the TDC-E device, demonstrated with the `ssh` terminal command and Putty. 

## 1.1. Generating SSH Key

Generating a SSH key is a crucial step upon installing L4M, as access is not possible without it. To generate this key, go to the Security tab on the left side of the screen and select the SSH subtab on the [Device Manager](http://192.168.0.100/l4m/security/ssh). 

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/f3a60fbd-518f-4f37-8198-ede11e930356)

The status should be _Enabled_. To generate a key, press the _Generate_ button. This service generates a **private** SSH key to ensure maximum security of your device. Note that the key is private, and should be stored somewhere safe, and never be shared. This key will then be used to access your TDC-E device.

_**NOTE:** You can regenerate your SSH key anytime, but keep in mind it that this implies updating all the services that used this key, as the previous SSH key will no longer be useable._

## 1.2. Using SSH Key to Connect

The private SSH key is now used for connection to your TDC-E device. First, the `ssh` terminal command will be used to connect to the TDC-E device. Next up, we will use Putty to demonstrate the connection process.

### 1.2.1. Connecting to the TDC-E via terminal

Open the terminal. To connect to your TDC-E device, type the following command:

```
ssh -i [PATH-TO-GENERATED-KEY] root@192.168.0.100
```

Replace the `[PATH-TO-GENERATED-KEY]` with the path to the stored SSH key, as the `-i` flag specifies the file from which the key for authentication is read. For example, if you named your key `tdce.key`, and you opened the terminal in the same directory as this key, type `ssh -i tdce.key root@192.168.0.100`. You will automatically be logged in.

### 1.2.2. Connecting to the TDC-E via PuTTY

For the connection process using PuTTY, two applications are used:

* PuTTY
* PuTTYgen

PuTTYgen is used to generate a PuTTY key, which is of a different format than the SSH key generated on the _Device Manager_. Open PuTTYgen. Select the _Conversions_ tab, then select _Import Key_. Find the generated key. Make sure to set the following parameters:

* public key from file (set automatically)
* key fingerprint from file (set automatically)
* key comment
* type of key to generate: `EdDSA`
* curve to use for generating this key: `Ed25519 (255 bits)`

You can also set up a key passphrase.

Your screen should look like this:

![Capture](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/9aa5d76a-88b8-4109-8e63-8f8c5a74fe52)

Now, select the option _Save private key_. Exit the program.

Open PuTTY, and create a session, specifying the **host name**, **port** and connection type to connect to. In the _Category_ section on the left, find and expand the _Connection_ tab, then expand _SSH_ and expand the _Auth_ tab. You can now see a field which requires a `Private key file for authentication`. 

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/3452ead7-f48f-4d55-aff3-9314784c6cea)

Browse for the PuTTY key (saved with the `.ppk` extension). Go back to the _Session_ tab so as to save your session. Load the session and type in `root` when prompted for a password. You are now connected to the TDC-E's terminal.

![image](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/d8ac43a2-956d-406f-b7ec-366fe3f1ad77)

# 2. Removing the Hardware Interface Container

This section of the documentation discusses the removal of the Hardware Interface Container of the TDC-E device. Standardly, the Interface Container can be found on [this website](http://192.168.0.100:56000/).

For code snippets without the hardware interface, refer to this part of the [Development Documentation](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/%5BNo-HW-Interface%5D-Development-Documentation). 

To remove the Hardware Interface Container, go to [Portainer](http://192.168.0.100:9000/). From the drop down menu, select _Containers_. There should be a list of available containers that are running on the TDC-E. See the image below as an example.

![Capture1](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/e783fa10-30f4-42e2-9eb3-e161bc4c4b70)

This TDC-E device currently has four containers running. Note the two containers labeled `hwinterface-ui` and `hwinterface-service`. These containers contain the UI and the services of the Hardware Interface running in the background. To remove them, simply check the boxes on their left, then select the _Remove_ button to remove them completely. You will once again be prompted whether you would really like to remove the containers in question. See the image below as a guide.

![Capture3](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/e1258973-c9b9-4b06-91a7-f882bf2767ea)

After confirming your choice, the Portainer will no longer house the selected containers.

![Capture2](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/d8b71718-e6b0-400c-b5b9-9be5110cd341)

You've thus removed the containers, and the [Hardware Interface](http://192.168.0.100:56000/) will no longer be available, even after the device's reboot.

