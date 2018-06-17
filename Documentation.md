### Code architecture
The main script manages the flight, and uses other Scripts and Classes to communicate with the devices it needs.

Either in Shuttle controll or in Mission controll you'll the following files :

- Flight Controller
  Main Script, manage the whole flight and actions, uses others classes to perform specific actions

- Flight Commands
  Class containing all the flights commands, to move the drone. It's a class so we can use class variables in the Script

- Captor Management
  Class managing all the sensors used during the flight. It's a class so we can use class variables in the Script

- Pedestrian Detection
  Script performing the person detection and returning the x and y (horizontal sides) coordinates of the rectangle containing the person

- LCD Controll
  Script Controlling the LCD to display live informations

- Buzzer
  Script Controlling the buzzer to emit music during the flight

### The flightController script
This file 

### Installing NOOBS on the Raspberry
To work with the OpenCV library, we had to use a 64GB (32GB could be used) SD card. We then had to install Noobs following instructions on the raspberry official website : [Install Noobs](https://www.raspberrypi.org/learning/software-guide/)

### Wiring the raspberry to the DJI remote
To move the Drone, the remote of the DJI was opened and we took out the main board with needed components.
The idea is to replace the potentiometers by the raspberry's Groovepi analog PWM outputs.

<<photo de la tele commentée>>
_DJI Phantom 2 remote opened, with components_

The main board works like this : 
<<photo de la board avec les pins commentées>>

As the PWM output is a 8 bit output (from 0 to 255), 255 mean that 5V will be sent. 
The remote's potentiometers output values between 1.3V to 2V.
So, to maximise the PWM precision, we need to divide the 5V to 2.5V using resistor wired in parallel.
Also, to smoothen the PWM to a constant voltage output we will also add a .. microfarad capacitor.

An electronic card was built : 

_Wiring diagram of the card_

_Picture of the card_

We then calculated the max, middle and min values OF PWM to be sent by the raspberry to simulate the potentiometers : 
High : 204
Middle : 164
Low : 117

We then wired the electric board to the Raspberry's Grovepi : 
UP/DOWN command : 

LEFT/RIGHT command : 

FORWARD/BACKWARD command : 

SLIDE LEFT/SLIDE RIGHT command : 



### Using OpenCV to detect a person

### Using the gyroscope to stabilise the drone

### Wheight problems

### Communication between both Raspberries

### Connection to GitHub