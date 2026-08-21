# Overview
This page provide's an overview of Gino's contribution to the AESD Final Project

# Video Outline
Link to video [here]().

The video demonstrates:
* Initial ControllerApp simulation without hardware inputs
* ...
* ...

## Challenges
My most difficult challenges when implementing this project were:
* Using a Raspberry Pi directly as a development host. Because my project was heavily reliant on physical hardware, I had to develop my code directly on the Raspberry Pi for the majority of my project implementation. I ran into several random hardware shutdowns, long load times, and slow internet connectivity due to the limitations of the Pi hardware. This led to many delays that set me back on my implementation.
* Dealing with the SD card image deployment. I'm still not exactly sure what happened, but running the `dd` command on my Linux development host somehow corrupted my main boot partition (I likely targeted the wrong device with the command). I was able to log back into my workstation via recovery mode, but now I still need to figure out how to repair my filesystem.
* Implementing my project with the `WiringPi` library. The Freenove FNK0020 relies heavily on this library for communicating to hardware via the GPIO pins; however, the library has been deprecated for a while now and has since been removed from the core buildroot deployment. There are traces of the library in the legacy options, but there is no way to actually add the library back in by using `menuconfig`. I had to manually create configs and definition files in order to have buildroot add the library to my deployed image and implement my hardware solution.
* Dealing with real-time hardware inputs + delays. I spent a lot of time attempting to correct random jitters with my servo motor when running the `ControllerApp` on the Pi. I ended up having to pull out my Digital Oscilloscope to probe the PWM signal that the servo relies on, and when I did, I could see that the PWM signal itself was experiencing random jitters, which would then cause the servo motor to respond accordingly. After a long while of troubleshooting, I finally discovered that a single `printf` statement in my execution loop was causing enough of an interrupt to the hardware to affect the PWM signal during each loop pass. Deleting this `printf` statement solved my issues and I was able to get a relatively clean signal to propagate to the servo. Additionally, I had to spend a considerable amount of time to find the best sleep delay between loop cycles (`10ms`) to get the best servo response behavior.

## Lessons Learned
The most important topics I learned from this project were:
* ...
* ...
* ...