# Overview
This page provides an overview of Gino's contribution to the AESD Final Project

# Video Outline

[![Watch the video](https://github.com/cu-ecen-aeld/final-project-gcalgaro/blob/main/Screenshot%202026-08-21%20221841.png)](https://drive.google.com/file/d/1vO2A_jbzsip1TMfYoHcO1ZS13Pe29uzv/view?usp=drive_link)

Link to video [here](https://drive.google.com/file/d/1vO2A_jbzsip1TMfYoHcO1ZS13Pe29uzv/view?usp=drive_link).

The video demonstrates:
* General Overview and Purpose
* Initial ControllerApp simulation without hardware inputs
* Development of hardware integration
* Final build with Raspberry Pi utilizing buildroot image

## Challenges
My most difficult challenges when implementing this project were:
* Using a Raspberry Pi directly as a development host. Because my project was heavily reliant on physical hardware, I had to develop my code directly on the Raspberry Pi for the majority of my project implementation. I ran into several random hardware shutdowns, long load times, and slow internet connectivity due to the limitations of the Pi hardware. This led to many delays that set me back on my implementation.
* Dealing with the SD card image deployment. I'm still not exactly sure what happened, but running the `dd` command on my Linux development host somehow corrupted my main boot partition (I likely targeted the wrong device with the command). I was able to log back into my workstation via recovery mode, but now I still need to figure out how to repair my filesystem.
* Implementing my project with the `WiringPi` library. The [Freenove FNK0020](https://store.freenove.com/products/fnk0020) relies heavily on this library for communicating to hardware via the GPIO pins; however, the library has been deprecated for a while now and has since been removed from the core buildroot deployment. There are traces of the library in the legacy options, but there is no way to actually add the library back in by using `menuconfig`. I had to manually create configs and definition files in order to have buildroot add the library to my deployed image and implement my hardware solution.
* Dealing with real-time hardware inputs + delays. I spent a lot of time attempting to correct random jitters with my servo motor when running the `ControllerApp` on the Pi. I ended up having to pull out my Digital Oscilloscope to probe the PWM signal that the servo relies on, and when I did, I could see that the PWM signal itself was experiencing random jitters, which would then cause the servo motor to respond accordingly. After a long while of troubleshooting, I finally discovered that a single `printf` statement in my execution loop was causing enough of an interrupt to the hardware to affect the PWM signal during each loop pass. Deleting this `printf` statement solved my issues and I was able to get a relatively clean signal to propagate to the servo. Additionally, I had to spend a considerable amount of time to find the best sleep delay between loop cycles (`10ms`) to get the best servo response behavior.

## Lessons Learned
The most important topics I learned from this project were:
* Always research your development packages _**before**_ coding your implementation. I could have saved myself a lot of headaches had I researched `WiringPi` support with buildroot before I went ahead and coded my project by using it. If I would have researched more, I could have discovered the `libgpiod` library and used it instead. Although this library is quite different from `WiringPi`, the task of implementing GPIO pins would have been taken care of and natively supported by buildroot from the get-go.
* Make sure to thoroughly check your buildroot configs before kicking off a build. For one of my development builds, I had missed that the image was configured for an `i386` deployment instead of `AARCH64`. This was just one example of a buildroot build that ended up being a waste of time due to simply not double-checking my configuration.