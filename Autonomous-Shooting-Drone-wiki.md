# Welcome to the Autonomous-Shooting-Drone wiki!
We'll explain the configuration, code, wiring and other useful information here !


## Installation
### Wiring the raspberry to the DJI remote

### Wiring the sensors

### Raspberry Configuration
#### Connect Raspberry to a WIFI connection
In this project, we used a Smartphone sharing WIFI connection to connect to the raspberries.

## Runing the software

###

## Documentation
### Code architecture
The main script manages the flight, and uses other Scripts and Classes to communicate with the devices it needs.

Here is the files that you'll find in the project folder :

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


### Wiring the raspberry to the DJI remote
To move the Drone, the remote of the DJI was opened and we took out the main board with the components needed.

### Using OpenCV to detect a person

### Using the gyroscope to stabilise the drone

### Wheight problems

### Communication between both Raspberries


## Other features
### Connection to GitHub