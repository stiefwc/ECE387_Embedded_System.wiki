# Arduino Camera Dolly

## Introduction
A camera dolly is a commonly used piece of equipment for filmmaking and television production. When a camera is operated or carried by a person that is walking, the footage tends to be very shaky. The camera dolly was invented in 1907 to allow filmmakers to be able to capture smooth panoramic videos while the camera is moving locations and panning. There are many different iterations of this device, all of which have a camera mount or a built in camera, and wheels or tracks. The camera dolly solves a very important problem in the film and television industry, which is filming moving shots without shakiness. This report will be documenting the creation of a home-made camera dolly. This version of the camera dolly features an Arduino, two twelve-volt DC motors for the drive train, and a stepper motor for the panoramic camera control.

<img src="https://github.com/stiefwc/ECE387_Embedded_System/blob/main/wiki_images/Back_right.png" width="360" height="270">
<img src="https://github.com/stiefwc/ECE387_Embedded_System/blob/main/wiki_images/Bottom.png" width="360" height="270">
<img src="https://github.com/stiefwc/ECE387_Embedded_System/blob/main/wiki_images/Top_left.png" width="360" height="270">
<img src="https://github.com/stiefwc/ECE387_Embedded_System/blob/main/wiki_images/Top_right.png" width="360" height="270">


***


## Description
This report documents the creation of a home-made camera dolly. The camera dolly is controlled by two joysticks, one which controls the movement of the car, and one which controls the movement of the panoramic camera attachment. The camera dolly features an independent drivetrain and panoramic camera attachment, both with variable speed through the use of PWM. 


### Components
* Arduino Uno
* (2) Analog Joystick
* (2) 12-volt DC Motor
* L298N Dual DC Motor Driver
* 28BYJ-48 Stepper Motor
* ULN2003 Stepper Motor Driver
* 9.6 volt Battery Pack
***


## Design Diary
The design of the Arduino camera dolly began with learning how to use the DC motors and stepper motor. 





***

## How to Use
To use this project in your own instance, you would first need to build the physical camera dolly. I had limited access to tools when making this project so I used the tools that I had access to. The body of the car is a flat rectangular piece of wood, which is taken from a clipboard that was no longer being used. The body of the car is what all of the other components were mounted on. From there, I attached both DC drive motors to the underside of the body using epoxy putty. I would have preferred to make metal brackets to mount the motors which would attach to the body with screws, but I did not have access to the correct tools. Next, I attached the DC motor driver to the bottom side of the body, and the Arduino, stepper motor and driver, and the battery pack to the top of the body. I attached all of these components using hot glue, which worked well because hot glue is an electrical insulator. Lastly, I attached a phone mount to the stepper motor by drilling a hole which fit perfectly on the shaft of the stepper motor. 

Once the physical camera dolly has been built, you will need to wire the components to the Arduino. Here is a wiring diagram of the circuit I have built.

![](https://github.com/stiefwc/ECE387_Embedded_System/blob/main/wiki_images/Wiring%20Diagram.png)

The wiring diagram seems complicated at first, but it is actually quite simple when analyzed piece by piece. First, each joystick is wired to three analog pins on the Arduino, as well as a +5 volt connection and ground.  Next, the positive lead from the battery pack is run to the Vin connection on the Arduino as well as the L298N driver board. The negative lead runs to the ground on the Arduino as well as the L298N Driver board. Then the L298N driver is wired to the Arduino through 6 output pins, I used pins 1 through 6. The ULN2003 driver is wired to the Arduino through four output pins, I used pins 8 though 11. Lastly, we need to wire the motors to their drivers; the stepper motor plugs directly into its driver board whereas each DC motor needs to have the positive and negative terminals wired together.

***


## Works Used

[https://create.arduino.cc/projecthub/ryanchan/how-to-use-the-l298n-motor-driver-b124c5](https://create.arduino.cc/projecthub/ryanchan/how-to-use-the-l298n-motor-driver-b124c5)

[https://how2electronics.com/controlling-stepper-motor-joystick-arduino/](https://how2electronics.com/controlling-stepper-motor-joystick-arduino/)

[https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/](https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/)

[http://www.goodliffe.org.uk/arduino/joystick.php](http://www.goodliffe.org.uk/arduino/joystick.php)

***


## Differentiating Features






***

## Design analysis






***


