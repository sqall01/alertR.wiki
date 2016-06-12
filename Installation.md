# Installation

In this document the installation process of an alertR instance is described.


<a name="installing_alertr"/>
# Installing alertR

Before you try to install an alertR system, please read the [Infrastructure](Infrastructure) article to see how the alertR system looks like and to learn the basic terminology that is used by alertR.


<a name="installing_alertr_install"/>
## How to install an alertR instance?

Since version 0.225, alertR brings its own installation script. It can be used to download an arbitrary alertR instance from this repository. The whole installation process is divided into five steps:

* Download the alertR install script from the repository ([alertRinstall.py](https://github.com/sqall01/alertR/blob/master/alertRinstaller.py)).

* Install the needed dependencies for the alertR instance you want to download. For this you can list all available alertR instances by executing "python alertRinstaller.py -l". This will give you a list of dependencies that have to be satisfied before the chosen alertR instance can be installed.

* Download the chosen alertR instance with the install script. This is done by executing "python alertRinstaller.py -i &lt;chosen alertR instance&gt; -t &lt;target directory&gt;". For example, if you want to install the "alertR Sensor Client Ping" to the directory "/home/alertr/client/ping" you have to execute "python alertRinstaller.py -i sensorClientPing -t /home/alertr/client/ping". Follow any further instructions given by the installation script.

* Configure the downloaded alertR instance. All configuration files are located in the "config/" directory of the alertR instance. A template configuration file with detailed comments will explain you how to configure the alertR instance. Check the tutorials (like the [Server Tutorial](Tutorial - Server)) for a more detailed description how to set up an alertR system. Since not all tutorials are finished yet, you can also check out the old [Example Configuration](Example-Configuration) file that holds configuration notes for the Version 0.300.

* Optionally, you can use the provided init.d script to start the downloaded alertR instance during boot time. Otherwise, you have to manually start the alertR instance after any start up of the computer.