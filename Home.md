# Socrate

This wiki is about Socrate, an experiment to use neural network in home automation. My idea is to have an house that learns the human behaviour and helps with few or no written logic.
The idea is listen to MQTT events and try to guess what the users will do as next step. Initially Socrate has no idea about the "next step", so it randomly will try some solution. The users can void the solution proposed by the IA simply acting against it, for example, if you switch on the light in the bed room and Socrate will switch off the light in the hallway, you can switch on this last one and Socrate will learn that in this case its action was not a great idea.  
It's easy to say but is rather complex to do in the real world.

# Setting up the system

You need: 
* 1 raspberry for homebridge ( at least version 3 ) 
* 1 raspberry as hub other passive sensors with no logic ( if you have )  
* 1 iPhone or iPad
* Some smart devices with MQTT support
* a bunch of passive devices ( if you have ) 

I need homebridge because I want to listen all the events from the smart devices. Apple's Home application is simply a frontend to complex system. All my devices are under the Homebridge software. Using this solution I'm able to use cheap devices and can build a vendor independent solution.
I'm using Linux on the RPIs. 


https://developer.apple.com/videos/play/wwdc2018/231/
