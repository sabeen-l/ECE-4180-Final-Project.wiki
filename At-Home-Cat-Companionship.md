Team Members: Abhipsa Ujwal, Emily Tan, Lazuardi Rinaldi, Sabeen Liaquat 

Georgia Institute of Technology

ECE4180 Final Project 

Presentation Link: https://docs.google.com/presentation/d/1NjsXEEOK6tYuOkO_2a3f0t3M48er2-A5fk7fUJAAz8Y/edit?usp=sharing

Demo Link: https://youtu.be/XVPXrL4aZKw


# Table of Contents
* [Project Idea](https://github.com/sabeen-l/ECE-4180-Final-Project/wiki/At-Home-Cat-Companionship#project-idea)
    * Motivation 
    * Concept
* [Parts List](https://github.com/sabeen-l/ECE-4180-Final-Project/wiki/At-Home-Cat-Companionship#parts-list)
    * Electronic
    * Non Electronic
* [Schematic and Connection Guide](https://github.com/sabeen-l/ECE-4180-Final-Project/wiki/At-Home-Cat-Companionship#schematic-and-connection-guide)
    * Wiring
    * Ultrasonic and Bluetooth
    * Motors and Servos
* [Source Code](https://github.com/sabeen-l/ECE-4180-Final-Project/wiki/At-Home-Cat-Companionship#source-code)
    * External mbed Libraries Used
    * Code Breakdown 
    * Complete Code
* [Future Direction](https://github.com/sabeen-l/ECE-4180-Final-Project/wiki/At-Home-Cat-Companionship#future-direction)

# Project Idea

**Motivation:** 

With many people returning to in-person work from remote work, your pets have been familiar with your everyday presence. We're creating an automated robot friend that can play with your pet cat and keep them entertained and simulated when no one's home. 

![mousie](https://cdn.discordapp.com/attachments/406633792426475533/971600332545220708/unknown.png)

**Concept:** 

This is a smart cat entertainment system that has both manual and automated control. The automated control will be utilized in interacting with the cat when you're not at home. But when you are at home, you also have the option to interact with your cat through manual mode. 

It has two servos, two motors, a bluetooth module, and an ultrasonic sensor. We custom created the chassis of our device through our own design and laser cutting. We also fabricated all mechanical modules that would be added to the robot via 3D printing and laser cutting. 

![Block Diagram](https://cdn.discordapp.com/attachments/942215877074509874/971388894983635044/Screenshot_2022-05-04_at_8.32.29_AM.png)

<Insert an overall diagram of the system>

# Parts List 

**Electronic:**

* Mbed LPC1768: https://www.sparkfun.com/products/9564
* Battery Power Supply (6V): https://www.sparkfun.com/products/9835
* 9g Micro Servo: https://www.adafruit.com/product/169
* 9g Continuous Rotation Servo: https://www.adafruit.com/product/2442
* 2 Small Geared DC Motors: https://www.sparkfun.com/products/13302
* Dual H Bridge: https://www.sparkfun.com/products/14451
* Bluetooth Module (Adafruit BLE): https://www.adafruit.com/product/2479
* Ultrasonic Sensor: https://www.sparkfun.com/products/15569
* Push button: https://www.sparkfun.com/products/97
* Resistor, 1000 ohm: https://www.sparkfun.com/products/14492
* Lots of wires: https://www.sparkfun.com/products/124

![Parts](https://cdn.discordapp.com/attachments/847123686753435722/971594960379981824/Screenshot_2022-05-04_at_10.10.04_PM.png)

**Non Electronic:**

* Laser Cut Chassis 
* Bluefruit Connect Controller App
* A phone that can download the required app
* 3D Printed Food Dispenser 
* Laser Cut Dispenser Frame 
* Laser Cut toy wand frame 
* 3D Printed Gear
* 2 Robot Wheels 
* Wooden Dowel 
* String 

![Parts2](https://cdn.discordapp.com/attachments/847123686753435722/971596040551665734/Screenshot_2022-05-04_at_10.15.30_PM.png)
Due to the specific functionalities of the robot, custom mechanical parts needed to be fabricated. 

# Schematic and Connection Guide 

**Wiring**

![Wiring](https://cdn.discordapp.com/attachments/942215877074509874/971607337523625994/Screenshot_2022-05-04_at_10.59.31_PM.png)
We are using 2 external power supplies: 5V and 6V. 

**Ultrasonic and Bluetooth**

| Mbed | 5V Power | 6V Power | Ultrasonic Sensor | Bluetooth Module |
|------|----------|----------|-------------------|------------------|
| p6   |          |          | Trig              |                  |
| p7   |          |          | Echo              |                  |
|      |          | 6V (+)   | VCC               |                  |
|      |          | GND (-)  | GND               |                  |
| p27  |          |          |                   | TXO              |
| p28  |          |          |                   | RXI              |
|      | GND      |          |                   | CTS, GND         |
|      | 5V (+)   |          |                   | Vin              |

**Motors and Servos**

| Mbed | 5V Power | 6V Power | Micro Servo | Cont Servo | H Bridge  | Motor 1 | Motor 2 |
|------|----------|----------|-------------|------------|-----------|---------|---------|
|      |          | GND      | -           | -          | GND       |         |         |
|      | 5V (+)   |          |             |            | VCC, STBY |         |         |
|      |          | 6V (+)   | +           | +          | VM        |         |         |
| p21  |          |          | s           |            |           |         |         |
| p22  |          |          |             | s          |           |         |         |
| p17  |          |          |             |            | AIN1      |         |         |
| p18  |          |          |             |            | AIN2      |         |         |
| p25  |          |          |             |            | PWMA      |         |         |
| p15  |          |          |             |            | BIN2      |         |         |
| p16  |          |          |             |            | BIN1      |         |         |
| p24  |          |          |             |            | PWMB      |         |         |
|      |          |          |             |            | AO1       | +       |         |
|      |          |          |             |            | AO2       | -       |         |
|      |          |          |             |            | BO1       |         | +       |
|      |          |          |             |            | BO2       |         | -       |

# Source Code 
**External mbed Libraries Used:**
* rtos: https://os.mbed.com/handbook/RTOS
* Servo: https://os.mbed.com/cookbook/Servo
* ultrasonic: https://os.mbed.com/users/ejteb/code/HC_SR04_Ultrasonic_Library/
* Motor: https://os.mbed.com/cookbook/Motor

**Code Breakdown:**

The following code controls the robot's main input and output features. The code uses a bluetooth module as user input and an ultrasonic sensor to make decisions based on environmental input. 

It's main features include: 
* Motor control to allow the robot to move 
* A feather toy that is controlled by a servo 
* A food dispenser controlled by a continuous servo 

The code has been designed so the robot has two main modes: A **Bluetooth Controlled Manual Mode** and an **Autonomous "Hands Off" Mode**. 

Bluetooth Robot Controls:
- Robot Movement Control 
-- Through the up, down, left, right arrows
- Feather toy control
-- Through the [1] and [2] buttons
- Food dispenser control
 -- Through the [3] button
- Activating Autonomous Control
 -- Through the [4] button

![Bluetooth Visual Control](https://cdn.discordapp.com/attachments/406633792426475533/971563218273185902/unknown.png)

The autonomous mode has randomised feather toy play, periodic food dispensing and obstacle detection while moving through the ultrasonic sensor. 

**The complete source code can be found at this link:**

https://github.com/sabeen-l/ECE-4180-Final-Project/blob/main/main.cpp

# Future Direction 

In the future additional visual and audio interactions could be added by using a LCD screen and speaker. This would add more variety to types of interactions with cat. 

Currently the robot has a bluetooth mode for short range manual control and an autonomous mode; however, it does not allow the owner to use the robot when away from home. Remote control could be implemented through a webpage so cat owner can control robot from outside of the cat’s vicinity/home. This can be done using a raspberry pi instead of the mbed. Additionally a raspberry pi camera could be used to stream the cat's reactions to remote interactions for the owner to see. 

![Camera](https://cdn.sparkfun.com//assets/parts/1/2/2/2/7/14272-Action-01.jpg)
