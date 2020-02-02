# One language, please

The fact is that homebridge in written in NodeJS, the same applies to its plugin. I'm good in Python but NodeJS is faster and looks more like C code. So on raspberry PI it is a good choice.

https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/node-python3.html

The first thing that is required to build the systems are the Data, so I need to collect all the events from SonOFFs and save them into a database. I collect the events in a big table called "event" and the telemetry messages are stored unpacked inside the "Telemetry" table.

My telemetry period set in Tasmota firmware is 60 seconds. These are data are good to understand if and when outages happens, when they happen you are loosing info and control over the system.
