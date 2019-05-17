# Background

### Objective

The goal of this project was to create a smart weightlifting belt that could improve weightlifting performance and safety for the user. Documentation and the setup process for the project can be found below. A demo of the device's application in performing squats and deadlifts is included as well.

### Background Information

**The Problem**

One of the main problems associated with heavy lifts such as deadlifts, cleans, squats, and snatches is the strain these exercises put on the lifter's back. While these exercises are part of a healthy work out routine, they are particularly stressful on the joints and soft tissue of the spine. Increased strain over long periods of time can lead to serious health conditions such as Arthritis and herniated disks. This strain can becaused by a variety of factors such as posture, stance, over lifting, and high weightloads, but a common symptom of all of these is incorrect form and twisting of the body in an unnatural motion that differs from the recommended weightlifting moment. Weightlifting belts have long been a solution to this issue, but they do not completely eliminate improper flexing of the back. 


**MPU6050**

The main chip chosen for this project was the MPU6050 sensor. The MPU6050 can sense motion on 6-axes with its 3-axis Accelerometer and 3 Axis Gyroscope. There is also a built-in Digital Motion Processor for reading motion data and a Temperature sensor that can be used to calculate Drift in certain applications.

<p align="center">
<img src="https://github.com/RossC3/ECE387_Midterm/blob/master/MPU6050.png">
</p>

<p align="center">
MPU 6050 Module Courtesy of Fritzing
</p>

Important Pins

* VCC: 5V DC Power Supply Pin
* GND: Ground Pin
* SDA: Serial Data Pin
* SCL: Serial Clock Pin
* XDA: Serial Data Pin pass-through for other I2C devices
* XCL: Serial Clock Pin pass-through for other I2C devices



# Design Description and User's Guide

### Hardware

For this project, the Raspberry Pi was chosen because of previous experience and the ability to create a simple graphic user interface for testing and an application. For early attempts at building the belt and testing the model used was a Raspberry Pi 3 B+, with the final prototype using a Raspberry Pi Zero W. Testing was done on the more robust Pi 3 due to it's higher clock speed which helped improve developer experience while tinkering with code and finetuning the belt. While the majority of the belts abilities come from its software's use of the MPU 6050 Accelerometer and Gyroscope, 3.3 V haptic feedback motors used commonly in mobile phones were incorporated into the final product as a warning for the user that their motion is unnatural.

# Results

# Helpful Resources

# References

https://www.spine-health.com/conditions/sports-and-spine-injuries/bodybuilding-weightlifting-and-back-pain