# What you'll need
For the project, you'll need : 
* 1 DJI Phantom 2 drone with remote
* 1 WIFI access (smartphone shared connexion ok)

For shuttle control you'll need :
* 1 raspberry with a camera
![raspi cam](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/raspberry-camera.jpg?raw=true)
* 1 grovepi
* 1 ultrasonic sensor
* 1 battery (5V, 2.1A to 2.5A)

For mission control you'll need : 
* 1 raspberry
* 1 grovepi
* 1 LCD Display (not necessary)
* 1 LED (not necessary)
* 1 Button (not necessary)

# Wiring the sensors
See [Documentation](https://github.com/mariusweiler/Autonomous-Shooting-Drone/wiki/Documentation#wiring-the-raspberry-to-the-dji-remote)

# Raspberry Configuration
## Connect Raspberry to a WIFI connection
In this project, we used a Smartphone sharing WIFI connection to connect to the raspberries.

## Install grovepi
[Documentation here](https://www.dexterindustries.com/GrovePi/get-started-with-the-grovepi/setting-software/)

## Install python-opencv 
```linux
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```apt-get install python-opencv 
