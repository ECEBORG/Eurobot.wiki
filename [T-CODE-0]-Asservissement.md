# Asservissement
## Problematic
Many factors can disturb(uneven surfaces, usury of the wheels...) the final position and angle where we want the robot to be. That's why we need some kind of "feedback" from the actual position of the robot. Which means that we tell it to move to coordinate XY, and then we measure the actual position (using encoders) to determine what adjustments we need to make. For this we defined an interuption that happens with a frequency of 200Hz.It is during this interuption that the 

## Materials
For the base of the robot we used 2 wheels located is the middle of the robot and two external coding wheels linked to 
 2 encoder. The encoder we used are AMT102 [Datasheet](https://www.cui.com/product/resource/amt10.pdf). They are modular incremental encoder that are used when the the rotary movement. they are u The coding wheels are separated from the wheels because the wheels may slip and than the measured position may be wrong.

![Représentation de la base roulante](http://cubot.fr/wp-content/uploads/2018/05/Asserv_chap1_img04.jpg)

The Quadrature Encoder Interface (QEI) module provides the interface to incremental encoders for obtaining  mechanical  position  data. We used the QEI library located is the files QEI.cpp and QEI.h. These files are taken from [here](https://os.mbed.com/users/aberk/code/QEI/), in open source.
##  The position control is really important and should be a priority.
The code used to calculate the position is located inside "motionCtrl" and especially in the method "update_Pos()". The code is fairly short and is well explained [here](http://cubot.fr/ateliers/asservissement/chap-2/) 
## After implementing the position we will need to adjust the value given to the motors
1. First we need to calculate the distance between the current location and the location we want to go.Then we need to calculate the angle between the wheel axis and the line between our current position and the intended position as shown in the schema below.
this calculation is done in motionCtrl in the method "DefineDistCap()". "Cap" is the angle and "Dist" is the distance.

2. Finally, we need to calculate the value to give to the motors.This action is done in the method "Compute_PID()" to do that we use the "compute()" method located in the PID class. There is two different PID the one used to the influence of "Dist" in the value and the other to calculate the "Cap" value. 
3. We than cap the value between the min value of the PWM the motor can work with and the maximum one.After that we change the value of the motors.
