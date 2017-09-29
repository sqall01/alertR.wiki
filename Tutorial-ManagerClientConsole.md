# Tutorial - alertR Manager Client Console

In this document a tutorial for the version 0.500 is given.


# Table of Contents
[Tutorial](#tutorial)
* [Installation](#tutorial_installation)
* [Configuration](#tutorial_configuration)
  * [Certificate](#tutorial_configuration_cert)
  * [User Credentials](#tutorial_configuration_usercreds)
  * [Configuration File](#tutorial_configuration_configfile)
    * [General](#tutorial_configuration_configfile_general)
    * [SMTP](#tutorial_configuration_configfile_smtp)
    * [Update](#tutorial_configuration_configfile_update)
    * [Manager](#tutorial_configuration_configfile_manager)
  * [Starting the Client](#tutorial_configuration_starting)
* [Troubleshooting](#tutorial_troubleshooting)


<a name="tutorial"/>

# Tutorial

This tutorial describes the basic configuration of the alertR Manager Client Console. It can be used as foundation to develop an own alertR system setup. This tutorial assumes you have set up the alertR Server according to the provided [Server Tutorial](Tutorial-Server).

The client is described as the following by the installation:

```bash

sqall@towel:~$ python alertRinstaller.py -l

[...]
alertR Manager Client Console
-----------------------------
Instance:
managerClientConsole

Type:
manager

Version:
0.400-1

Dependencies:
1: urwid (pip packet: urwid) (lowest version: 1.1.1)

Description:
This client is a manager client for the alert system. It shows the current state of all sensors, the sensor and alert clients and if the alert system is activated or not.
[...]

```


<a name="tutorial_installation"/>

## Installation

In order to install the alertR Manager Client Console, we first have to fulfill all prerequisites. On a Debian/Ubuntu Linux you can install everything with the following commands:

```bash

root@towel:/home/sqall# apt-get install python-pip

root@towel:/home/sqall# pip install urwid

```

Afterwards you can use the installation script provided by alertR to install the client.

```bash

sqall@towel:~$ wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

sqall@towel:~$ mkdir managerClientConsole

sqall@towel:~$ python alertRinstaller.py -i managerClientConsole -t ./managerClientConsole/

```


<a name="tutorial_configuration"/>

## Configuration

The following describes the configuration of the alertR Manager Client Console. It shows a basic configuration that can be used as a template for own installations.


<a name="tutorial_configuration_cert"/>

### Certificate

For security reasons, the alertR system enforces a TLS connection. During the [installation of the alertR server](Tutorial-Server#tutorial_configuration_cert), you created a certificate file with the name _alertr_server.crt_. This file is needed by the client in order to verify the connection. Please copy it to the host you are installing this client on. This tutorial assumes that you have stored the certificate file in the following location: _/home/sqall/managerClientConsole/config/alertr_server.crt_.


<a name="tutorial_configuration_usercreds"/>

### User Credentials

The client has to authenticate itself before it can work with the server. Therefore, we need to set up user credentials on the alertR server for this client. We add the following line to the server user credentials file _/home/alertr/server/config/users.csv_ (which was set up during the [server installation](Tutorial-Server#tutorial_configuration_usersfile).):

```bash

user_console, password_console, manager, managerClientConsole

```

Remember to restart the alertR server in order to activate the user credentials.


<a name="tutorial_configuration_configfile"/>

### Configuration File

Every alertR installation has a template configuration file with detailed comments that describe the functionality of each option. To use it as a draft, you can just copy the template file and modify your new configuration file.

```bash

sqall@towel:~/managerClientConsole/config$ cp config.xml.template config.xml

```

The configuration file itself is split into the following parts:

* General
* SMTP
* Update
* Manager

In this tutorial, we are going through each of these parts separately and describe why we configured it like that.


<a name="tutorial_configuration_configfile_general"/>

#### General

The _general_ section is used for options such as certificate file location. In our tutorial configuration, the section looks like this:

```xml

	<general>

		<log
			file="/home/sqall/managerClientConsole/config/logfile.log"
			level="INFO" />

		<server
			host="localhost"
			port="44556"
			caFile="/home/sqall/managerClientConsole/config/alertr_server.crt" />

		<client
			certificateRequired="False"
			certFile="/absolute/path/to/client.crt"
			keyFile="/absolute/path/to/client.key" />

		<credentials
			username="user_console"
			password="password_console" />

		<connection
			persistent="False" />

	</general>

```

Section _log_ is used to configure the log file setup. The _file_ attribute sets the location for the log file. Please note that this has to be the absolute path to the location. Make sure it exists and is writable by the user that starts the alertR client. Otherwise the client will not start. For example, the directory /var/log is usually only writable by the "root" user and users of the group "syslog". If you want the client log file in this directory, please create a sub-directory for the alertR client log file and set the correct permissions on it. The _level_ attribute sets the log level. Possible values are DEBUG, INFO, WARNING, ERROR, CRITICAL.

Section _server_ is used to configure the server connection setup. The _host_ and _port_ attribute sets the address and port of the alertR server. The port was previously configured in the [server configuration file](Tutorial-Server#tutorial_configuration_configfile_general). The address can either be a name that can be resolved by the DNS system or an IP address. The _caFile_ attribute sets the location of the certificate file that is used to authenticate the server (see [Certificate](#tutorial_configuration_cert)). Please make sure that the location is an absolute path to the file.

Section _client_ is used to configure the client connection setup. The _certificateRequired_ attribute determines if the client needs a certificate to connect to the server or not. The _certFile_ and _keyFile_ are used to determine the client certificate and key file. Since this tutorial is not using client certificates, we do not have to set sane values here.

Section _credentials_ is used to configure the login credentials of this client. The credentials were configured in a previous step of this [Tutorial](#tutorial_configuration_usercreds) and must be the same as in this configuration file.

Section _connection_ is used to configure the connection to the server. The _persistent_ attribute is used to configure if the connection to the server has to be persistent. This means that if the client disconnects, a sensorAlert is created by the server.


<a name="tutorial_configuration_configfile_smtp"/>

#### SMTP

The _smtp_ section is used for options that configure the used SMTP server. In our tutorial configuration, the section looks like this:

```xml

	<smtp>

		<general
			activated="True"
			fromAddr="managerClientConsole@alertr.de"
			toAddr="myalarmaddress@example.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>

```

Section _general_ is used to configure the basic options of the eMail notification. The eMail notification is used if problems on the alertR client occur that can not be solved (like connection problems). The _activated_ attribute determines if the eMail notification is activated or not. If it is deactivated, the rest of the options in the whole _smtp_ section are ignored. The _fromAddr_ attribute sets the used eMail address from which the eMail notification is sent. The _toAddr_ attribute determines the eMail address the notification is sent to.

Section _server_ is used to configure the SMTP server that is used to send the eMail notification. The _host_ attribute sets the address and the _port_ attribute sets the port of the used SMTP server. At the moment, only "127.0.0.1" is allowed as address and port 25. This means you have to set up a local SMTP server in order to send eMail notifications. Personally, I would suggest to set up a local Postfix SMTP server that can forward eMails like in this [Tutorial](https://easyengine.io/tutorials/linux/ubuntu-postfix-gmail-smtp/). Please note that the local SMTP server has to accept eMails from localhost without any authentication since it is not supported by alertR yet.


<a name="tutorial_configuration_configfile_update"/>

#### Update

The _update_ section is used for options such as update checking. In our tutorial configuration, the section looks like this:

```xml

	<update>

		<general
			activated="True"
			interval="86400"
			emailNotification="True" />

		<server
			host="raw.githubusercontent.com"
			port="443"
			location="/sqall01/alertR/master/"
			caFile="/etc/ssl/certs/DigiCert_High_Assurance_EV_Root_CA.pem" />

	</update>

```

Section _general_ is used to configure the update checking setup. The _activated_ attribute defines if the update checking should be activated. If it is activated, the alertR instance will check regularly the Internet repository if a new version is available. The _interval_ gives the seconds the alertR instance waits before checking for updates. The _emailNotification_ attribute determines if an eMail notification is sent when a new update is available. This only works, if the SMTP settings are configured.

Section _server_ is used to configure the remote update repository. Normally, the default configuration can be used here (which is this repository). The _host_ attribute gives the remote server location of the repository. The _port_ attribute gives the port on which the repository is reachable (alertR uses HTTPS for it). The _location_ attribute sets the location on the remote repository. The _caFile_ attribute gives the local location of the certificate that is used to verify the HTTPS connection. The default value is the location on Debain/Ubuntu distributions of the current certificate that is used by Github.


<a name="tutorial_configuration_configfile_manager"/>

#### Manager

The _manager_ section configures special options of this client. In our tutorial configuration, the section looks like this:

```xml

	<manager>

		<general
			description="Console Manager Towel" />

		<console
			timeShowSensorAlert="3600"
			maxCountShowSensorAlert="3"
			maxCountShowSensorsPerPage="6"
			maxCountShowAlertsPerPage="2"
			maxCountShowManagersPerPage="4"
			maxCountShowAlertLevelsPerPage="3" />

	</manager>

```

The context has two main sections: _general_ and _console_. The following describes the settings of each section.

Section _general_ is used to configure the basic manager settings. The _description_ attribute gives the description of this manager client.

Section _console_ is used to configure the graphical properties of the console. The _timeShowSensorAlert_ attribute sets the time in seconds that received sensorAlerts are displayed in a list before they are removed. The _maxCountShowSensorAlert_ attribute sets the number of shown sensorAlerts in the list before the oldest is removed. The _maxCountShowSensorsPerPage_, _maxCountShowAlertsPerPage_, _maxCountShowManagersPerPage_, and _maxCountShowAlertLevelsPerPage_ attributes sets the number of items (sensors, alerts, managers, and alertLevels) shown on a page.


<a name="tutorial_configuration_starting"/>

### Starting the Client

Since this client is used directly by the user, it has no autostart options. Just start the client directly.

```bash

sqall@towel:~/managerClientConsole$ ./alertRclient.py

```

The output should look something like this:

![manager console screenshot](pics/manager_console_screenshot.jpg)


<a name="tutorial_troubleshooting"/>

## Troubleshooting

If you experience problems, please check the log file first. If it is not helpful, change the log level to DEBUG and check again.

If you still have problems and do not know how to solve them, you can use the [Github Issues](https://github.com/sqall01/alertR/issues).