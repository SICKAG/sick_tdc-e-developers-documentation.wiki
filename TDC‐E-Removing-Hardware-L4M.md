This section of the documentation discusses the removal of the Hardware Interface Container of the TDC-E device. Standardly, the Interface Container can be found on [this website](http://192.168.0.100:56000/).

For code snippets without the hardware interface, refer to this part of the [Development Documentation](https://github.com/SICKAG/sick_tdc-e-developers-documentation/wiki/%5BNo-HW-Interface%5D-Development-Documentation). 

To remove the Hardware Interface Container, go to [Portainer](http://192.168.0.100:9000/). From the drop down menu, select _Containers_. There should be a list of available containers that are running on the TDC-E. See the image below as an example.

![Capture1](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/e783fa10-30f4-42e2-9eb3-e161bc4c4b70)

This TDC-E device currently has four containers running. Note the two containers labeled `hwinterface-ui` and `hwinterface-service`. These containers contain the UI and the services of the Hardware Interface running in the background. To remove them, simply check the boxes on their left, then select the _Remove_ button to remove them completely. You will once again be prompted whether you would really like to remove the containers in question. See the image below as a guide.

![Capture3](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/e1258973-c9b9-4b06-91a7-f882bf2767ea)

After confirming your choice, the Portainer will no longer house the selected containers.

![Capture2](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/d8b71718-e6b0-400c-b5b9-9be5110cd341)

You've thus removed the containers, and the [Hardware Interface](http://192.168.0.100:56000/) will no longer be available, even after the device's reboot.

