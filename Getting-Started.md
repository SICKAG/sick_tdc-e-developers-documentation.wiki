This part of the documentation focuses on explaining how to get started working with specific technologies, applications and programming languages. Particularly, the section focuses on how to set up a docker-compose and Dockerfile for working with applications and setting up environments, such as database management systems, meant to run on the TDC-E.

Any application that is run on the TDC-E needs to be ported to the TDC-E. 

The page discusses the following topics:
* [Setting up Node-RED](#1-setting-up-node-red)
* [Setting up Python Application Environment](#2-setting-up-python-application-environment)
* [Setting up C# Application Environment](#3-setting-up-c#-application-environment)
* [Setting up Go Application Environment](#4-setting-up-go-application-environment)
* [Setting up MySQL Environment](#5-setting-up-mysql-environment)

Setting up Node-RED is here an installation guide, while other topics focus on creating an environment for developed applications.

Creating Environments usually involves the following four steps:

**1. Creating an image**

**2. Building and Pushing the image to a registry**

**3. Pulling the image to the device**

**4. Providing a container for the image**


Step one involves creating an image, which is code that is executed in the Container. Whatever your local code needs to run, it will also need in the Docker image, which is a copy of that code and everything the code needs to run. After the image is created and built, the best practice is to push the image to a registry where it will be accessible for downloading or _pulling_. You can also create the image locally and not upload it anywhere if you prefer other methods of sharing.

For your TDC-E device to be able to run the code, it needs to have the created image in its storage. To do so, the third step, pulling the code, is executed. There are, of course, other methods of sharing your code with the device. As the final step, a container, which is an environment your Docker image can run in, has to be created. The container is given different parameters, such as which image to run, how to run it, with with privileges to run it, whether to repeat it, what storage resources to share with it etc.

After these four steps, your environment should be set up, and the application that you developed should be running smoothly.

Keep in mind that there are two **prerequisites** to setting up any kind of environment on the TDC-E. Those are the following:
* The TDC needs a network connection
* Docker Hub needs to be available

# 1. Setting up Node-RED

## 1.1. Installation Guide

To install Node-RED on your device, go to [SICK WebDash](http://192.168.0.100/), and select Portainer from the four available options. The image below depicts how your current workspace should look like.To install Node-RED on your device, go to [SICK WebDash](http://192.168.0.100/), and select Portainer from the four available options. The image below depicts how your current workspace should look like.

![portainer](https://github.com/SICKAG/sick_tdc-e-developers-documentation/assets/147154470/ecd1f3e7-b8a6-4519-93c8-c2c2351c3576)

Copy the lines of code located below and proceed to the next step. This stack is actually a docker compose file written in yaml notation. For additional information about the file, view the _Stack Breakdown_ section. This is a **docker-compose.yml** file that is used to bind an image to a container on the TDC-E. The image is `nodered/node-red`, and is pre-created.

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

Once set up, select **Deploy the stack** to start the upload process. This may take a few minutes. Once the upload is completed, you can click on your stack to view or edit options. With this option, we match the container with the corresponding image specified in it.

To start Node-RED, go to [http://192.168.0.100:1880/](http://192.168.0.100:1880/). Node-RED should now be available on your device.


## 1.2. File Breakdown

In this section, a detailed breakdown of the most important parts of the docker compose file is given.

```plaintext
 volumes:
  node-red-data:
```

In the _volumes_ section, we are defining a new volume called "node-red-data". This volume has a file system path on the host (TDC-E OS). Usually, this path is located under `/mnt/data/docker/volumes`.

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


# 2. Setting up Python Application Environment

To set up a Python application environment so that the created Go program can be safely deployed to the TDC-E, a Dockerfile and a .yml file need to be created before the image can be pulled to the TDC.

## 2.1. Creating Environment

To create an image from your developed application, we first need to create a Dockerfile. The Dockerfile will be used as an image that the TDC-E will be able to read, run and process once a container for it is developed. For now, let us focus on the image development. Create a file simply named Dockerfile, without an extension. Make sure **the Dockerfile is in the same folder as the application you want to turn into an image**, so that no problems arise during the process of creating the image.

For this example, the DIO code found [here](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/digital-input-output/http/python) will be used.

### 2.1.1. Creating an Image

Paste the following code into the file:

```
FROM arm32v7/debian AS build

# Run installs
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    apt-utils \
    nano \
    python3 \
    python3-pip \
    iproute2 \
    python3-dev \
    libssl-dev \
    pkg-config \
    build-essential

# pip install needed libraries with cert
RUN pip3 install requests --break-system-packages

# Create a directory for the app
WORKDIR /app

# Copy the necessary Python files
COPY readDIO.py ./
COPY toggleState.py ./

# Set the entry point command
CMD ["python3", "readDIO.py"]
```

**_NOTE:** If your organization uses certificates to access services like `pip`, provide that information inside the Dockerfile. An example is listed below._

```
# internal SICK certificate set
COPY *.crt /etc/ssl/certs/
RUN update-ca-certificates
```

### 2.1.2. Building and Pushing the Image

The file should now be built and pushed to a registry, so that it can be pulled from another device. The best way is writing a .bat file which will use the commands `build` and `push` to a certain address. You can also run the first two commands separately in a terminal, without the need of creating a .bat file.

```
docker build -t registry-name:1.0.0 .
docker push registry-name:1.0.0
timeout /t 30
```

Make sure the registries in `docker build` and `docker push` have the same name. Wait for a few moments for the image to build and then push the image to the specified registry. If an error occurs, it is most likely due to the environment setup in the Dockerfile or a service that can't be reached.

### 2.1.3. Pulling the Image

To provide an image to the Docker container, the image needs to be locally stored on the TDC-E. An easy way to pull the image is logging into the TDC-E, then writing the following line:

`docker pull registry-name:1.0.0`

Wait until the file is pulled, then proceed to the next step.

### 2.1.4. Providing a Container for the Image

To assign the created image to a container, a **docker-compose.yml file** is created. The structure of the file is as following:

```
version: "2"
services:
  dio-py:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    network_mode: "bridge"
    privileged: true
    restart: always
```

There are two ways to create and start the container. The first is via [Portainer](http://192.168.0.100:9000/#/containers), which follows the same format as setting up the Node-RED environment described [here](#1-setting-up-node-red), but using the docker-compose.yml file that is written in this section. 

The second way of creating and starting the container is by using the following line:

```
docker compose up [OPTIONS] [SERVICE...]
```

Run this command in the TDC-E's terminal in the same folder as your **docker-compose.yml** file. The container and, by extension, your application, should now start running.

## 2.2. File Breakdown

In this section, a detailed breakdown of the Dockerfile and docker-compose.yml for Go will be provided.

### 2.2.1. Dockerfile

The Dockerfile for the application looks the following:

```
FROM arm32v7/debian AS build

# Run installs
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    apt-utils \
    nano \
    python3 \
    python3-pip \
    iproute2 \
    python3-dev \
    libssl-dev \
    pkg-config \
    build-essential

# pip install needed libraries with cert
RUN pip3 install requests --break-system-packages

# Create a directory for the app
WORKDIR /app

# Copy the necessary Python files
COPY readDIO.py ./
COPY toggleState.py ./

# Set the entry point command
CMD ["python3", "readDIO.py"]
```

The image takes `arm32v7/debian` as the base build for the image. It then proceeds to install requirements for the applications. Here, a larger environment is created with added services, as Python images are easily extensible and provide a good working environment if something goes awry. After service installations, the needed pip libraries are installed (in this case, the only needed library is `requests`). 

A working directory with the name `/app` is created. Afterwards, the Python scripts `readDIO.py` and `toggleState.py` are copied into this folder so they may be used as the program runs. Lastly, the Dockerfile specifies that upon being bound to a container, it will start the command `python3` and start running `readDIO.py`.

### 2.2.2. Docker-compose.yml

The docker-compose.yml in question is the following:
```
version: "2"
services:
  dio-py:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    network_mode: "bridge"
    privileged: true
    restart: always
```

Firstly, the docker-compose.yml file specifies the **version** of the file, which is `2`. It's important to note that the [Portainer](http://192.168.0.100:9000/) service does not, at the moment, allow .yml versions beyond 2, which is why the latest version has not been specified.

The **service** that needs to be installed is `dio-py`. For it to run, an image needs to be specified. It takes the previously created `registry-name:1.0.0` **image**, then specifies a **volume** that will be attached to the container, as GPIO values need to be read. Thus, `/sys/class/gpio/` from the host machine is mapped to `/sys/class/gpio/` on the container. The **network_mode** is set to `bridge` which sets up a communication between the host and the container, isolated from the outside network. **Privileges** are elevated, and the container is specified to always **restart**, so the application works continuously. 


# 3. Setting up C# Application Environment

To set up a working environment to run C# programs in, a Dockerfile and a .yml file need to be created before the image can be pulled to the TDC.

## 2.1. Creating Environment

To create an image from your developed application, we first need to create a Dockerfile. The Dockerfile will be used as an image that the TDC-E will be able to read, run and process once a container for it is developed. For now, let us focus on the image development. Create a file simply named Dockerfile, without an extension. Make sure **the Dockerfile is in the same folder as the application you want to turn into an image**, so that no problems arise during the process of creating the image.

The following example does not offer the code for the application, but demonstrates how to create a C# environment to run on TDC-E.

### 2.1.1. Creating an Image

Paste the following code into the Dockerfile:

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0.9-alpine3.17-arm32v7 AS base
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /app

#copy everything
COPY . ./
RUN dotnet restore --use-current-runtime

RUN dotnet publish "webDioLed.csproj" -c Release -o /app
ENV ASPNETCORE_URLS=http://+:5239

#runtime image
FROM base
WORKDIR /app
COPY --from=build /app .

EXPOSE 5239
ENTRYPOINT ["dotnet", "webDioLed.dll"]
```


### 2.1.2. Building and Pushing the Image

The file should now be built and pushed to a registry, so that it can be pulled from another device. The best way is writing a .bat file which will use the commands `build` and `push` to a certain address. You can also run the first two commands separately in a terminal, without the need of creating a .bat file.

```
docker build -t registry-name:1.0.0 .
docker push registry-name:1.0.0
timeout /t 30
```

Make sure the registries in `docker build` and `docker push` have the same name. Wait for a few moments for the image to build and then push the image to the specified registry. If an error occurs, it is most likely due to the environment setup in the Dockerfile or a service that can't be reached.

### 2.1.3. Pulling the Image

To provide an image to the Docker container, the image needs to be locally stored on the TDC-E. An easy way to pull the image is logging into the TDC-E, then writing the following line:

`docker pull registry-name:1.0.0`

Wait until the file is pulled, then proceed to the next step.

### 2.1.4. Providing a Container for the Image

To assign the created image to a container, a **docker-compose.yml file** is created. The structure of the file is as following:

```
version: "2"
services:
  dio-led-csh-api:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    network_mode: "host"
    privileged: true
    restart: always
    ports:
      - "5239:5239"

```

There are two ways to create and start the container. The first is via [Portainer](http://192.168.0.100:9000/#/containers), which follows the same format as setting up the Node-RED environment described [here](#1-setting-up-node-red), but using the docker-compose.yml file that is written in this section. 

The second way of creating and starting the container is by using the following line:

```
docker compose up [OPTIONS] [SERVICE...]
```

Run this command in the TDC-E's terminal in the same folder as your **docker-compose.yml** file. The container and, by extension, your application, should now start running.

## 2.2. File Breakdown

In this section, a detailed breakdown of the Dockerfile and docker-compose.yml for Go will be provided.

### 2.2.1. Dockerfile

The Dockerfile for the application looks the following:

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0.9-alpine3.17-arm32v7 AS base
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /app

#copy everything
COPY . ./
RUN dotnet restore --use-current-runtime

RUN dotnet publish "webDioLed.csproj" -c Release -o /app
ENV ASPNETCORE_URLS=http://+:5239

#runtime image
FROM base
WORKDIR /app
COPY --from=build /app .

EXPOSE 5239
ENTRYPOINT ["dotnet", "webDioLed.dll"]
```

The file takes \``mcr.microsoft.com/dotnet/aspnet:7.0.9-alpine3.17-arm32v7`as base for the image and sets the work directory to /app. It then takes `mcr.microsoft.com/dotnet/sdk:7.0` and uses it as build, copies everything into the working directory and the command `RUN dotnet restore --use-current-runtime` is used. In short, this line tells *dotnet* to restore all needed packages for the application build.

The *Dockerfile* then instructs to publish the *webDioLed* project and adds the port 5239 to the environment. To further create the runtime image, the base from before is used, the work directory is set to be the /app directory, and the `COPY --from=build /app .` specifies that the source of files is from another build stage in multi-stage Dockerfiles. In this case, this is the stage build. The /app files are copied into the current directory.

The **port 5239** is then exposed so the application can be accessed at http://192.168.0.100:5239/api/Dios, and the entry point is the **webDioLed.dll** file created after publishing the C# .NET file.

### 2.2.2. Docker-compose.yml

The docker-compose.yml in question is the following:

```
version: "2"
services:
  dio-led-csh-api:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    network_mode: "host"
    privileged: true
    restart: always
    ports:
      - "5239:5239"
```

Firstly, the docker-compose.yml file specifies the **version** of the file, which is `2`. It's important to note that the [Portainer](http://192.168.0.100:9000/) service does not, at the moment, allow .yml versions beyond 2, which is why the latest version has not been specified.

The **service** that needs to be installed is `dio-led-csh-api`. It gets the image file from `registry-name:1.0.0`, maps the volume `/sys/class/gpio/` from the host to `/sys/class/gpio/` of the device, its network mode is set to "host", the service always restarts and the ports `5239:5239` that are exposed to the application in the _Dockerfile_ are now being mapped to the service.


# 4. Setting up Go Application Environment

To set up a Go application environment so that the created Go program can be safely deployed to the TDC-E, a Dockerfile and a .yml file need to be created before the image can be pulled to the TDC.

## 4.1. Creating Environment

To create an image from your developed application, we first need to create a Dockerfile. The Dockerfile will be used as an image that the TDC-E will be able to read, run and process once a container for it is developed. For now, let us focus on the image development. Create a file simply named Dockerfile, without an extension. Make sure **the Dockerfile is in the same folder as the application you want to turn into an image**, so that no problems arise during the process of creating the image.

For this example, the DIO code found [here](https://github.com/SICKAG/sick_tdc-e-developers-documentation/tree/getting_started/examples/digital-input-output/direct/go-direct-command) will be used.

### 4.1.1. Creating an Image

Paste the following code into the file:

```
FROM arm32v7/golang:1.21-alpine AS build
WORKDIR /go/src/app
COPY . .

# Build the application
RUN CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -o detect-direct main.go

FROM alpine
COPY --from=build /go/src/app/detect-direct /detect-direct
RUN apk add bash
ENTRYPOINT ["/detect-direct"]
```

**Note: _The image built using this Dockerfile was built on the TDC-E. Some configurations on local computers disable some features and downloads, rendering e.g. RUN apk add bash ineffective._**

### 4.1.2. Building and Pushing the Image

The file should now be built and pushed to a registry, so that it can be pulled from another device. The best way is writing a .bat file which will use the commands `build` and `push` to a certain address. You can also run the first two commands separately in a terminal, without the need of creating a .bat file.

```
docker build -t registry-name:1.0.0 .
docker push registry-name:1.0.0
timeout /t 30
```

Make sure the registries in `docker build` and `docker push` have the same name. Wait for a few moments for the image to build and then push the image to the specified registry. If an error occurs, it is most likely due to the environment setup in the Dockerfile or a service that can't be reached.

### 4.1.3. Pulling the Image

To provide an image to the Docker container, the image needs to be locally stored on the TDC-E. An easy way to pull the image is logging into the TDC-E, then writing the following line:

`docker pull registry-name:1.0.0`

Wait until the file is pulled, then proceed to the next step.

### 4.1.4. Providing a Container for the Image

To assign the created image to a container, a **docker-compose.yml file** is created. The structure of the file is as following:

```
version: "2"
services:
  diodirect:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    container_name: direct-go
    privileged: true
    restart: always
```

There are two ways to create and start the container. The first is via [Portainer](http://192.168.0.100:9000/#/containers), which follows the same format as setting up the Node-RED environment described [here](#1-setting-up-node-red), but using the docker-compose.yml file that is written in this section. 

The second way of creating and starting the container is by using the following line:

```
docker compose up [OPTIONS] [SERVICE...]
```

Run this command in the TDC-E's terminal in the same folder as your **docker-compose.yml** file. The container and, by extension, your application, should now start running.

## 4.2. File Breakdown

In this section, a detailed breakdown of the Dockerfile and docker-compose.yml for Go will be provided.
### 4.2.1. Dockerfile

The Dockerfile for the application looks the following:


```
FROM arm32v7/golang:1.21-alpine AS build
WORKDIR /go/src/app
COPY . .

# Build the application
RUN CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -o detect-direct main.go

FROM alpine
COPY --from=build /go/src/app/detect-direct /detect-direct
RUN apk add bash
ENTRYPOINT ["/detect-direct"]
```

For its build image, the file uses `arm32v7/golang:1.21-alpine`, as it is a lightweight Linux distribution which uses the *Go* programming language and specifies the version used to write the code. The work directory is `/go/src/app` and all files are copied into that particular work directory. This is where you will find the application if you enter the docker container. 

The application is then built locally, specifying the correct environment for the built, and a `detect-direct` file is created, which is the program that will be running in the container. It does so by running the following statement:

```
RUN CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -o detect-direct main.go

```
The Go programming language can build applications easily by just providing the keywords `go build`, which is why it is a good practice to built the file, then send it to the TDC-E. However, since in this case the application was built on Windows OS, and TDC-E runs on its own TDC OS, using ARMv7 architecture, building a Go program would result in a `.exe` file, which is unsuitable for a Linux environment. To fix this issue, Go operating system (`GOOS`) is set to `linux`, Go architecture (`GOARCH`) is set to `arm`, and the Go ARM version (`GOARM`) is set to 7.

For the runtime image, `alpine` is used and the file is coped from the build image and inserted into the current directory. The next line specifies that `bash` needs to be installed. Since `alpine` is a minimal image, it does not come with bash, and the application will not be able to run correctly. All files from the `/go/src/app/detect-direct` are copied to `/detect-direct` using the following line: 

```
COPY --from=build /go/src/app/detect-direct /detect-direct
```

In the end, the entry point of the program is specified, naming the application name. This ensures that the container will run the file specified in the entry point once the image is assigned to a container.

### 4.2.2. Docker-compose.yml

The docker-compose.yml in question is the following:

```
version: "2"
services:
  diodirect:
    image: registry-name:1.0.0
    volumes:
      - /sys/class/gpio/:/sys/class/gpio/
    container_name: direct-go
    privileged: true
    restart: always

```
Firstly, the docker-compose.yml file specifies the **version** of the file, which is `2`. It's important to note that the [Portainer](http://192.168.0.100:9000/) service does not, at the moment, allow .yml versions beyond 2, which is why the latest version has not been specified.

The **service** that needs to be installed is `diodirect`. For it to run, an image needs to be specified. It takes the previously created `registry-name:1.0.0` **image**, then specifies a **volume** that will be attached to the container, as GPIO values need to be read. Thus, `/sys/class/gpio/` from the host machine is mapped to `/sys/class/gpio/` on the container. The **container name** is set, **privileges** are elevated and the container is specified to always **restart**, so the application works continuously. 


# 5. Setting up MySQL Environment

## 5.1. Creating Environment

A MySql environment is created for the purpose of storing and retrieving data to and from SQL data tables. To set up the database environment, an existing _MySql_ database Docker image is used and then modified for the purpose of running specific application that require added functionalities. The original image that is created by **x11tete11x** and is located [here](https://hub.docker.com/layers/x11tete11x/arm32v7-mysql/latest/images/sha256-84763d25ccc9e63aae3247d5eae8cb4042ed048a03c378d7b167125a9f978beb?context=explore).

### 5.1.1. Creating an Image

The image for the MySql Environment has already been created by the original author, though the image needs a few adjustments to ensure compatibility with multiple programs. We also want to import created databases and tables without the need to manually create them inside the TDC-E's `mysql` environment. Thus, we build another Dockerfile from the pre-existing image.

Firstly, we create a new `entrypoint.sh` file. In this file, we specify the databases and data tables we want to create as we deploy our image and container to the TDC-E, removing the need to manually add them by traversing the TDC OS later. The code below shows the structure of the databases and tables used in some of the examples described in this documentation. If another database or table is needed, it can be specified here before repeating the four steps to creating an application environment.

```plaintext
#!/bin/bash

sleep 30;

mysql -e "CREATE DATABASE IF NOT EXISTS gpslocation;";
mysql -e "CREATE DATABASE IF NOT EXISTS diobase;"
mysql -e "CREATE DATABASE IF NOT EXISTS analog_base;"
mysql -e "CREATE TABLE IF NOT EXISTS gpslocation.gpsdata (id integer PRIMARY KEY AUTO_INCREMENT, latitude double, longitude double, time datetime, altitude double, speedKnots double, speedMph double, speedKmh double, course integer, fix integer, numberOfSatellites integer, gpsFixAvailable boolean, hdop double);"
mysql -e "CREATE TABLE IF NOT EXISTS diobase.dios (id integer PRIMARY KEY AUTO_INCREMENT, duration varchar(20), whattime timestamp);"
mysql -e "CREATE TABLE IF NOT EXISTS analog_base.analogi (id integer PRIMARY KEY AUTO_INCREMENT, whattime timestamp, value float);"
```

Now, we create a file named Dockerfile. In it, paste the following content:

```plaintext
FROM x11tete11x/arm32v7-mysql

COPY init.sh .

RUN sed -i '$ d' entrypoint.sh 
RUN echo './init.sh &' >> /entrypoint.sh
RUN echo 'exec "$@"' >> /entrypoint.sh
```

### 5.1.2. Building and Pushing the Image

The file should now be built and pushed to a registry, so that it can be pulled from another device. The best way is writing a .bat file which will use the commands `build` and `push` to a certain address. You can also run the first two commands separately in a terminal, without the need of creating a .bat file.

```
docker build -t registry-name:1.0.0 .
docker push registry-name:1.0.0
timeout /t 30
```

Make sure the registries in `docker build` and `docker push` have the same name. Wait for a few moments for the image to build and then push the image to the specified registry. If an error occurs, it is most likely due to the environment setup in the Dockerfile or a service that can't be reached.

### 5.1.3. Pulling the Image

To provide an image to the Docker container, the image needs to be locally stored on the TDC-E. An easy way to pull the image is logging into the TDC-E, then writing the following line:

`docker pull registry-name:1.0.0`

Wait until the file is pulled, then proceed to the next step.

### 5.1.4. Providing a Container for the Image

To assign the created image to a container, a **docker-compose.yml file** is created. The structure of the file is as following:

```plaintext
s:
  mysql-db:
    image: registry.mobilisis.com/elena.krzina/docs/mysql:latest
    container_name: mysqldb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: TDC_arch2023
      MYSQL_USER: root
      MYSQL_PASSWORD: TDC_arch2023
      TZ: Europe/Zagreb
    ports:
      - "3306:3306"
    command: ['mysqld', '--character-set-server=utf8mb4', '--collation-server=utf8mb4_unicode_ci','--default-time-zone=+04:00']
```

There are two ways to create and start the container. The first is via [Portainer](http://192.168.0.100:9000/#/containers), which follows the same format as setting up the Node-RED environment described [here](#1-setting-up-node-red), but using the docker-compose.yml file that is written in this section. 

The second way of creating and starting the container is by using the following line:

```
docker compose up [OPTIONS] [SERVICE...]
```

Run this command in the TDC-E's terminal in the same folder as your **docker-compose.yml** file. The container and, by extension, your application, should now start running.

## 5.2. File Breakdown

In this section, a detailed breakdown of the Dockerfile and docker-compose.yml for Go will be provided.
### 5.2.1. Dockerfile

The Dockerfile for the image is the following:

```plaintext
FROM x11tete11x/arm32v7-mysql

COPY init.sh .

RUN sed -i '$ d' entrypoint.sh 
RUN echo './init.sh &' >> /entrypoint.sh
RUN echo 'exec "$@"' >> /entrypoint.sh
```

The _Dockerfile_ is created by importing the aforementioned image by `x11tete11x` and copying a _init.sh_ file from the same directory as the _Dockerfile._ The `exec "$@"` line is moved to the end of the file so that the program doesn't end before the databases are added, and the _init.sh_ file is run in the background.

### 5.2.2. Docker-compose.yml

The docker-compose.yml in question is the following:

```plaintext
version: "2"

services:
  mysql-db:
    image: registry-name:1.0.0
    container_name: mysqldb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: TDC_arch2023
      MYSQL_USER: root
      MYSQL_PASSWORD: TDC_arch2023
      TZ: Europe/Zagreb
    ports:
      - "3306:3306"
    command: ['mysqld', '--character-set-server=utf8mb4', '--collation-server=utf8mb4_unicode_ci','--default-time-zone=+04:00']
```

Firstly, the docker-compose.yml file specifies the **version** of the file, which is `2`. It's important to note that the [Portainer](http://192.168.0.100:9000/) service does not, at the moment, allow .yml versions beyond 2, which is why the latest version has not been specified.

The service that the docker-compose.yml sets up is `mysql-db`. It uses the previously created image, sets the container name to `mysqldb` and always restarts. The assigned port is **3306**, which is the standard MySql port. The image is pulled from the registry where it has been pushed to. It further sets up the environment by adding a user (**root**) and password (**TDC_arch2023**). Since the image operates on a different time zone, a new time zone for Europe/Zagreb is set as that is the time zone that was used when the image was developed. 

Finally, it runs the command `command: ['mysqld', '--character-set-server=utf8mb4', '--collation-server=utf8mb4_unicode_ci','--default-time-zone=+04:00']`. The first command, `mysqld`, runs `mysql`. The second option sets the character set to `utf8mb4` and the third sets the collation server to `utf8mb4_unicode_ci`. Lastly, if the time zone needs to be changed or modified due to some circumstances, one can add a parameter specifying the change in time (in this case, `+04:00`).

## 5.3. Accessing Databases

After starting the container, the database is running on port 3306 and can communicate with programs and services. Databases can be accessed using the following parameters (where schema is optional):

* Hostname = 192.168.0.100
* Port = 3306
* Username = root
* Password = TDC_arch2023
* [Schema] = [gpslocation | diobase | analog_base]

The container will be run on each restart of the device. For working with the database inside the container, the following commands are useful:

* `mysql -h localhost -u [user] -p` - accessing mysql; will be prompted to input password 
* `mysqldump -u [user name] -p [options] [database_name] [tablename] > [dumpfile.sql]` - creating a mysql dump file for exporting the database
* `docker cp [container]:[source-path] [destination-path]` - copying the file from one source path to anotehr; useful for moving between containers
* `mysql -u username -p database_name < file.sql` - importing mysql file
* `show databases;` - list all available databases **inside mysql**
* `use [database];` - use a specific database **inside mysql**
