infrastructure - basics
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

The image above shows some examples for what a sensor can be. For example it can be a window/door alarm switch which will trigger when the window/door is opened. The door bell can be a sensor which triggers when someone rings the bell at your door. But not only hardware events can be sensors. A simple ping can be a sensor for alertR. With it you can test if a server is up (or your Internet connection). Also a script which tests a service of yours can be a sensor. Like said above, there is no limitation of what a sensor can be as long as it can be abstracted to triggered/not triggered.


alert
------

The _alert_ client is a client that gets informed by the server if a sensor has triggered and an alarm should be raised. It can be seen as the "executer" of alertR. The client can have one or more alerts that it can activate. An alert can be anything from a Raspberry Pi GPIO which is set to high and turns on a siren to making a call via an Asterisk server.

In the image above there are some examples for alerts. A D-Bus notification can be an alert for example. When someone rings at your door you can get a notification message on your PC via D-Bus that the door bell has ringed. The same goes for a XBMC (or now Kodi) notification. Also a movie or music that is played on XBMC can be paused when someone is at your door. Also a webcam stream can be shown via picture in picture on a XBMC system when someone rings at your door bell or a motion sensor has triggered. Again, as long as it can work with the triggered/not triggered abstraction it can be used by alertR.


manager
------

The _manager_ client is a client that gets informed about the state of the alertR system. It is used to give an overview about the current state of the alerting system and all its sensors. Also the client is used to switch the activation state the alerting system.

Again the image above shows some examples for a _manager_ client. A web access portal can be a manager client. A website shows the state of the alerting system for example for mobile devices like an Android phone and alertR can be activated/deactivated via the website. Or another example for a useful manager client for an home alarm system with alertR can be a client with a PIN keypad. This client allows the user to activate/deactivate the alarm system after the correct PIN has been entered on the keypad. Or for Linux PCs a small console manager client can give an overview about the current state of the alerting system.


infrastructure - details
======

foo