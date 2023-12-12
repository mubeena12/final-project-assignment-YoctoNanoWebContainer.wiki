# Overview
This page provides an overview of Mubeena Udyavar Kazi's contribution to the AESD final project

# Video Outline
Project video link: [Demo Video](https://drive.google.com/file/d/13OfxFsPMBTjlgNyFlEECMd8ZwKlj4iLc/view?usp=sharing)

The video demonstrates:
* Overview of the "Sensor Data Monitoring via a Dockerized Web Application" project
* My contribution:
   1. Implementation of Docker container hosting web server and Postgresql
   2. Creating the customer layer and recipe in the Yocto project, kirkston-l4t-32.7.x branch
   3. Integration of the Webapp and driver module from project partner
* Demo:
   1. Build the Yocto image from the Linux machine
   2. Flash the Yocto image into the Jetson board
   3. Run the `webapp-start-stop.sh start` script from the board
   4. Access the webapp through the browser using the url: http://jetson-nano-2gb-devkit:5500/

# Challenges
My most difficult challenge when implementing this project were:
* Docker-compose recipe was already present in the layers/meta-virtualization but it was not installed. To install this, I have updated the conf/local.conf file. I also had to enable python3-distutils for docker-compose to work successfully. The instruction IMAGE_INSTALL_append has been changed to IMAGE_INSTALL:append
* Forwarding a specific port to expose the web server, docker uses `iptables` port forwarding option `--to-destination` which is incompatible with Yocto image. 
* Updating the iptables layer in Yocto project from 1.8.7 (legacy) to  v1.8.10 (legacy) to attempt fix for the above issue (But it did not help).
* Triggering the `docker-compose up` automatically on the first boot-up using `start-stop-daemon`. (Still unresolved) 

# Lessons Learned
The most important topics I learned from this project were:
* Confidence in using the docker container
* Confidence to continue working on Yocto Linux distribution.
* Good understanding of Yocto layers and recipes.
* How to create a custom layer, and build one individual recipe.
* Learnt new instructions like, IMAGE_INSTALL:append and bitbake commands.
* How to completely build the Yocto image.
* Resolve the above `iptables` issue by exploring solutions, as specified below.
   1. Using `network_mode = host` in the docker-compose.yml or
   2. Add an `IMAGE_INSTALL:append = " kernel-modules"` in `/conf/local.conf` file and specifying the specific ports in the docker-compose.yml as shown below,
   ```yaml
        ports:
          - "5500:5500"
   ```

