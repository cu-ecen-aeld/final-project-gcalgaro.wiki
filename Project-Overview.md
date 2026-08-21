# Overview
For my final project, I will be implementing a simple controller app that takes in hardware inputs (in this case, from a joystick) and converts the signals to control a servo motor. The app will be deployed to a buildroot image on a Raspberry Pi 3B+, and it will feature functionalities that we have gone over throughout the course series (daemonization, makefiles, rootfs overlays, data logging, etc.). The build will also feature an LCD screen for data display.

![hardwaremap](https://github.com/cu-ecen-aeld/final-project-gcalgaro/blob/main/hardwaremap2.png)

# Target Build System
I am using buildroot for my final project, configured to target an ARM64-based architecture for a Raspberry Pi 3B+.

# Hardware Platform
I am using a Raspberry Pi 3B+ for my hardware platform. Additionally, I am also implementing some other hardware components from the [Freenove Starter Kit (FNK0020)](https://store.freenove.com/products/fnk0020), such as the included joystick, ADC, servo, and LCD screen.

The hardware is sourced by myself.

# Open Source Projects Used
As mentioned above, I will be utilizing hardware from the publicly available [Freenove Starter Kit, PN FNK0020](https://store.freenove.com/products/fnk0020). I will also be implementing some of the open source dependency files that are recommended with using this kit.

# Previously Discussed Content
 I am using the code base for Assignment 5 Part 2 as my starting point, as it uses a solid base configuration of buildroot. I will also be utilizing log writing logic and components, makefiles, daemonization and rootfs overlays.

# New Content
New to the project will be implementing real-time GPIO with the Raspberry Pi. Although we have touched on the topic of real-time inputs/outputs briefly in class, we have not had to implement this functionality in past assignments.

# Shared Material
N/A.

# Source Code Organization
Buildroot or Yocto Repository will be hosted in the Final Project repo [here](https://github.com/cu-ecen-aeld/final-project-gcalgaro).

ControllerApp code will be hosted in a repository [here](https://github.com/gcalgaro/ControllerApp).

# Group Overview
N/A. Completing the project on my own.

# Schedule Page
The project schedule page can be found [here](https://github.com/cu-ecen-aeld/final-project-gcalgaro/wiki/Final-Project-Assignment-Schedule-Page).

# Student Video Demo
Click [here](https://github.com/cu-ecen-aeld/final-project-gcalgaro/wiki/Gino's-Final-Project-Video) to view the Final Project Video Demo page.