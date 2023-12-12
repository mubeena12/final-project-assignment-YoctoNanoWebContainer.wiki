# Overview

This page provide's an overview of Daniel Mendez's contribution to the AESD Final Project "**Sensor Data Monitoring via a Dockerized Web Application**"

# Video Outline
[Demo Video](https://drive.google.com/file/d/1kItK3TgJMZYYkjfByUQrL2ChvDYjujuT/view?usp=sharing)

The video demonstrates:
- Loading the mpl3115a2 driver
- Starting up the http reverse proxy
- Running the Flask app serverside
- Connecting to the flask app client side


## Challenges
My most difficult challenge when implementing this project were:
- Understanding how I2C drivers worked was a big challenge. I learnt that in addition to the I2C driver, I have to implement my own
character device if i wanted to interface to it via ioctls/read write operations

-Understanding yocto and getting psycopg2 to install onto my image was huge pain. It involved me trying several versions, recipes until Ifound a way to implement my own patch.

-Understanding how yocto recipes worked in general was very time consuming.

-Not understanding why i got this error(and still do) on my yocto build when trying to load the driver

```Python
OSError: [Errno 25] Inappropriate ioctl for device
```

## Lessons Learned
The most important topics I learned from this project were:

-The need to allocate more time for things i really don't know. I needed much more time to understand yocto and I should have spent longer with the 
documentation

-Driver implementations are pretty fun as you get to interface with low level programming and also i appreciate now why certain things were done from the previous assignments regarding our aesdchardriver.

-I shouldn't leave things for late regarding how we were going to modify our project schedule and deliverables based on how other 
pieces were done. We have had to do multiple workarounds.



