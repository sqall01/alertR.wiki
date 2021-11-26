# Tutorial - AlertR Alert Client Executer

(For version 0.901).

This tutorial describes the basic configuration of the AlertR Alert Client Executer. It can be used as foundation to develop an own AlertR system setup. This tutorial assumes you have set up the AlertR Server according to the provided [Server Tutorial](Tutorial-Server).

# Table of Contents
* [Description](#description)
* [Installation](#tutorial_installation)
* [Configuration](#tutorial_configuration)
  * [Certificate](#tutorial_configuration_cert)
  * [User Credentials](#tutorial_configuration_usercreds)
  * [Alert Levels](#tutorial_configuration_alert_levels)
  * [Configuration File](#tutorial_configuration_configfile)
    * [General](#tutorial_configuration_configfile_general)
    * [SMTP](#tutorial_configuration_configfile_smtp)
    * [Update](#tutorial_configuration_configfile_update)
    * [Alerts](#tutorial_configuration_configfile_alerts)
  * [Autostart](#tutorial_configuration_autostart)
    * [Init.d](#tutorial_configuration_autostart_initd)
    * [Systemd](#tutorial_configuration_autostart_systemd)
* [Troubleshooting](#tutorial_troubleshooting)


# Description
<a name="description"/>

The client is described as the following by the installation:

```bash

sqall@towel:~$ ./alertRinstaller.py -l

[...]
AlertR Alert Client Executer
----------------------------
Instance:
alertClientExecuter

Type:
alert

Version:
0.901-0

Dependencies:
1: requests (pip packet: requests) (lowest version: 2.20.0)

Description:
This client handles triggered sensors and is written to execute a configured script or command with arguments. The arguments are configured and the command is executed on a triggered sensor alert event or when the system profile has changed. This allows you to interact with non-AlertR components or integrate your own code into the AlertR system.
[...]

```


## Installation
<a name="tutorial_installation"/>

In order to install the AlertR Alert Client Executer, we first have to fulfill all prerequisites. On a Debian/Ubuntu Linux you can install everything with the following commands:

```bash

root@towel:/home/sqall# apt-get install python3-pip

root@towel:/home/sqall# pip3 install requests

```

It is always a good idea to have an own user for a daemon. Therefore, we create a user that runs the AlertR Alert Client Executer called `alertr`:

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

alertr@towel:~$ mkdir alertClientExecuter

alertr@towel:~$ chmod 755 alertRinstaller.py

alertr@towel:~$ ./alertRinstaller.py -i alertClientExecuter -t ./alertClientExecuter/

```


## Configuration
<a name="tutorial_configuration"/>

The following describes the configuration of the AlertR Alert Client Executer. It shows a basic configuration that can be used as a template for own installations.


### Certificate
<a name="tutorial_configuration_cert"/>

For security reasons, it is strongly recommended to use a TLS connection for your AlertR system. Hence, all tutorials will use TLS. However, for testing purposes AlertR gives you the option to disable TLS. If you do so, you have to disable it for the complete AlertR system.

During the [installation of the AlertR server](Tutorial-Server#tutorial_configuration_cert), you created a certificate file with the name `alertr_server.crt`. This file is needed by the client in order to verify the connection. Please copy it to the host you are installing this client on. This tutorial assumes that you have stored the certificate file in the following location: `/home/alertr/alertClientExecuter/config/alertr_server.crt`


### User Credentials
<a name="tutorial_configuration_usercreds"/>

The client has to authenticate itself before it can work with the server. Therefore, we need to set up user credentials on the AlertR server for this client. We execute the following command with the `manageUsers.py` script of the server which is located in the installation directory of the server (see [Users Management](Tutorial-Server#tutorial_configuration_usersfile) for further information):

```bash

alertr@towel:/home/alertr/server# ./manageUsers.py -a -u user_alert_exec -p password_alert_exec -t alert -i alertClientExecuter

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
| 2            | Urgent Notification | Activated              | Used to "loudly" notify the user.     |

Alert Level 1 is used for sensors that trigger a Sensor Alert, but not an urgent one. This Alert Level is member of every System Profile and thus triggers always.

Alert Level 2 is used for sensors that trigger urgent Sensor Alerts, such as a break in attempt. These sensors should notify the user immediately and loudly at best. This Alert Level is only member of the System Profile "Activated" and will only trigger if this System Profile is used.


### Configuration File
<a name="tutorial_configuration_configfile"/>

Every AlertR installation has a template configuration file with detailed comments that describe the functionality of each option. To use it as a draft, you can just copy the template file and modify your new configuration file.

```bash

alertr@towel:~/alertClientExecuter/config$ cp config.xml.template config.xml

alertr@towel:~/alertClientDbus/config$ chmod 700 config.xml

```

The configuration file itself is split into the following parts:

* General
* SMTP
* Update
* Alerts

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
			port="44556"
			caFile="./config/alertr_server.crt" />

		<client
			certificateRequired="False"
			certFile="/path/to/client.crt"
			keyFile="/path/to/client.key" />

		<credentials
			username="user_alert_exec"
			password="password_alert_exec" />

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
			fromAddr="alertClientExecuter@alertr.de"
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


#### Alerts
<a name="tutorial_configuration_configfile_alerts"/>

The _alerts_ section configures the alerts of this client. In our tutorial configuration, the section looks like this:

```xml

	<alerts>

		<alert>

			<general
				id="0"
				description="Do Some Notification" />

			<alertLevel>1</alertLevel>
			<alertLevel>2</alertLevel>

			<executer
				execute="/usr/bin/python3">

                <triggered
                    activated="True">

                    <argument>/home/alertr/alertClientExecuter/scripts/notify.py</argument>
                    <argument>start</argument>
                </triggered>

                <normal
                    activated="False">
                </normal>

                <profilechange
                    activated="True">

                    <profile>1</profile>

					<argument>/home/alertr/alertClientExecuter/scripts/notify.py</argument>
					<argument>stop</argument>
                </profilechange>

			</executer>

		</alert>

		<alert>

			<general
				id="1"
				description="Do Important Stuff" />

			<alertLevel>2</alertLevel>

			<executer
				execute="/bin/bash">

                <triggered
                    activated="True">

                    <argument>/home/alertr/alertClientExecuter/scripts/important.sh</argument>
                    <argument>$SENSORALERT$</argument>
                </triggered>

                <normal
                    activated="True">

                    <argument>/home/alertr/alertClientExecuter/scripts/important.sh</argument>
                    <argument>$SENSORALERT$</argument>
                </normal>

                <profilechange
                    activated="False">
                </profilechange>

			</executer>

		</alert>

	</alerts>

```

Each configured alert is set up in its own &lt;alert&gt;...&lt;/alert&gt; context. The context has three main sections: _general_, _alertLevel_ and _executer_. The following describes the settings of each section.

Section _general_ is used to configure the basic alert settings. The _id_ attribute gives the local id of the configured alert. This id has to be unique for each alert of this client. Since we configure two alerts, we give them the id 0 and 1. The _description_ attribute gives a short description of the alert.

The _alertLevel_ sections set the Alert Level the alerts are triggered by. In our tutorial, both alerts trigger by Alert Level 2 and the first alert triggers also by Alert Level 1.

Section _executer_ configures the executer alert settings. The _execute_ attribute sets the program that should be executed by a received Sensor Alert. Please note that it is important that the executed commands have the execution permission given (you can use `chmod` to set it). To prevent a user mistake here, we execute the script interpreter directly in this tutorial and give the script file as argument. The arguments given to the command are divided into three options: _triggered_, _normal_, and _profilechange_. The _triggered_ arguments are used when a Sensor Alert for the state "triggered" (state = 1) is received and the _normal_ arguments are used when a Sensor Alert for the state "normal" (state = 0) is received. The _profilechange_ arguments are used if the AlertR system changes the used System Profile. Furthermore, the _profile_ setting for the _profilechange_ configures the target System Profile given as id for which the command is executed. For each of the three options (_triggered_, _normal_, and _profilechange_) the _activated_ flag sets if the command is executed when such an event is received (Sensor Alert "triggered", Sensor Alert "normal", or System Profile change). The _argument_ attribute sets one argument used for the program executed. As first argument, we use the script file in both alerts. In the case of our first configured alert, we give the executed program the parameter "start" when a Sensor Alert for the "triggered" state is received, and the "stop" parameter if the System Profile of the AlertR system changes to the profile with id 1. In the case of the second configured alert, we give the executed program the received Sensor Alert in json format as parameter (defined by the special parameter `$SENSORALERT$`). This is done for a received Sensor Alert for the "triggered" and "normal" state. In case of System profile change, nothing is executed.


### Autostart
<a name="tutorial_configuration_autostart"/>

If you want the AlertR client to start automatically after a reboot of the host, you have to set it up. In this tutorial, I will give two examples on how to set up the autostart of the AlertR client depending on your system using systemd or just init.d.


#### Init.d
<a name="tutorial_configuration_autostart_initd"/>

An init.d script is provided by the AlertR installation. The only thing you have to do is to copy and configure it correctly. The following command copies it to the correct location, sets the permissions correctly and installs it:

```bash

root@towel:/home/alertr/alertClientExecuter/init.d_example# cp alertRalertExecuter.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRalertExecuter.sh
root@towel:/etc/init.d# chmod 755 alertRalertExecuter.sh

root@towel:/etc/init.d# update-rc.d alertRalertExecuter.sh defaults
 Adding system startup for /etc/init.d/alertRalertExecuter.sh ...
   /etc/rc0.d/K20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc1.d/K20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc6.d/K20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc2.d/S20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc3.d/S20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc4.d/S20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh
   /etc/rc5.d/S20alertRalertExecuter.sh -> ../init.d/alertRalertExecuter.sh

```

Next we have to configure the init.d script correctly. The following changes have to be made to the script:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/alertClientExecuter/alertRclient.py
[...]

```

In order to work correctly, the AlertR client has to be executable. With the following, we change the permissions of the AlertR client:

```bash

alertr@towel:~/alertClientExecuter$ chmod 755 alertRclient.py

```

To start the client as daemon, we can now execute:

```bash

root@towel:/home/alertr/alertClientExecuter# /etc/init.d/alertRalertExecuter.sh start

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


#### Systemd
<a name="tutorial_configuration_autostart_systemd"/>

If your system uses systemd for its autostart, you have to configure the AlertR client a bit different. Copying the template and setting permissions is still the same:

```bash

root@towel:/home/alertr/alertClientExecuter/init.d_example# cp alertRalertExecuter.sh /etc/init.d/

root@towel:/etc/init.d# chown root:root alertRalertExecuter.sh
root@towel:/etc/init.d# chmod 755 alertRalertExecuter.sh

```

Configuring the init.d script correctly is also the same:

```bash

[...]
# change USER to the user which runs the alertRclient
USER=alertr
# change DAEMON to the path to run the alertRclient
DAEMON=/home/alertr/alertClientExecuter/alertRclient.py
[...]

```

Now, systemd has to be configured. For this we copy the template service file to the correct location and install the service:

```bash

root@towel:/home/alertr/alertClientExecuter/init.d_example# cp alertRalertExecuter.service /etc/systemd/system/

root@towel:/home/alertr/alertClientExecuter# systemctl enable alertRalertExecuter.service

```

The AlertR client can be started with the following command:

```bash

root@towel:/home/alertr/alertClientExecuter# service alertRalertExecuter.sh status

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


## Troubleshooting
<a name="tutorial_troubleshooting"/>

If you experience problems, please check the log file first. If it is not helpful, change the log level to DEBUG and check again. If no error can be seen, please start the AlertR client manually and check if an error occurs that is not printed into the log file. This can be done by just executing the AlertR client as the user that it normally runs with.

```bash

alertr@towel:~/alertClientExecuter$ ./alertRclient.py

```

If you still have problems and do not know how to solve them, you can ask on the community page on [reddit](https://www.reddit.com/r/AlertR/) or you can use the [Github Issues](https://github.com/sqall01/alertR/issues).