# Demo
Playfield video demo:

[![Playfield Pinball Demo](https://github.com/Epsilon391/ECE484_Individual_Project_Playfield/assets/85028735/18e1ed43-aa07-4df1-a125-10f774838ada)](https://www.youtube.com/watch?v=9-XhSWF7SJQ)

Full video demo of our pinball project: 

[![Full Pinball Demo](https://img.youtube.com/vi/GZzr6mekYbU/0.jpg)](https://youtube.com/watch/?v=GZzr6mekYbU)

[Full GitHub Repo](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/wiki)

# Overview
This project is part of a group effort to improve a cardboard pinball machine. This portion focuses on making the playfield more interesting by adding a path and sensors. An Arduino will be used to read the sensors, and it will use I2C to communicate the resulting score and which sensors were triggered. The player is given 3 lives, and they have to score as many points as possible.

# Wiring and Design
TinkerCad Wiring

![image](https://github.com/Epsilon391/ECE484_Individual_Project_Playfield/assets/85028735/70a9dfd3-2c5f-4255-8fba-3b6a6b0c7c59)

There are four IR sensors, each for detecting the ball's position on the playfield. The A5 and A4 wires are connected to the scoreboard Arduino to communicate the score and type of sensors that have been triggered. The code loaded on the left Arduino is called IR_playfield.ino, and the right Arduino is the destination of the I2C communication. 

![image](https://github.com/Epsilon391/ECE484_Individual_Project_Playfield/assets/85028735/7ef4a975-bd19-4aa8-b5b7-3a477fa60cdb)

There is a path consisting of two cardboard obstacles, of which the left one contains a sensor that can detect when the player hits the ball through the path. The sensor near the flippers detects when the ball goes down the center, meaning the player loses 1 of their 3 lives until they run out and the game is over. In both cases, the player is awarded 1 point each time a sensor is triggered. Each sensor uses its pin as a unique identifier so that the game can differentiate between them.

![image](https://github.com/Epsilon391/ECE484_Individual_Project_Playfield/assets/85028735/523ca3f3-3641-4b5c-bbac-dc3c8633f0d9)

The two sensors near the holes detect when the user successfully hit the ball into the hole. The sensor at the top awards 1 point when triggered, but since the one at the bottom is more blocked by the obstacles, it awards 2 points.

# Difference from Proposal and Challenges Encountered
The proposal mentions the addition of a servo to block the holes, additional holes, and a servo near the plunger to make the plunger more interesting. These would be good additions to the game, but the logistics were difficult. Communication using I2C and getting the IR sensors to read consistently took a lot longer than anticipated. As a result, I ran out of time to add these other ideas. The main issue is that the IR sensors are being used to read a ball, which is a shape that reflects the IR waves very well. This means it is a lot easier to detect the surrounding cardboard, yielding a lot of false positives when sensitivity is increased or a lot of false negatives if decreased. In order to fix this, the back of the box was cut so that the sensors on the bottom would be able to have increased sensitivity. The sensor in the path was positioned so it would not hit the right path's cardboard. The game over sensor used a small cardboard path to force the ball towards the sensor, and the bottom half was cut so that it could still guide the ball without reflecting the IR wave. These unique solutions made the IR sensors a viable detection method for our design.

# References
* [Implementing I2C Protocol for Arduino](https://docs.arduino.cc/learn/communication/wire/)