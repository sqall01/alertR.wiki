# Tutorial - AlertR Sensor Client iCalendar

(For version 1.000)

This tutorial describes the basic configuration of the AlertR Sensor Client iCalendar. It can be used as foundation to develop an own AlertR system setup. This tutorial assumes you have set up the AlertR Server according to the provided [Server Tutorial](Tutorial-Server).

# Table of Contents
* [Description](#description)
* [Installation](#tutorial_installation)
* [Setup](#tutorial_setup)
* [Configuration](#tutorial_configuration)
  * [Certificate](#tutorial_configuration_cert)
  * [User Credentials](#tutorial_configuration_usercreds)
  * [Alert Levels](#tutorial_configuration_alert_levels)
  * [Configuration File](#tutorial_configuration_configfile)
    * [General](#tutorial_configuration_configfile_general)
    * [SMTP](#tutorial_configuration_configfile_smtp)
    * [Update](#tutorial_configuration_configfile_update)
    * [Sensors](#tutorial_configuration_configfile_sensors)
  * [Autostart](#tutorial_configuration_autostart)
    * [Init.d](#tutorial_configuration_autostart_initd)
    * [Systemd](#tutorial_configuration_autostart_systemd)
* [Troubleshooting](#tutorial_troubleshooting)


## Description
<a name="description"/>

The client is described as the following by the installation:

```bash

sqall@towel:~$ ./alertRinstaller.py -l

[...]
AlertR Sensor Client iCalendar
------------------------------
Instance:
sensorClientICalendar

Type:
sensor

Version:
0.901-0

Dependencies:
1: requests (pip packet: requests) (lowest version: 2.20.0)
2: icalendar (pip packet: icalendar) (lowest version: 4.0.2)
3: dateutil (pip packet: python-dateutil) (lowest version: 2.7.3)
4: pytz (pip packet: pytz) (lowest version: 2019.3)

Description:
This client handles calendar services as a sensor. For this, reminders in this calendar are used to trigger sensor alerts. Every calendar service that gives the option to retrieve the calendar data as .ics file via an URL can be used with this sensor client. For example, you can combine this sensor client with your Google calendar to generate sensor alerts every time a reminder is triggered. These sensor alerts can then be instrumented by AlertR to perform a certain task (e.g., display a message on your Kodi media center setup). Furthermore, this allows you to generate a schedule in your calender which then trigger certain tasks in your AlertR system.
[...]

```


## Installation
<a name="tutorial_installation"/>

In order to install the AlertR Sensor Client iCalendar, we first have to fulfill all prerequisites. On a Debian/Ubuntu Linux you can install everything with the following commands:

```bash

root@towel:/home/sqall# apt-get install python3-pip

root@towel:/home/sqall# pip3 install requests icalendar python-dateutil pytz

```

It is always a good idea to have an own user for a daemon. Therefore, we create a user that runs the AlertR Sensor Client iCalendar called "alertr":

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

Afterwards, you can use the installation script provided by AlertR to install the client.

```bash

alertr@towel:~$ wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

alertr@towel:~$ mkdir sensorClientICalendar

alertr@towel:~$ chmod 755 alertRinstaller.py

alertr@towel:~$ ./alertRinstaller.py -i sensorClientICalendar -t ./sensorClientICalendar/

```


## Setup
<a name="tutorial_setup"/>

This tutorial connects your Google calendar to the AlertR system. This can be useful if you want to use reminder of your appointments as Sensor Alerts in your AlertR setup (for example, as simple notification). 

For this to work, you have to create a secret URL that allows to download your Google calendar as `.ics` file. Since the interface of the Google calendar might change in the future, [I only link to the corresponding Google article how to create it](https://support.google.com/calendar/answer/37648?hl=en#zippy=%2Cget-your-calendar-view-only).

The URL usually has the following form: `https://www.google.com/calendar/ical/my_gmail_account%40gmail.com/private-231d23bac23628bda11adac0d1238eb5/basic.ics`.

**IMPORTANT**: you should treat the URL with the same care as any of your passwords as it allows anyone to read your Google calendar.


## Configuration
<a name="tutorial_configuration"/>

The following describes the configuration of the AlertR Sensor Client iCalendar. It shows a basic configuration that can be used as a template for own installations.


### Certificate
<a name="tutorial_configuration_cert"/>

For security reasons, it is strongly recommended to use a TLS connection for your AlertR system. Hence, all tutorials will use TLS. However, for testing purposes AlertR gives you the option to disable TLS. If you do so, you have to disable it for the complete AlertR system.

During the [installation of the AlertR server](Tutorial-Server#tutorial_configuration_cert), you created a certificate file with the name `alertr_server.crt`. This file is needed by the client in order to verify the connection. Please copy it to the host you are installing this client on. This tutorial assumes that you have stored the certificate file in the following location: `/home/alertr/sensorClientICalendar/config/alertr_server.crt`.


### User Credentials
<a name="tutorial_configuration_usercreds"/>

The client has to authenticate itself before it can work with the server. Therefore, we need to set up user credentials on the AlertR server for this client. We execute the following command with the `manageUsers.py` script of the server which is located in the installation directory of the server (see [Users Management](Tutorial-Server#tutorial_configuration_usersfile) for further information):

```bash

alertr@towel:/home/alertr/server# ./manageUsers.py -a -u user_calendar -p password_calendar -t sensor -i sensorClientICalendar

Please make sure that the AlertR Server is not running while adding a user.
Otherwise it can lead to an inconsistent state and a corrupted database.
Are you sure to continue?
(y/n): y

```


### Alert Levels
<a name="tutorial_configuration_alert_levels"/>

This tutorial assumes the Alert Levels configured in the [AlertR Server tutorial](Tutorial-Server#tutorial_configuration_alert_levels). The client will use the following for its configuration:

| Alert Level  | Name                | Profiles               | Functionality                         |
|:------------:|:-------------------:|:----------------------:|:-------------------------------------:|
| 1            | Silent Notification | Activated, Deactivated | Used to silently notify the user.     |

Alert Level 1 is used for sensors that trigger a Sensor Alert, but not an urgent one. Since we want to use this client to show reminders, we only want a normal notification. This Alert Level is member of every System Profile and thus triggers always.


### Configuration File
<a name="tutorial_configuration_configfile"/>

Every AlertR installation has a template configuration file with detailed comments that describe the functionality of each option. To use it as a draft, you can just copy the template file and modify your new configuration file.

```bash

alertr@towel:~/sensorClientICalendar/config$ cp config.xml.template config.xml

alertr@towel:~/sensorClientICalendar/config$ chmod 700 config.xml

```

The configuration file itself is split into the following parts:

* General
* SMTP
* Update
* Sensors

In this tutorial, we are going through each of these parts separately and describe why we configured it like that.


#### General
<a name="tutorial_configuration_configfile_general"/>

The _general_ section is used for options such as certificate file location. In our tutorial configuration, the section looks like this:

```xml

    <general>

        <log
            file="./logfile.log"
            level="INFO" />

        <server
            host="localhost"
            port="44556" />

        <ssl
            enabled="True">

            <server
                caFile="./config/alertr_server.crt" />

            <client
                certificateRequired="False"
                certFile="/path/to/client.crt"
                keyFile="/path/to/client.key" />
        </ssl>

        <credentials
            username="user_calendar"
            password="password_calendar" />

        <connection
            persistent="True" />

    </general>

```

Section _log_ is used to configure the log file setup. The _file_ attribute sets the location for the log file. Make sure it exists and is writable by the user that starts the AlertR client. Otherwise the client will not start. For example, the directory /var/log is usually only writable by the "root" user and users of the group "syslog". If you want the client log file in this directory, please create a sub-directory for the AlertR client log file and set the correct permissions on it. The _level_ attribute sets the log level. Possible values are DEBUG, INFO, WARNING, ERROR, CRITICAL.

Section _server_ is used to configure the server connection setup. The _host_ and _port_ attribute sets the address and port of the AlertR server. The port was previously configured in the [server configuration file](Tutorial-Server#tutorial_configuration_configfile_general). The address can either be a name that can be resolved by the DNS system or an IP address.

Section _ssl_ is used to configure the TLS/SSL setup. The _enabled_ attributes gives you the option to disable or enable it. This setting has to be the same for your complete AlertR setup. It is strongly recommended to enable TLS/SSL and only disable it in a testing environment. In this tutorial, we enable TLS/SSL. The _caFile_ attribute in the _server_ section sets the location of the certificate file that is used to authenticate the server (see [Certificate](#tutorial_configuration_cert)). Section _client_ is used to configure the client connection setup. The _certificateRequired_ attribute determines if the client needs a certificate to connect to the server or not. The _certFile_ and _keyFile_ are used to determine the client certificate and key file. Since this tutorial is not using client certificates, we do not have to set sane values here.

Section _credentials_ is used to configure the login credentials of this client. The credentials were configured in a previous step of this [Tutorial](#tutorial_configuration_usercreds) and must be the same as in this configuration file.

Section _connection_ is used to configure the connection to the server. The _persistent_ attribute is used to configure if the connection to the server has to be persistent. This means that if the client disconnects, a Sensor Alert is created by the server.


#### SMTP
<a name="tutorial_configuration_configfile_smtp"/>

The _smtp_ section is used for options that configure the used SMTP server. In our tutorial configuration, the section looks like this:

```xml

    <smtp>

        <general
            activated="True"
            fromAddr="sensorClientICalendar@alertr.de"
            toAddr="myalarmaddress@example.org" />

        <server
            host="127.0.0.1"
            port="25" />

    </smtp>

```

Section _general_ is used to configure the basic options of the eMail notification. The eMail notification is used if problems on the AlertR client occur that can not be solved (like connection problems). The _activated_ attribute determines if the eMail notification is activated or not. If it is deactivated, the rest of the options in the whole _smtp_ section are ignored. The _fromAddr_ attribute sets the used eMail address from which the eMail notification is sent. The _toAddr_ attribute determines the eMail address the notification is sent to.

Section _server_ is used to configure the SMTP server that is used to send the eMail notification. The _host_ attribute sets the address and the _port_ attribute sets the port of the used SMTP server. At the moment, only "127.0.0.1" is allowed as address and port 25. This means you have to set up a local SMTP server in order to send eMail notifications. Personally, I would suggest to set up a local Postfix SMTP server that can forward eMails like in this [Tutorial](https://easyengine.io/tutorials/linux/ubuntu-postfix-gmail-smtp/). Please note that the local SMTP server has to accept eMails from localhost without any authentication since it is not supported by AlertR yet.


#### Update
<a name="tutorial_configuration_configfile_update"/>

The _update_ section is used to give the online repository for updates. In our tutorial configuration, the section looks like this:

```xml

    <update>

        <server
            url="https://raw.githubusercontent.com/sqall01/alertR/master/" />

    </update>

```

Section _server_ is used to configure the remote update repository. Normally, the default configuration can be used here (which is this repository). The _url_ attribute gives the remote server location of the repository. Only the `https` protocol is allowed here if you want to change it.


#### Sensors
<a name="tutorial_configuration_configfile_sensors"/>

The _sensors_ section configures the sensors of this client. In our tutorial configuration, the section looks like this:

```xml

    <sensors>

        <sensor>

            <general
                id="0"
                description="My Google Calendar"
                alertDelay="0"
                triggerAlert="True"
                triggerAlertNormal="False" />

            <alertLevel>1</alertLevel>

            <icalendar
                name="google_calendar"
                intervalFetch="1800"
                intervalProcess="10"
                location="https://www.google.com/calendar/ical/my_gmail_account%40gmail.com/private-231d23bac23628bda11adac0d1238eb5/basic.ics"
                htaccessAuth="NONE"
                htaccessUser=""
                htaccessPass="" />

        </sensor>

    </sensors>

```

Each configured sensor is set up in its own &lt;sensor&gt;...&lt;/sensor&gt; context. The context has three main sections: _general_, _alertLevel_ and _icalendar_. The following describes the settings of each section.

Section _general_ is used to configure the basic sensor settings. The _id_ attribute gives the local id of the configured sensor. This id has to be unique for each sensor of this client. Since we configure only one sensor, we give it the id 0. The _description_ attribute gives a short description of the sensor. The _alertDelay_ attribute sets how long in seconds the server has to wait until a Sensor Alert is triggered. Normally, this is set to 0 to immediate react on a Sensor Alert. But in some situations it might be necessary to react on a Sensor Alert after a certain time and not directly. For our tutorial sensors we set this value to 0. The _triggerAlert_ attribute sets if the sensor triggers a Sensor Alert with the state "triggered" and _triggerAlertNormal_ sets if the sensor triggers a Sensor Alert with the state "normal". The calendar sensor is only able to trigger a Sensor Alert for "triggered" states, hence we only configure it this way.

The _alertLevel_ sections set the Alert Level the sensor triggers. In our tutorial, the sensor triggers only Alert Level 1. But it is not limited to only one Alert Level. If another Alert Level should be triggered, an additional _alertLevel_ section is added with the corresponding Alert Level.

Section _icalendar_ configures the calendar sensor settings. The _name_ attribute sets the name of the calendar in the AlertR system. It is only used internally and can thus be set to anything descriptive you want. The _intervalFetch_ attributes configures the interval in seconds to fetch any updates from the calendar server. In our tutorial, we want to download an update every 30 minutes. The _intervalProcess_ attributes sets the interval in seconds in which the calendar data is processed. A shorter interval means that the delay of a Sensor Alert triggered by a reminder is shorter, but also means higher CPU load. For our purposes it is sufficient to process the calendar data every 30 seconds to trigger Sensor Alerts. The _location_ attribute configures the URL to the `.ics` file to download. In our tutorial, we use the Google calendar URL we created in our [setup section](#tutorial_setup). The _htaccessAuth_ attribute sets if HTTP authentication is needed. Possible values are "NONE" for no authentication, "BASIC" for basic web authentication, and "DIGEST" for digest web authentication. As no authentication is required to download your Google calendar with the created URL, we disable it in this tutorial. The _htaccessUser_ attribute configures the user name used for the web authentication and the _htaccessPass_ attributes sets the password for the authentication (which are not needed in this tutorial).


### Autostart
<a name="tutorial_configuration_autostart"/>

If you want the AlertR client to start automatically after a reboot of the host, you have to set it up. In this tutorial, I will give two examples on how to set up the autostart of the AlertR client depending on your system using systemd or just init.d.


#### Init.d
<a name="tutorial_configuration_autostart_initd"/>

An init.d script is provided by the AlertR installation. The only thing you have to do is to copy and configure it correctly. The following command copies it to the correct location, sets the permissions correctly and installs it:

```bash

root@towel:/home/alertr/sensorClientICalendar/init.d_example# cp alertRsensorICalendar.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRsensorICalendar.sh
root@towel:/etc/init.d# chmod 755 alertRsensorICalendar.sh

root@towel:/etc/init.d# update-rc.d alertRsensorICalendar.sh defaults
 Adding system startup for /etc/init.d/alertRsensorICalendar.sh ...
   /etc/rc0.d/K20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc1.d/K20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc6.d/K20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc2.d/S20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc3.d/S20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc4.d/S20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh
   /etc/rc5.d/S20alertRsensorICalendar.sh -> ../init.d/alertRsensorICalendar.sh

```

Next we have to configure the init.d script correctly. The following changes have to be made to the script:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/sensorClientICalendar/alertRclient.py
[...]

```

In order to work correctly, the AlertR client has to be executable. With the following, we change the permissions of the AlertR client:

```bash

alertr@towel:~/sensorClientICalendar$ chmod 755 alertRclient.py

```

To start the client as daemon, we can now execute:

```bash

root@towel:/home/alertr/sensorClientICalendar# /etc/init.d/alertRsensorICalendar.sh start

```

The log file of the client (it is created in the directory you have configured in the [General Section](#tutorial_configuration_configfile_general)) should now show the following:

```bash

[...]
07/23/2016 10:26:16 INFO: [alertRclient.py] Initializing sensors.
07/23/2016 10:26:16 INFO: [alertRclient.py] Connecting to server.
07/23/2016 10:26:16 INFO: [alertRclient.py] Starting watchdog thread.
07/23/2016 10:26:16 INFO: [alertRclient.py] Starting update check thread.
07/23/2016 10:26:16 INFO: [alertRclient.py] Client started.

```


#### Systemd
<a name="tutorial_configuration_autostart_systemd"/>

If your system uses systemd for its autostart, you have to configure the AlertR client a bit different. Copying the template and setting permissions is still the same:

```bash

root@towel:/home/alertr/sensorClientICalendar/init.d_example# cp alertRsensorICalendar.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRsensorICalendar.sh
root@towel:/etc/init.d# chmod 755 alertRsensorICalendar.sh

```

Configuring the init.d script correctly is also the same:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/sensorClientICalendar/alertRclient.py
[...]

```

Now, systemd has to be configured. For this we copy the template service file to the correct location and install the service:

```bash

root@towel:/home/alertr/sensorClientICalendar/init.d_example# cp alertRsensorICalendar.service /etc/systemd/system/

root@towel:/home/alertr/sensorClientICalendar# systemctl enable alertRsensorICalendar.service

```

The AlertR client can be started with the following command:

```bash

root@towel:/home/alertr/sensorClientICalendar# service alertRsensorICalendar.sh status

```

The log file of the client (it is created in the directory you have configured in the [General Section](#tutorial_configuration_configfile_general)) should now show the following:

```bash

[...]
07/23/2016 10:26:16 INFO: [alertRclient.py] Initializing sensors.
07/23/2016 10:26:16 INFO: [alertRclient.py] Connecting to server.
07/23/2016 10:26:16 INFO: [alertRclient.py] Starting watchdog thread.
07/23/2016 10:26:16 INFO: [alertRclient.py] Starting update check thread.
07/23/2016 10:26:16 INFO: [alertRclient.py] Client started.

```


## Troubleshooting
<a name="tutorial_troubleshooting"/>

If you experience problems, please check the log file first. If it is not helpful, change the log level to DEBUG and check again. If no error can be seen, please start the AlertR client manually and check if an error occurs that is not printed into the log file. This can be done by just executing the AlertR client as the user that it normally runs with.

```bash

alertr@towel:~/sensorClientICalendar$ ./alertRclient.py

```

If you still have problems and do not know how to solve them, you can ask on the community page on [reddit](https://www.reddit.com/r/AlertR/) or you can use the [Github Issues](https://github.com/sqall01/alertR/issues).