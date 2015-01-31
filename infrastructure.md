general
======

alertR uses a client/server based infrastructure. The server contains all the logic and is informed by the clients of the state of the sensors. When a sensor is triggered, the server decides what to do next.

The general infrastructure is shown in the following image:

![alertR infrastructure basic](https://github.com/sqall01/alertR/blob/master/docs/alertR_infrastructure_basic.jpg)

At the moment there are 3 types of clients in a general alertR infrastructure:
* sensor
* alert
* manager


sensor
------

The _sensor_ client is a client that manages one or more sensors. The sensor can be anything from a Raspberry Pi GPIO pin to a command that is executed and its result is checked. It does not matter. Important for alertR is that the sensor can be abstracted to either be a 1 (triggered) or a 0 (not triggered). When the sensor can be put into these states, it can be used by alertR (for example an incoming phone call which can be triggered via an Asterisk server). 

To keep the server as simple as possible the _sensor_ client has to decide if the sensor has triggered or not. This means that the server only gets the information about a triggered/not triggered sensor and not the details about the sensor state like temperature values or what ever the sensor observes.

The image above shows some examples for what a sensor can be. For example it can be a window/door alarm switch which will trigger when the window/door is opened. The door bell can be a sensor which triggers when someone rings the bell at your door. But not only hardware events can be sensors. A simple ping can be a sensor for alertR. With it you can test if a server is up (or your internet connection). Also a script which tests a service of yours can be a sensor. Like said above, there is no limitation of what a sensor can be, as long as it can be abstracted to triggered/not triggered.


alert
------

The "alert" client is a client that gets informed by the server if a sensor has triggered and an alarm should be raised. The client can have one or more alerts it can activate. An alert it activates can be anything from a Raspberry Pi GPIO which is set to high and turns on a siren to making a call via an Asterisk server.

Alerts are categorized in so called "alert levels". The server will only inform alert clients about a triggered sensor when they are in the same alert level.


manager
------

The "manager" client is a client that gets informed about the state of the alerting system. It is used to give an overview about the current state of the alerting system and all its sensors. Also the client is used to activate or deactivate the alerting system.