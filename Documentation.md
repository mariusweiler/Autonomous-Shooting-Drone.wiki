# Code architecture
The main script manages the flight, and uses other Scripts and Classes to communicate with the devices it needs.

![communication](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/6A722787-69AB-48B1-9EF7-7C1B62F36E7B.jpeg?raw=true)

In Mission controll you'll the following files :
* Flight Controller
  Main Script, manage the whole flight and actions, uses others classes to perform specific actions
* Flight Commands
  Class containing all the flights commands, to move the drone. It's a class so we can use class variables in the Script
* Captor Management
  Class managing all the sensors used during the flight. It's a class so we can use class variables in the Script
* LCD Controll
  Script Controlling the LCD to display live informations
* Communication Management class (Threaded)
  Threaded class creating a socket to send to shuttle control what information is needed (1 = height, 2 = position, 3 = shoot, 4=end)
* Flight Server class
  Class creating a socket to receive information from shuttle control.
* Test Detection script
  Script to try the person detection and get the values of the position of the rectangle around the person. Empty if nobody is found.

![Shuttle controll box](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/boite-shuttle.jpg?raw=true)
_Shuttle control Box_

In Shuttle controll you'll the following files :
* Shuttle Flight Controller
  Main script managing the flight and using other script and class to use sensors, camera, etc.
* Shuttle Person Detection Script
  Script used to get the position of the rectangle around the detected person
* Shuttle Captor management
  Script used to manage the relay of the pistol and get the altitude from the ultrasonic sensor
* Shuttle Comm Management
  Class socket connects to mission control socket to receive what mission control wants to be sent
* Shuttle Send Mission Controll Data
  Class sockets connects to mission control socket to send the information required
* Test Pedestrian Detection
  Script to test the pedestrian detection, prints the values when a person is detected and outputs an image on the desktop.

