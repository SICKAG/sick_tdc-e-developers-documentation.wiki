This part of the documentation focuses on explaining how to get started working with specific technologies, applications and programming languages. Particularly, the section focuses on how to set up a docker-compose and Dockerfile for working with applications and setting up environments, such as database management systems, meant to run on the TDC-E.

Any application that is run on the TDC-E needs to be ported to the TDC-E. 

There are two **prerequisites** to setting up any kind of environment on the TDC-E. Those are the following:
* The TDC needs a network connection
* Docker Hub needs to be available

The page discusses the following topics:
* [Setting up Node-RED](#1-setting-up-node-red)
* Setting up Python Application Environment
* Setting up C# Application Environment
* [Setting up Go Application Environment](#4-setting-up-go-application-environment)
* Setting up a MySQL Database


# 1. Setting up Node-RED

## 1.1. Installation Guide

To install Node-RED on your device, go to [SICK WebDash](http://192.168.0.100/), and select Portainer from the four available options. The image below depicts how your current workspace should look like.To install Node-RED on your device, go to [SICK WebDash](http://192.168.0.100/), and select Portainer from the four available options. The image below depicts how your current workspace should look like.

![portainer](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/ecd1f3e7-b8a6-4519-93c8-c2c2351c3576)

Copy the lines of code located below and proceed to the next step. This stack is actually a docker compose file written in yaml notation. For additional information about the file, view the _Stack Breakdown_ section. This is a **docker-compose.yml** file that is used to bind an image to a container on the TDC-E.

```plaintext
version: "2"
services:
  node-red:
    image: nodered/node-red
    user: root
    environment:
      - TZ=Europe/Zagreb
    ports:
      - "1880:1880"
    volumes:
      - node-red-data:/data
      - /dev:/dev
      - /mnt/data:/mnt/data
      - /sys/class/gpio:/sys/class/gpio
    privileged: true
    restart: always
 
volumes:
  node-red-data:
```

To add a new stack to the Portainer, select primary and pick the **Stacks** option. Then select **Add Stack**. Here you can write your stack in the Web Editor, upload it from your computer or use a git repository to form the docker-compose file. Paste the copied code into the Web Editor.

Additionally, you can add environmental variables and enable access control to restrict the management of this resource to administrators or to a set of users and/or teams. In the example below, the name of the stack is set to node-red and the code has been pasted into the editor.

![stack-upload](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/f1dc9da9-e7a2-4ab1-89e8-b34529b3b1d9)

Once set up, select **Deploy the stack** to start the upload process. This may take a few minutes. Once the upload is completed, you can click on your stack to view or edit options.

To start Node-RED, go to [http://192.168.0.100:1880/](http://192.168.0.100:1880/). Node-RED should now be available on your device.


## 1.2. Stack Breakdown

In this section, a detailed breakdown of the most important parts of the docker compose file is given.

```plaintext
 volumes:
  node-red-data:
```

In the _volumes_ section, we are defining a new volume called "node-red-data". This volume has a concrete file system path on the host (TDC-E OS). Usually, this path is located under `/mnt/data/docker/volumes`.

This volume is then referenced in services section and will be explained in more detail in the following paragraphs.

```plaintext
services:
  node-red:
    image: nodered/node-red
    user: root
    environment:
      - TZ=Europe/Zagreb
    ports:
      - "1880:1880"
    volumes:
      - node-red-data:/data
      - /dev:/dev
      - /mnt/data:/mnt/data
      - /sys/class/gpio:/sys/class/gpio
    privileged: true
    restart: always
```

The _services_ section lists containers to be run once the stack is deployed. In our case, we are deploying one container called `node-red`.

This container has a base image that will be downloaded from Docker Hub when the stack is deployed. The image is identified by the image name `nodered/node-red`. the user to create the container is going to be `root`. The most important sections are ports and volumes.

In the ports section, we define that the internal (container) port 1880 is going to be accessible on the host (TDC-E) with the same port number.

Under volumes, we are linking the host file system with the guest file system. The host being the TDC-E, and the guest being the node-red container that we will create. The first line `node-red-data` is referencing the volume we created in the volumes section described above. This is then mapped to the `/data` location inside of the container.

Other lines such as `- /dev:/dev` serve the same purpose. They link `/dev` from host to `/dev` within the container. This means that everything that is available under `/dev` on the host will be available to our node-red container for internal use. This `/dev` is a good example because under that location, the TDC-E has serial devices.

