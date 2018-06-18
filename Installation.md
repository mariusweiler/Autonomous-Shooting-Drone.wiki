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
* 2 grovepies
* 1 LCD Display (not necessary)
* 1 LED (not necessary)
* 1 Button (not necessary)

# Wiring the remote
See [Documentation](https://github.com/mariusweiler/Autonomous-Shooting-Drone/wiki/Documentation#wiring-the-raspberry-to-the-dji-remote)

# Configure multiple grovepis
As we need 4 analog entries, we need to have 2 grovepies (which have 3 per board).
To do this, [follow this documentation](https://www.dexterindustries.com/GrovePi/programming/using-multiple-grovepis-together/)

And to install the grovepi3, do this : 
```linux
cd /home/pi/Desktop/GrovePi/Script/multi_grovepi_installer/
sudo python setup3.py install
```

# Wiring sensors
## Mission control
To use the code we built, wire the 2 grovepis this way :
Grovepi 1 (adress 4)
* D2 = Button
* D3 = FORWARD/BACKWARD command
* D5 = SLIDE LEFT/SLIDE RIGHT command
* D6 = LEFT/RIGHT command
* I2C2 = LCD Display

Grovepi 2 (adress 3)
* D2 = LED
* D3 = UP/DOWN command

## Shuttle Control
Grovepi 1 (adress 4)
* D4 = Ultrasonic sensor
* D7 = Relay 

# Raspberry Configuration
## Connect Raspberry to a WIFI connection
In this project, we used a Smartphone sharing WIFI connection to connect to the raspberries.

## Install grovepi
[Documentation here](https://www.dexterindustries.com/GrovePi/get-started-with-the-grovepi/setting-software/)

## Install python-opencv 
```linux
sudo apt-get update
sudo apt-get install python-opencv
```

## Activate raspi camera
[Documentation here](https://www.raspberrypi.org/documentation/configuration/camera.md)

## Copy the code and run it
* Download the code from the gitHub repository
* Then run first flightcontroller from Mission Control then shuttleflightcontroller from Shuttle Control
* **USING PYTHON2, THIS CODE ONLY WORK FOR PYTHON2** as it uses multiple groovepis which are not supported in Python3


