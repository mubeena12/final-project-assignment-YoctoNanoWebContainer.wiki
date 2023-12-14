# Sensor Data Monitoring via a Dockerized Web Application 

# Overview

We would like to explore and implement an integrated solution for creating a hosting a Web Server within a docker container hosted on a customized build of Yocto Linux. This solution would run on the Jetson Nano. Additionally, to illustrate our applications abilities to interface with the Jetson Nano 2gb, we would be developing one driver to obtain sensor information from a mpl3115a2sensor which would be stored within a PostGresql database stored within the target machine. 


Yocto Linux Distributions - Ubuntu 20.04: 
Configure and customize a yocto Linux image which is supported for Jetson nano hardware platform.
Customize the Linux build to support the necessary components which are integrated such as Web server, sensor driver, database.

Dockerized Container:
Containerize the web server using Docker on a Yocto Linux Platform. This a lightweight container for easy and compatibility for the deployment.
Dockerfile must handle all the necessary packages to be install in the image during docker build.

Web Server Implementation:
Develop and deploy a web sever and application server on a docker container.
Implementation of basic functionality of host a server to act as a reverse proxy to a Flask Application server for handling static and dynamic http content.



![Block Diagram](https://github.com/mubeena12/final-project-assignment-YoctoNanoWebContainer/assets/13033849/c95105e8-5341-4d23-a1c6-610780cddc6d)


# Target Build System
For this project, our target build system will be yocto linux.

# Hardware Platform
The hardware platform that would be supported for this project is the Jetson Nano. Links to assist us in configuring this include:
https://github.com/oe4t/tegra-demo-distro/tree/kirkstone-l4t-r32.7.x
https://docs.yoctoproject.org/
https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html

We would be borrowing 3 Jetson Nano's for the project.

# Open Source Projects Used

Metadata layers for Jetson nano : https://github.com/oe4t/tegra-demo-distro/tree/kirkstone-l4t-r32.7.x
Flask Python Package: https://flask.palletsprojects.com/en/3.0.x/
PostGresSQL RDBMS : https://www.postgresql.org/


# Previously Discussed Content

We would be using the following material which was previously covered:

- Yocto lectures and code related to Assignment 6
- Socket Server Programming and related functionality from Assignments 3,4,5. Modification of aesdsocket would be necessary to handle http requests
- Modification of aesdchar driver code from Assignment 8/9 to interface with Sensors.
- Modification of some of the build scripts provided for Yocto for the assignments

# New Content

The new content we plan to cover include:
- Docker Image building and container deployment
- Python Web Application development
- I2C Driver development
- PostGres DB setup and installation and api calls to it.
- External Unit testing of the sensors being utilized
- GPIO driver development



# Shared Material

N/A

# Source Code Organization

Buildroot or Yocto Repository will be hosted at : https://github.com/mubeena12/final-project-assignment-YoctoNanoWebContainer

Web/Application Server code would be hosted at : https://github.com/cu-ecen-aeld/final-project-Silex93/tree/main/webserver
Docker Build Code would be hosted at : https://github.com/cu-ecen-aeld/final-project-mubeena12
MPl3115a2 Sensor Driver Code : https://github.com/cu-ecen-aeld/final-project-Silex93/tree/main/mpl3115a2_driver
RGB Driver Code : https://github.com/cu-ecen-aeld/final-project-sane5805
Flask Web App code: https://github.com/Silex93/SensorMonitoringWebApp

# Group Overview


## Team project members:

Daniel Mendez - Network Engineer
Mubeena Udyavar Kazi - DevOps Engineer
Saurav Negi - Platform Engineer


# Schedule Page
https://github.com/users/mubeena12/projects/1


# Student Video Demos

Daniel Mendez : https://github.com/mubeena12/final-project-assignment-YoctoNanoWebContainer/wiki/Daniel-Mendez-Final-Project-Video
Mubeena Udyavar Kazi :https://github.com/mubeena12/final-project-assignment-YoctoNanoWebContainer/wiki/Mubeena's-Final-Project-Video