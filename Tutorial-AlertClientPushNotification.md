# Tutorial - alertR Alert Client Push Notification

In this document a tutorial for the version 0.500 is given.


# Table of Contents
[Tutorial](#tutorial)
* [Installation](#tutorial_installation)
* [Setup](#tutorial_setup)
* [Configuration](#tutorial_configuration)
  * [Certificate](#tutorial_configuration_cert)
  * [User Credentials](#tutorial_configuration_usercreds)
  * [AlertLevels](#tutorial_configuration_alert_levels)
  * [Message Templates](#tutorial_configuration_msgtemplates)
  * [Configuration File](#tutorial_configuration_configfile)
    * [General](#tutorial_configuration_configfile_general)
    * [SMTP](#tutorial_configuration_configfile_smtp)
    * [Update](#tutorial_configuration_configfile_update)
    * [Alerts](#tutorial_configuration_configfile_alerts)
  * [Android App](#tutorial_configuration_androidapp)
  * [Push Configuration Testing](#tutorial_configuration_pushtesting)
  * [Autostart](#tutorial_configuration_autostart)
    * [Init.d](#tutorial_configuration_autostart_initd)
    * [Systemd](#tutorial_configuration_autostart_systemd)
* [Troubleshooting](#tutorial_troubleshooting)


<a name="tutorial"/>
# Tutorial

This tutorial describes the basic configuration of the alertR Alert Client Push Notification. It can be used as foundation to develop an own alertR system setup. This tutorial assumes you have set up the alertR Server according to the provided [Server Tutorial](Tutorial-Server) and read the [Push Notification Service Description](Infrastructure#infrastructure_push).

The client is described as the following by the installation:

```bash

sqall@towel:~$ python alertRinstaller.py -l

[...]
alertR Alert Client Push Notification
----------------------------
Instance:
alertClientPushNotification

Type:
alert

Version:
0.500-0

Dependencies:
1: Crypto (pip packet: pycrypto) (lowest version: 2.6.1)

Description:
This client handles triggered sensor alerts and is written to send a push notification on the configured channel when it receives a sensor alert. It needs an account at https://alertr.de and the receiving devices to have the alertR app installed. For each alert you configure, you can customize the message content by using template files. Special keywords will be replaced by information about the received sensor alert.
[...]

```


<a name="tutorial_installation"/>
## Installation

In order to install the alertR Alert Client Push Notification, we first have to fulfill all prerequisites. On a Debian/Ubuntu Linux you can install everything with the following commands:

```bash

root@towel:/home/sqall# apt-get install python-pip

root@towel:/home/sqall# pip install pycrypto

```

It is always a good idea to have an own user for a daemon. Therefore, we create a user that runs the alertR Alert Client Push Notification called "alertr":

```bash

root@towel:/home/sqall# adduser --disabled-password alertr
Adding user `alertr' ...
Adding new group `alertr' (1002) ...
Adding new user `alertr' (1002) with group `alertr' ...
Creating home directory `/home/alertr' ...
Copying files from `/etc/skel' ...
Changing the user information for alertr
Enter the new value, or press ENTER for the default
    Full Name []:
    Room Number []:
    Work Phone []:
    Home Phone []:
    Other []:
Is the information correct? [Y/n] y

```

To switch into this user in the terminal you can use the following command:

```bash

root@towel:/home/sqall# su alertr

```

Please note that this is only possible as root user. If you are trying this command as another user you will get a password prompt for the user alertr, which does not have a password.

Afterwards you can use the installation script provided by alertR to install the client.

```bash

alertr@towel:~$ wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

alertr@towel:~$ mkdir alertClientPushNotification

alertr@towel:~$ python alertRinstaller.py -i alertClientPushNotification -t ./alertClientPushNotification/

```


<a name="tutorial_setup"/>
## Setup

This tutorial uses the alertR push notification service. In order to use it, you have to register an account at [alertr.de](https://alertr.de). Without the account, you can not use this service.


<a name="tutorial_configuration"/>
## Configuration

The following describes the configuration of the alertR Alert Client Push Notification. It shows a basic configuration that can be used as a template for own installations.


<a name="tutorial_configuration_cert"/>
### Certificate

For security reasons, the alertR system enforces a TLS connection. During the [installation of the alertR server](Tutorial-Server#tutorial_configuration_cert), you created a certificate file with the name _alertr_server.crt_. This file is needed by the client in order to verify the connection. Please copy it to the host you are installing this client on. This tutorial assumes that you have stored the certificate file in the following location: _/home/alertr/alertClientPushNotification/config/alertr_server.crt_.


<a name="tutorial_configuration_usercreds"/>
### User Credentials

The client has to authenticate itself before it can work with the server. Therefore, we need to set up user credentials on the alertR server for this client. We add the following line to the server user credentials file _/home/alertr/server/config/users.csv_ (which was set up during the [server installation](Tutorial-Server#tutorial_configuration_usersfile).):

```bash

user_alert_push, password_alert_push, alert, alertClientPushNotification

```

Remember to restart the alertR server in order to activate the user credentials.


<a name="tutorial_configuration_alert_levels"/>
### AlertLevels

This tutorial assumes the alert levels configured in the [alertR Server tutorial](Tutorial-Server#tutorial_configuration_alert_levels). The client will use the following for its configuration:

| AlertLevel   | Name                | Functionality                         |
|:------------:|:-------------------:|:-------------------------------------:|
| 1            | Silent Notification | Used to silently notify the user.     |
| 2            | Urgent Notification | Used to "loudly" notify the user.     |

AlertLevel _1_ is used for sensors that trigger a sensorAlert, but not an urgent one. This alertLevel triggers always despite if the alarm system is activated or not.

AlertLevel _2_ is used for sensors that trigger urgent sensorAlerts, such as a break in attempt. These sensors should notify the user immediately and loudly at best.


<a name="tutorial_configuration_msgtemplates"/>
### Message Templates

This client sends notification messages to inform you about occurred sensor alerts. In order to give you the possibility to customize these messages, alertR uses template files. An example template file is given under "config/example_template.msg" of your client installation.

In this tutorial we use two message templates. In order to create them, we copy the example template file:

```bash

alertr@towel:~/alertClientPushNotification/config$ cp example_template.msg info_template.msg
alertr@towel:~/alertClientPushNotification/config$ cp example_template.msg alarm_template.msg

```

The "info_template.msg" looks like the following:

```bash

Following information sensor alert was received.

Sensor: $SENSORDESC$

Time: $TIMERECEIVED$

Sensor State: $STATE$

Sensor Message: $MESSAGE$

Sensor Data: $SENSORDATA$

Best,
alertR

```

The "alarm_template.msg" looks like the following:

```bash

Following alarm sensor alert was received.

Sensor: $SENSORDESC$

Time: $TIMERECEIVED$

Sensor State: $STATE$

Sensor Message: $MESSAGE$

Sensor Data: $SENSORDATA$

Best,
alertR

```

Keywords like "$TIMERECEIVED$" are replaced by the corresponding value of the received sensor alert. A complete list of keywords is given in the template file.


<a name="tutorial_configuration_configfile"/>
### Configuration File

Every alertR installation has a template configuration file with detailed comments that describe the functionality of each option. To use it as a draft, you can just copy the template file and modify your new configuration file.

```bash

alertr@towel:~/alertClientPushNotification/config$ cp config.xml.template config.xml

```

The configuration file itself is split into the following parts:

* General
* SMTP
* Update
* Alerts

In this tutorial, we are going through each of these parts separately and describe why we configured it like that.


<a name="tutorial_configuration_configfile_general"/>
#### General

The _general_ section is used for options such as certificate file location. In our tutorial configuration, the section looks like this:

```xml

	<general>

		<log
			file="/home/alertr/alertClientPushNotification/config/logfile.log"
			level="INFO" />

		<server
			host="localhost"
			port="44556"
			caFile="/home/alertr/alertClientPushNotification/config/alertr_server.crt" />

		<client
			certificateRequired="False"
			certFile="/absolute/path/to/client.crt"
			keyFile="/absolute/path/to/client.key" />

		<credentials
			username="user_alert_push"
			password="password_alert_push" />

		<connection
			persistent="True" />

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
			fromAddr="alertClientPushNotification@alertr.de"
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


<a name="tutorial_configuration_configfile_alerts"/>
#### Alerts

The _alerts_ section configures the alerts of this client. In our tutorial configuration, the section looks like this:

```xml

	<alerts
		username="alertr@alertr.de"
		password="<SECRET>" >

		<alert>

			<general
				id="0"
				description="Notify Normal Alarms" />

			<alertLevel>1</alertLevel>

			<push
				channel="normal_alarms_23534534"
				secret="MyComplicatedMsgSecret"
				subject="Info: $SENSORDESC$"
				templateFile="/home/alertr/alertClientPushNotification/config/info_template.msg" />

		</alert>

		<alert>

			<general
				id="1"
				description="Notify Important Alarms" />

			<alertLevel>2</alertLevel>

			<push
				channel="important_alarms_23534534"
				secret="MyComplicatedMsgSecret"
				subject="Alarm: $SENSORDESC$"
				templateFile="/home/alertr/alertClientPushNotification/config/alarm_template.msg" />

		</alert>

	</alerts>

```

First a basic setting has to be done that is used for each configured alert. In the _alerts_ section, the _username_ and _password_ attributes set the user credentials of your [alertr.de](https://alertr.de) account.

Each configured alert is set up in its own &lt;alert&gt;...&lt;/alert&gt; context. The context has three main sections: _general_, _alertLevel_ and _push_. The following describes the settings of each section.

Section _general_ is used to configure the basic alert settings. The _id_ attribute gives the local id of the configured alert. This id has to be unique for each alert of this client. Since we configure two alerts, we give them the id 0 and 1. The _description_ attribute gives a short description of the alert.

The _alertLevel_ sections set the alertLevel the alerts are triggered by. In our tutorial, one alert triggers by alertLevel 1 and one alert triggers by alertLevel 2.

Section _push_ configures the push notification alert settings. The _channel_ attribute sets the channel on which the notification is sent. This is used to give you the possibility to reach multiple Android devices at once. In order to avoid collisions with channels of other users, please use a cryptic channel name. For more detailed information about channels, please read the corresponding [wiki article](Infrastructure#infrastructure_push). In our tutorial, we use two channels. One for an more verbose information notification and one for an alarm notification. The _secret_ attribute sets the secret that is used to encrypt your notification for the end-to-end encryption. This is important to prevent other users (or the alertr.de push server or google services) to read your notifications. The same value has also to be configured on all your Android devices. The _subject_ attribute sets the subject of the notification. For the subject, you can also use keywords that are replaced by the corresponding values of the received sensor alert. In this tutorial, we use the keyword "$SENSORDESC$" which is replaced by the description of the sensor alert. For a complete list of keywords, please take a look at the "config/example_template.msg" of your client installation. The _templateFile_ sets the location of the message template that is used to create the message of the notification. In this tutorial, two different templates are used. Both template files were created earlier in this tutorial ([Message Templates](#tutorial_configuration_msgtemplates)).


<a name="tutorial_configuration_androidapp"/>
### Android App

In order to receive push notifications with your Android device, you have to install the [alertR app](https://play.google.com/store/apps/details?id=de.alertr.alertralarmnotification) from the Google Play Store. When it is installed, it has to be configured in order to receive your notifications. The settings menu looks like the following:

![Android App Settings](pics/android_app_settings.jpg)

In the _Channel_ setting, we configure all channels this Android device is listening to. It is a comma separated list of channels. Since we want to listen to two different channels, we use the following value:

```bash
normal_alarms_23534534, important_alarms_23534534

```

The _Shared Secret_ setting is used to decrypt the received notification. For this, we use the same secret we configured before in our alertR client installation:

```bash
MyComplicatedMsgSecret

```

The "Number of Notifications" setting sets the number of notifications that is stored on the Android app. In this tutorial, we set it to 100.

The "Enable Notifications" option sets if the Android app should display a notification. We enable this option in our tutorial.


<a name="tutorial_configuration_pushtesting"/>
### Push Configuration Testing

After the alertR client and the Android app are configured, we can send a test notification. For this, the alertR client provides a testing script that uses your alertR client configuration to send messages. The "testPushConfiguration.py" script is located in the installation directory of your installation. With the following command we can execute it:

```bash
alertr@towel:~/alertClientPushNotification$ python testPushConfiguration.py

```

After executing it, you should receive a test message for each channel you have configured.


<a name="tutorial_configuration_autostart"/>
### Autostart

If you want the alertR client to start automatically after a reboot of the host, you have to set it up. In this tutorial, I will give two examples on how to set up the autostart of the alertR client depending on your system using systemd or just init.d.


<a name="tutorial_configuration_autostart_initd"/>
#### Init.d

An init.d script is provided by the alertR installation. The only thing you have to do is to copy and configure it correctly. The following command copies it to the correct location, sets the permissions correctly and installs it:

```bash

root@towel:/home/alertr/alertClientPushNotification/init.d_example# cp alertRalertClientPushNotification.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRalertClientPushNotification.sh
root@towel:/etc/init.d# chmod 755 alertRalertClientPushNotification.sh

root@towel:/etc/init.d# update-rc.d alertRalertClientPushNotification.sh defaults
 Adding system startup for /etc/init.d/alertRalertClientPushNotification.sh ...
   /etc/rc0.d/K20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc1.d/K20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc6.d/K20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc2.d/S20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc3.d/S20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc4.d/S20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh
   /etc/rc5.d/S20alertRalertClientPushNotification.sh -> ../init.d/alertRalertClientPushNotification.sh

```

Next we have to configure the init.d script correctly. The following changes have to be made to the script:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/alertClientPushNotification/alertRclient.py
[...]

```

In order to work correctly, the alertR client has to be executable. With the following, we change the permissions of the alertR client:

```bash

alertr@towel:~/alertClientPushNotification$ chmod 755 alertRclient.py

```

To start the client as daemon, we can now execute:

```bash

root@towel:/home/alertr/alertClientPushNotification# /etc/init.d/alertRalertClientPushNotification.sh start

```

The log file of the client (it is created in the directory you have configured in the [General Section](#tutorial_configuration_configfile_general)) should now show the following:

```bash

[...]
08/20/2016 14:28:46 INFO: [alertRclient.py] Connecting to server.
08/20/2016 14:28:46 INFO: [alertRclient.py] Starting watchdog thread.
08/20/2016 14:28:46 INFO: [alertRclient.py] Initializing alerts.
08/20/2016 14:28:46 INFO: [alertRclient.py] Starting update check thread.
08/20/2016 14:28:46 INFO: [alertRclient.py] Client started.

```


<a name="tutorial_configuration_autostart_systemd"/>
#### Systemd

If your system uses systemd for its autostart, you have to configure the alertR client a bit different. Copying the template and setting permissions is still the same:

```bash

root@towel:/home/alertr/alertClientPushNotification/init.d_example# cp alertRalertClientPushNotification.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRalertClientPushNotification.sh
root@towel:/etc/init.d# chmod 755 alertRalertClientPushNotification.sh

```

Configuring the init.d script correctly is also the same:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/alertClientPushNotification/alertRclient.py
[...]

```

Now, systemd has to be configured. For this we copy the template service file to the correct location and install the service:

```bash

root@towel:/home/alertr/alertClientPushNotification/init.d_example# cp alertRalertClientPushNotification.service /etc/systemd/system/

root@towel:/home/alertr/alertClientPushNotification# systemctl enable alertRalertClientPushNotification.service

```

The alertR client can be started with the following command:

```bash

root@towel:/home/alertr/alertClientPushNotification# service alertRalertClientPushNotification.sh status

```

The log file of the client (it is created in the directory you have configured in the [General Section](#tutorial_configuration_configfile_general)) should now show the following:

```bash

[...]
08/20/2016 14:28:46 INFO: [alertRclient.py] Connecting to server.
08/20/2016 14:28:46 INFO: [alertRclient.py] Starting watchdog thread.
08/20/2016 14:28:46 INFO: [alertRclient.py] Initializing alerts.
08/20/2016 14:28:46 INFO: [alertRclient.py] Starting update check thread.
08/20/2016 14:28:46 INFO: [alertRclient.py] Client started.

```


<a name="tutorial_troubleshooting"/>
## Troubleshooting

If you experience problems, please check the log file first. If it is not helpful, change the log level to DEBUG and check again. If no error can be seen, please start the alertR client manually and check if an error occurs that is not printed into the log file. This can be done by just executing the alertR client as the user that it normally runs with.

```bash

alertr@towel:~/alertClientPushNotification$ ./alertRclient.py

```

If you still have problems and do not know how to solve them, you can use the [Github Issues](https://github.com/sqall01/alertR/issues).