# Installing NOOBS on the Raspberry
To work with the OpenCV library, we had to use a 64GB (32GB could be used) SD card. We then had to install Noobs following instructions on the raspberry official website : [Install Noobs](https://www.raspberrypi.org/learning/software-guide/)

# Wiring the raspberry to the DJI remote
To move the Drone, the remote of the DJI was opened and we took out the main board with needed components.
The idea is to replace the potentiometers by the raspberry's Groovepi analog PWM outputs.
![front remote](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/103FFFFB-E6E8-4ED0-B039-7C62EFF6C356.jpeg?raw=true)
_ Remote with voltage value _

![potentiometers](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/telecommande.jpg?raw=true)
_ 4 Potentiometers of the remote, with ground - signal - 3.3V wires _

![remote opened](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/887BAF58-D2D4-4F45-AB55-AC30E7D3F68F.jpeg?raw=true)

_DJI Phantom 2 remote opened, with components_

The main board works like this : 
![main board](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/10A39508-323D-4E80-A0E8-239723C052C2.jpeg?raw=true)

As the PWM output is a 8 bit output (from 0 to 255), 255 mean that 5V will be sent. 
The remote's potentiometers output values between 1.3V to 2V.
So, to maximise the PWM precision, we need to divide the 5V to 2.5V using 15KHoms resistor wired in parallel.
Also, to smoothen the PWM to a constant voltage output we will also add a 10 microfarad capacitor.

An electronic card was built : 

![wiring diagram](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/CA179115-2951-4323-856D-BA92E8207C82.jpeg?raw=true)
_Wiring diagram of the card with 10 microfarad capacitors and 15 KHoms resistors _

![card wired](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/plaquette-telecommande.jpg?raw=true)
_Picture of the card_

We then calculated the max, middle and min values OF PWM to be sent by the raspberry to simulate the potentiometers : 
*High : 204
*Middle : 164
*Low : 117


We then wired the electric board to the Raspberry's Grovepi : 
* UP/DOWN command : GrovePi 2 - D3
* LEFT/RIGHT command : Grovepi 1 - D6
* FORWARD/BACKWARD command : Grovepi 1 - D3
* SLIDE LEFT/SLIDE RIGHT command : Grovepi 1 - D5



# Using OpenCV to detect a person
We used information found on this website : [Pedestrian detection](https://www.pyimagesearch.com/2015/11/09/pedestrian-detection-opencv/)

We then used the code from the website, and modified it a bit so that we can directly give an image without saving it on the raspberry to gain time. (To take a picture without saving it, [documentation here](https://www.pyimagesearch.com/2015/03/30/accessing-the-raspberry-pi-camera-with-opencv-and-python/)) 

We tried the code and got this result : 

![jerem1](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/25DE3158-F234-4E02-8225-1F5BA00656E0.png?raw=true)

_For this image, the result is an array : [49,25,168,262]_


![jerem2](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/50DF6DCB-23B0-41BB-8009-FBA805E1C3ED.png?raw=true)

_For this image, the result is an array : [234,11,353,249]_

we clearly identified the return values from the pedestrianDetection function, which gives an array with : 
* xA
* yA
* xB
* yB

![xa xb ya yb](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/2ED67A7D-1F14-4F41-975F-037F9561339A.jpeg?raw=true)


To center the person, we just need to identify the amount of margin between the person and the rectangle given by the pedestrian detection. We evaluated it to 25px. Then we need to add 25 to xA and substract 25 to xB.

Finally we need to check : 
If xA and xB are lower than the middle value (200px). If yes, we move to the left.

If xA and xB are higher than the middle value, the person is too much to the right so we move to the right.

Else : (xB cannot be smaller than xA so the only possibility left is xA<200 and xB>200)
We shoot because the person is centered.

# Wheight problems
First, we tried to put all of the elements on a box, which was attached to the drone. The box was weighting 0.592g. It was too much and the drone was barely taking off. 

So we decided to change the box configuration, to split components in two boxes, one on the ground, which will be called mission control and one attached to the drone, shuttle control. The final wheight of the shuttle box was 0.280g. The BB gun wheighting 300g we decided to finish the project without it, and light up a LED on mission control in case of shootings.

![1st version box](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/boite-version1.jpg?raw=true)
![1st version 2](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/boitierv1-2.jpg?raw=true)
![1st version 3](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/boitierv1-3.jpg?raw=true)
_First version of the shuttle control box, containing everything but weighting too much_

# Communication between both Raspberries
![communication](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/6A722787-69AB-48B1-9EF7-7C1B62F36E7B.jpeg?raw=true)

Changing the configuration and splitting things up in two boxes required implementing a client/server communication using sockets. You’ll find information in the code which is well commented.

There is two communication taking place : 
* Mission control asks what it needs using a integer value.
* Shuttle control sends the required information to mission control.

In Mission control, to allow the raspberry to perform the stabilisation and other tasks, a thread was required. It allows another process to send the required information to the shuttle while the systems continues to perform other tasks.

# Other components
## Battery for the shuttle control raspberry
5 V, 2.5 A battery as light as possible
![battery](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/batterie.jpg?raw=true)



# Going further
## Using the accelerometer to stabilise the drone
Our drone was not able to stabilise because of a GPS malfunction. We decided to buy a 6 axis accelerometer and use it to counterbalance wrong flying operations.
After some research, we did not find information on the web to use our 6 axis accelerometer with Grovepi. The accelerometer had to be attached to GPIO in most of the documentation [(documentation here)](https://github.com/mwbritton/Raspberry-Pi-4x4-in-Schools-Project/blob/master/LSM6DS3.py), and we didn’t want that. Adapting the code was quite challenging and the tests to stabilise the drone would be time consuming so we decided to skip this step and continue other tasks.

Because of the stabilisation, we were not able to perform a full test of the application. A script was made to test the person recognition only.

## Improve flying commands
It would be interesting to master flying operations to the fullest, to be able to perform soft take off, soft landing, and improve knowledge on flying. It is really time consuming because the drone has to be flown each time and the flying varies from time to time.

## Shoot with a BB Gun
To shoot, we imagined the following setup : 
* Required : Very light electric BB gun with battery, closes the circuit when the trigger is pressed to shoot.
* Tape the BB gun's trigger to close the circuit and make it shoot non stop
* Place the relay in the circuit, and close it only when shooting is necessary

![BB gun](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/681E3E3B-627B-4355-9CF6-FC6F681EBF6C.jpeg?raw=true)



## Project Pictures
(Non-useful information)

![Jeremie working](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/jeremie.png?raw=true)

_Jérémie working_

![Love at first sight](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/amour.jpg?raw=true)
_**Love at first sight**, we would like to thank our pro welder Eric_


![rico](https://github.com/mariusweiler/Autonomous-Shooting-Drone/blob/master/images/rico-soude.jpg?raw=true)