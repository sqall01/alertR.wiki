# Example Configuration

NOTE: This document is for version 0.300 and outdated. I am currently working on new and better tutorials. As long as the new tutorials are not finished, this document will be available. Please refer to the [Tutorials](Tutorials) page in order to see available up-to-date tutorials.

In this document, we give a simple basic configuration example of the alertR server and some components. You can use it to configure alertR at your home (or wherever you want to use it).


# Table of Contents
[Basic Example Configuration](#example_configuration_basic)
* [alertR Server](#alertr_server)
* [alertR Sensor Client Ping](#alertr_sensor_client_ping)
* [alertR Sensor Client Raspberry Pi](#alertr_sensor_client_raspberry_pi)
* [alertR Alert Client D-Bus](#alertr_alert_client_dbus)
* [alertR Alert Client Raspberry Pi](#alertr_alert_client_raspberry_pi)
* [alertR Manger Client Database](#alertr_manager_client_database)
* [alertR Web Mobile Manager](#alertr_web_mobile_manager)
* [alertR Manager Client Keypad](#alertr_manager_client_keypad)
* [alertR Alert Client XBMC](#alertr_alert_client_xbmc)
* [alertR Sensor Client FIFO](#alertr_sensor_client_fifo)


<a name="example_configuration_basic"/>

# Basic Example Configuration

In this basic configuration example we only use a simple self-generated certificate for the server. No self-generated CA or signing is needed. The clients are configured to not offer a certificate for there authentication. This is a simple configuration that can be used in a home environment which is not reachable from the Internet.

The example is written for version 0.300.





<a name="alertr_server"/>

## alertR Server

In this example we use the MySQL database as storage backend for the alertR server.


```bash
#################### installation ####################

root@raspberrypi:/home/pi# apt-get install python-pip

root@raspberrypi:/home/pi# pip install MySQL-python

---

pi@raspberrypi:~$ mkdir server

pi@raspberrypi:~$ wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

pi@raspberrypi:~$ python alertRinstaller.py -i server -t server/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/pi/server/init.d_example/alertRserver.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRserver.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRserver.sh
root@raspberrypi:/etc/init.d# alertRserver.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRserver
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRserver daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRserver daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRserver
USER=pi
# change DAEMON to the path to run the alertRserver
DAEMON=/home/pi/server/alertRserver.py

[...]

---

root@raspberrypi:/etc/init.d# update-rc.d alertRserver.sh defaults


#################### preparing mysql database ####################

mysql> create database alertr;
mysql> CREATE USER 'alertr'@'localhost' IDENTIFIED BY '<SECRET>';
mysql> GRANT ALL ON alertr.* TO 'alertr'@'localhost';


#################### add user credentials ####################

root@raspberrypi:/home/pi/server/config# vim users.csv

sensor_ping, password1, sensor, sensorClientPing
sensor_pi, password2, sensor, sensorClientRaspberryPi
alert_dbus, password3, alert, alertClientDbus
alert_pi, password4, alert, alertClientRaspberryPi
manager_mobile, password5, manager, managerClientDatabase
manager_keypad, password6, manager, managerClientKeypad
alert_xbmc, password7, alert, alertClientXBMC
sensor_fifo, password8, sensor, sensorClientFIFO


#################### generate self signed certificate ####################

root@raspberrypi:/home/pi/server# openssl genrsa -des3 -out server.key 4096
root@raspberrypi:/home/pi/server# openssl req -new -key server.key -out server.csr
root@raspberrypi:/home/pi/server# cp server.key server.key.org
root@raspberrypi:/home/pi/server# openssl rsa -in server.key.org -out server.key
root@raspberrypi:/home/pi/server# openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

---

Copy the server.crt to all clients that talk to the alertR server. It is needed to verify the offered certificate of the server.


#################### configure alertR ####################

root@raspberrypi:/home/pi/server/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/pi/server/logfile.log"
			level="INFO" />

		<server
			certFile="/home/pi/server/server.crt"
			keyFile="/home/pi/server/server.key"
			port="6666" />

		<client
			useClientCertificates="False"
			clientCAFile="not processed" />

		<survey
			participate="True" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<storage>

		<userBackend
			method="csv" />

		<storageBackend
			method="mysql"
			server="127.0.0.1"
			port="3306"
			database="alertr"
			username="alertr"
			password="<SECRET>" />

	</storage>


	<alertLevels>

		<!--
			alert level 0 is used global notifications
		-->
		<alertLevel>

			<general
				level="0"
				name="global notification"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="True" />

			<smtp
				emailAlert="False"
				toAddr="none" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 1 is used for xbmc pause
		-->
		<alertLevel>

			<general
				level="1"
				name="xbmc pause"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="False"
				toAddr="none" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 2 is used for eMail notification (only when activated)
		-->
		<alertLevel>

			<general
				level="2"
				name="eMail notification (only activated)"
				triggerAlways="False"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="True"
				toAddr="emergency@someaddress.org" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 3 is used for eMail notification (always)
		-->
		<alertLevel>

			<general
				level="3"
				name="eMail notification (always)"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="True"
				toAddr="emergency@someaddress.org" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 4 is used for private eMail notification (always)
		-->
		<alertLevel>

			<general
				level="4"
				name="eMail notification (always/private)"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="True"
				toAddr="myPrivateAddress@someaddress.org" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 5 is used to activate the siren (only when activated)
		-->
		<alertLevel>

			<general
				level="5"
				name="sirens (only activated)"
				triggerAlways="False"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="False"
				toAddr="none" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 6 is used to activate the siren (always)
		-->
		<alertLevel>

			<general
				level="6"
				name="sirens (always)"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="False"
				toAddr="none" />

			<rules
				activated="False">
			</rules>

		</alertLevel>

		<!--
			alert level 7 is used to start xbmc
			(triggers Monday to Friday between 4:20 - 5:20 and only
			once every 23 hours)
		-->
		<alertLevel>

			<general
				level="7"
				name="morning start of xbmc"
				triggerAlways="True"
				triggerAlertTriggered="True"
				triggerAlertNormal="False" />

			<smtp
				emailAlert="False"
				toAddr="none" />

			<rules
				activated="True">

				<rule
					order="0"
					maxTimeAfterPrev="0.0"
					minTimeAfterPrev="0.0"
					counterActivated="False"
					counterLimit="0"
					counterWaitTime="0" >

					<sensor
						timeTriggeredFor="5.0"
						username="sensor_pi"
						remoteSensorId="7" />

				</rule>

				<rule
					order="1"
					maxTimeAfterPrev="5.0"
					minTimeAfterPrev="0.0"
					counterActivated="False"
					counterLimit="0"
					counterWaitTime="0" >

					<sensor
						timeTriggeredFor="5.0"
						username="sensor_pi"
						remoteSensorId="8" />

				</rule>

				<rule
					order="2"
					maxTimeAfterPrev="5.0"
					minTimeAfterPrev="0.0"
					counterActivated="False"
					counterLimit="0"
					counterWaitTime="0" >

					<or>
						<!-- Monday -->
						<weekday
							time="local"
							weekday="0" />

						<!-- Tuesday -->
						<weekday
							time="local"
							weekday="1" />

						<!-- Wednesday -->
						<weekday
							time="local"
							weekday="2" />

						<!-- Thursday -->
						<weekday
							time="local"
							weekday="3" />

						<!-- Friday -->
						<weekday
							time="local"
							weekday="4" />
					</or>

				</rule>

				<rule
					order="3"
					maxTimeAfterPrev="5.0"
					minTimeAfterPrev="0.0"
					counterActivated="True"
					counterLimit="1"
					counterWaitTime="79200" >

					<or>
						<and>
							<hour
								time="local"
								start="4"
								end="4" />

							<minute
								start="20"
								end="59" />
						</and>

						<and>
							<hour
								time="local"
								start="5"
								end="5" />

							<minute
								start="0"
								end="20" />
						</and>
					</or>

				</rule>

			</rules>

		</alertLevel>

	</alertLevels>

</config>
```





<a name="alertr_sensor_client_ping"/>

## alertR Sensor Client Ping

```bash
#################### installation ####################

someUser@raspberrypi:~$ mkdir sensorClientPing

someUser@raspberrypi:~$ wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

someUser@raspberrypi:~$ python alertRinstaller.py -i sensorClientPing -t sensorClientPing/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/someUser/sensorClientPing/init.d_example/alertRsensorPing.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRsensorPing.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRsensorPing.sh
root@raspberrypi:/etc/init.d# alertRsensorPing.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRsensorPing
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=someUser
# change DAEMON to the path to run the alertRclient
DAEMON=/home/someUser/sensorClientPing/alertRclient.py

[...]

---

root@raspberrypi:/etc/init.d# update-rc.d alertRsensorPing.sh defaults


#################### configure alertR ####################

root@raspberrypi:/home/someUser/sensorClientPing/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/someUser/sensorClientPing/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/someUser/sensorClientPing/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="sensor_ping"
			password="password1" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<sensors>

		<sensor>

			<general
				id="0"
				description="fileserver reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="fileserver.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="1"
				description="firewall reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="firewall.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="2"
				description="sensor reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="sensor.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="3"
				description="sensor2 reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="sensor2.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="4"
				description="pi reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="pi.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="5"
				description="printer reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>4</alertLevel>

			<ping
				host="printer.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>


		<sensor>

			<general
				id="6"
				description="xbmc reachable"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>

			<ping
				host="xbmc.h4des.org"
				execute="/bin/ping"
				timeout="30"
				intervalToCheck="60" />

		</sensor>

	</sensors>

</config>
```





<a name="alertr_sensor_client_raspberry_pi"/>

## alertR Sensor Client Raspberry Pi

```bash
#################### installation ####################

root@raspberrypi:/home/someUser# apt-get install python-pip

root@raspberrypi:/home/someUser# pip install RPi.GPIO

---

root@raspberrypi:/home/someUser# mkdir sensorClientRaspberryPi

root@raspberrypi:/home/someUser# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

root@raspberrypi:/home/someUser# python alertRinstaller.py -i sensorClientRaspberryPi -t sensorClientRaspberryPi/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/someUser/sensorClientRaspberryPi/init.d_example/alertRsensorRaspberryPi.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRsensorRaspberryPi.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRsensorRaspberryPi.sh
root@raspberrypi:/etc/init.d# alertRsensorRaspberryPi.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRsensorRaspberryPi
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=root # on a raspberry pi the gpios need root permissions
# change DAEMON to the path to run the alertRclient
DAEMON=/home/someUser/sensorClientRaspberryPi/alertRclient.py

[...]

---

root@raspberrypi:/etc/init.d# update-rc.d alertRsensorRaspberryPi.sh defaults


#################### configure alertR ####################

root@raspberrypi:/home/someUser/sensorClientRaspberryPi/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/someUser/sensorClientRaspberryPi/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/sqall/alertR/sensorClientRaspberryPi/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="sensor_pi"
			password="password2" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<sensors>

		<sensor>

			<general
				id="0"
				description="front door (direct)"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>

			<gpio
				type="polling"
				gpioPin="21"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="1"
				description="front door (delayed)"
				alertDelay="30"
				triggerAlert="True"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>2</alertLevel>
			<alertLevel>5</alertLevel>

			<gpio
				type="polling"
				gpioPin="21"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="2"
				description="living room window left bottom"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>2</alertLevel>
			<alertLevel>5</alertLevel>

			<gpio
				type="polling"
				gpioPin="26"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="3"
				description="living room window right top"
				alertDelay="0"
				triggerAlert="False"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>2</alertLevel>
			<alertLevel>5</alertLevel>

			<gpio
				type="polling"
				gpioPin="24"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="4"
				description="living room window left top"
				alertDelay="0"
				triggerAlert="False"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>2</alertLevel>
			<alertLevel>5</alertLevel>

			<gpio
				type="polling"
				gpioPin="23"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="5"
				description="living room window right bottom"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="True"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>2</alertLevel>
			<alertLevel>5</alertLevel>

			<gpio
				type="polling"
				gpioPin="22"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="6"
				description="door bell"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>0</alertLevel>
			<alertLevel>1</alertLevel>

			<gpio
				type="interrupt"
				gpioPin="18"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="7"
				description="motion sensor office"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>7</alertLevel>

			<gpio
				type="polling"
				gpioPin="7"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>


		<sensor>

			<general
				id="8"
				description="motion sensor corridor"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertNormal="False"
				triggerState="1" />

			<alertLevel>7</alertLevel>

			<gpio
				type="polling"
				gpioPin="8"
				edge="0"
				pulledUpOrDown="1"
				delayBetweenTriggers="10"
				timeSensorTriggered="5"
				edgeCountBeforeTrigger="4" />

		</sensor>

	</sensors>

</config>
```





<a name="alertr_alert_client_dbus"/>

## alertR Alert Client D-Bus

```bash
#################### installation ####################

root@pc:/home/sqall# apt-get install python-dbus

---

sqall@pc:/home/sqall# mkdir alertrdbus

sqall@pc:/home/sqall# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

sqall@pc:/home/sqall# python alertRinstaller.py -i alertClientDbus -t alertrdbus/


#################### configure autostart ####################

root@pc:/etc/init.d# cp /home/sqall/alertrdbus/init.d_example/alertRalertDbus.sh ./
root@pc:/etc/init.d# chown root:root alertRalertDbus.sh
root@pc:/etc/init.d# chmod 775 alertRalertDbus.sh
root@pc:/etc/init.d# alertRalertDbus.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRalertDbus
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=sqall
# change DAEMON to the path to run the alertRclient
DAEMON=/home/sqall/alertrdbus/alertRclient.py

# this export is important for the dbus client to work correctly
# normally the display of the xserver that is used by the user is ":0.0" and
# this should work in almost all cases
# but if this does not work, check which display is exported by our user
export DISPLAY=":0.0"

[...]

---

root@pc:/etc/init.d# update-rc.d alertRalertDbus.sh defaults


#################### configure alertR ####################

sqall@pc:/home/sqall/alertrdbus/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/sqall/alertrdbus/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/sqall/alertrdbus/server.crt" />

		<client
			certificateRequired="True"
			certFile="none"
			keyFile="none" />

		<credentials
			username="alert_dbus"
			password="password3" />

	</general>


	<smtp>

		<general
			activated="False"
			fromAddr="none"
			toAddr="none" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


	<update>

		<general
			activated="True"
			interval="86400"
			emailNotification="False" />

		<server
			host="raw.githubusercontent.com"
			port="443"
			location="/sqall01/alertR/master/"
			caFile="/etc/ssl/certs/DigiCert_High_Assurance_EV_Root_CA.pem" />

	</update>


	<alerts>

		<alert>

			<general
				id="0"
				description="pc notification" />

			<alertLevel>0</alertLevel>

			<dbus
				displayTime="10000"
				triggerDelay="2"
				displayReceivedMessage="True" />

		</alert>

	</alerts>

</config>
```





<a name="alertr_alert_client_raspberry_pi"/>

## alertR Alert Client Raspberry Pi

```bash
#################### installation ####################

root@raspberrypi:/home/pi# apt-get install python-pip

root@raspberrypi:/home/pi# pip install RPi.GPIO

---

root@raspberrypi:/home/pi# mkdir alertClientRaspberryPi

root@raspberrypi:/home/pi# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

root@raspberrypi:/home/pi# python alertRinstaller.py -i alertClientRaspberryPi -t alertClientRaspberryPi/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/pi/alertClientRaspberryPi/init.d_example/alertRalertRaspberryPi.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRalertRaspberryPi.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRalertRaspberryPi.sh
root@raspberrypi:/etc/init.d# alertRalertRaspberryPi.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRalertRaspberryPi
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=root # need root permissions to access the gpios on a raspberry pi
# change DAEMON to the path to run the alertRclient
DAEMON=/home/pi/alertClientRaspberryPi/alertRclient.py

[...]

---

root@raspberrypi:/etc/init.d# update-rc.d alertRalertRaspberryPi.sh defaults


#################### configure alertR ####################

root@raspberrypi:/home/pi/alertClientRaspberryPi/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/pi/alertClientRaspberryPi/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/pi/alertClientRaspberryPi/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="alert_pi"
			password="password4" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<alerts>

		<alert>

			<general
				id="0"
				description="siren kitchen" />

			<alertLevel>5</alertLevel>
			<alertLevel>6</alertLevel>

			<gpio
				gpioPin="26"
				gpioPinStateNormal="0"
				gpioPinStateTriggered="1" />

		</alert>

	</alerts>

</config>
```





<a name="alertr_manager_client_database" />

## alertR Manger Client Database

```bash
#################### installation ####################

root@webserver:/home/sqall/alertR# apt-get install python-pip

root@webserver:/home/sqall/alertR# pip install MySQL-python

---

sqall@webserver:/home/sqall/alertR# mkdir managerClientDatabase

sqall@webserver:/home/sqall/alertR# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

sqall@webserver:/home/sqall/alertR# python alertRinstaller.py -i managerClientDatabase -t managerClientDatabase/


#################### configure autostart ####################

root@webserver:/etc/init.d# cp /home/pi/server/init.d_example/alertRmanagerDatabase.sh ./
root@webserver:/etc/init.d# chown root:root alertRmanagerDatabase.sh
root@webserver:/etc/init.d# chmod 775 alertRmanagerDatabase.sh
root@webserver:/etc/init.d# alertRmanagerDatabase.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRmanagerDatabase
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=sqall
# change DAEMON to the path to run the alertRclient
DAEMON=/home/sqall/alertR/alertRmanagerDatabase/alertRclient.py

[...]

---

root@webserver:/etc/init.d# update-rc.d alertRmanagerDatabase.sh defaults


#################### preparing mysql database ####################

mysql> create database alertr_mobile_manager;
mysql> CREATE USER 'alertr_mobile'@'localhost' IDENTIFIED BY '<SECRET>';
mysql> GRANT ALL ON alertr_mobile_manager.* TO 'alertr_mobile'@'localhost';


#################### configure alertR ####################

sqall@webserver:~/alertR/alertRmanagerDatabase/config$ vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/sqall/alertR/alertRmanagerDatabase/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/sqall/alertR/alertRmanagerDatabase/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="manager_mobile"
			password="password5" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<manager>

		<general
			description="database manager" />

		<storage
			method="mysql"
			server="127.0.0.1"
			port="3306"
			database="alertr_mobile"
			username="alertr_mobile"
			password="<SECRET>" />

		<server
			activated="True"
			unixSocketFile="/home/sqall/alertR/alertRmanagerDatabase/config/localsocket" />

		<options
			sensorAlertLifeSpan="7"
			eventsLifeSpan="7" />

	</manager>

</config>
```





<a name="alertr_web_mobile_manager"/>

## alertR Web Mobile Manager

In this example we use Apache as webserver. We assume that you already installed/configured the alertR Manager Client Database (an example for the configuration of the manager client mobile can be found [here](#alertr_manager_client_database).) Also, the webserver is installed on the same host as the database manager to have a direct access to the local UNIX socket server of the database manager.

How to configure Apache to serve a web page via HTTPS is not shown and can easily be looked up in various online tutorials.


```bash
#################### installation ####################

root@webserver:/home/sqall# apt-get install subversion apache2 php5-mysql

sqall@webserver:/var/www/ svn co https://github.com/sqall01/alertR/trunk/webMobileManager/server
sqall@webserver:/var/www/ mv server alertr


#################### configure web page ####################


sqall@webserver:/var/www/alertR/config$ vim config.php

<?php

$configMysqlDb = "alertr_mobile_manager";
$configMysqlUsername = "alertr_mobile";
$configMysqlPassword = "<SECRET>";
$configMysqlServer = "localhost";
$configMysqlPort = 3306;

$configUnixSocketActive = true;
$configUnixSocketPath = "/home/sqall/alertR/alertRmanagerDatabase/config/localsocket";

$configWebSSL = True;
$configWebAuth = True;

?>


#################### configure htaccess ####################

sqall@webserver:/var/www/alertR$ vim .htaccess

AuthUserFile /var/www/alertR/.htpasswd
AuthName "alertR mobile manager"
AuthType Basic
Require valid-user

sqall@webserver:/var/www/alertR$ htpasswd -c testfile mobile_user
New password: <SECRET>
Re-type new password: <SECRET>
```





<a name="alertr_manager_client_keypad"/>

## alertR Manager Client Keypad

In this example, we used this monitor:

TaoTronics TT-CM05 4,3 Zoll PAL/NTSC Digital MIni TFT LCD Monitor

It has a resolution of 320x200. Additionally, an USB keypad is connected to the Raspberry Pi.


```bash
#################### configure output for monitor ####################

root@raspberrypi:/boot# vim config.txt
[...]
sdtv_aspect=1
sdtv_mode=2
framebuffer_width=320
framebuffer_height=240


#################### installation ####################

root@raspberrypi:/home/keypad/alertR# apt-get install python-pip

root@raspberrypi:/home/keypad/alertR# pip install urwid

---

root@raspberrypi:/home/keypad/alertR# mkdir managerClientKeypad

root@raspberrypi:/home/keypad/alertR# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

root@raspberrypi:/home/keypad/alertR# python alertRinstaller.py -i managerClientKeypad -t managerClientKeypad/


#################### add user for keypad ####################

root@raspberrypi:/home# adduser --disabled-password keypad


#################### configure alertR ####################

root@raspberrypi:/home/keypad/alertR/managerClientKeypad/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/keypad/alertR/managerClientKeypad/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/keypad/alertR/managerClientKeypad/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="manager_keypad"
			password="password6" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<manager>

		<general
			description="keypad manager" />

		<keypad
			timeDelayedActivation="30">

			<pin>5345</pin>
			<pin>3245</pin>

		</keypad>

	</manager>

</config>

---

configure and compile shell wrapper program:

root@raspberrypi:/home/keypad/alertR/managerClientKeypad/shellWrapper# vim shellWrapper.c
[...]
// change these two lines acording to your configuration
#define PYTHON27 "/usr/bin/python2.7"
#define PATHTOSCRIPT "/home/keypad/alertR/managerClientKeypad/alertRclient.py"
[...]

root@raspberrypi:/home/keypad/alertR/managerClientKeypad/shellWrapper# gcc shellWrapper.c -o shellWrapper

root@raspberrypi:/home/keypad/alertR/managerClientKeypad/shellWrapper# chown keypad:keypad shellWrapper


#################### configure auto login for keypad ####################

# change shell for "keypad" user:
root@raspberrypi:/home/keypad# vim /etc/passwd
[...]
keypad:x:1001:1004:,,,:/home/keypad:/home/keypad/alertR/managerClientKeypad/shellWrapper/shellWrapper

# configure the system such that "keypad" automatically logs in on tty1:

root@raspberrypi:/etc# vim inittab

# change line:
1:2345:respawn:/sbin/getty --noclear 38400 tty1

# to:
1:2345:respawn:/sbin/getty --autologin keypad --noclear 38400 tty1
```

With this configuration the keypad manager will be started automatically on tty1 when the host is started. Because of the shell wrapper, the user "keypad" has no shell to fall back and will log out when someone presses ctrl+c or the keypad manager shuts down unexpectedly. Because the tty1 is configured to log in as the user "keypad", the keypad manager will be instantly started again. Therefore we build a kind of "kiosk-mode" for the keypad manager.






<a name="alertr_alert_client_xbmc"/>

## alertR Alert Client XBMC

```bash
#################### installation ####################

someUser@xbmc:~# mkdir alertClientXBMC

someUser@xbmc:~# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

someUser@xbmc:~# python alertRinstaller.py -i alertClientXBMC -t alertClientXBMC/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/someUser/alertClientXBMC/init.d_example/alertRalertXBMC.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRalertXBMC.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRalertXBMC.sh
root@raspberrypi:/etc/init.d# alertRalertXBMC.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRalertXBMC
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=someUser
# change DAEMON to the path to run the alertRclient
DAEMON=/home/someUser/alertClientXBMC/alertRclient.py

[...]

---

root@xbmc:/etc/init.d# update-rc.d alertRalertXBMC.sh defaults


#################### configure alertR ####################

someUser@xbmc:~/alertClientXBMC/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/someUser/alertClientXBMC/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/someUser/alertClientXBMC/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="alert_xbmc"
			password="password7" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<alerts>

		<alert>

			<general
				id="0"
				description="xbmc pause" />

			<alertLevel>1</alertLevel>

			<xbmc
				host="localhost"
				port="8080"
				triggerDelay="10"
				pausePlayer="True"
				showMessage="False"
				displayTime="10000"
				displayReceivedMessage="False" />

		</alert>


		<alert>

			<general
				id="1"
				description="xbmc notification" />

			<alertLevel>0</alertLevel>

			<xbmc
				host="localhost"
				port="8080"
				triggerDelay="2"
				pausePlayer="False"
				showMessage="True"
				displayTime="10000"
				displayReceivedMessage="True" />

		</alert>

	</alerts>

</config>
```





<a name="alertr_sensor_client_fifo"/>

## alertR Sensor Client FIFO

In this example the FIFO sensor is used to trigger an alert every time an incoming call is recognized by an asterisk server. If for example the "alertR Alert Client Dbus" or the "alertR Alert Client XBMC" handles the triggered alerts, the number of the incoming call is also displayed.


```bash
#################### installation ####################

someUser@raspberrypi:~# mkdir alertRsensorFifo

someUser@raspberrypi:~# wget https://raw.githubusercontent.com/sqall01/alertR/master/alertRinstaller.py

someUser@raspberrypi:~# python alertRinstaller.py -i sensorClientFIFO -t alertRsensorFifo/


#################### configure autostart ####################

root@raspberrypi:/etc/init.d# cp /home/someUser/alertRsensorFifo/init.d_example/alertRsensorFIFO.sh ./
root@raspberrypi:/etc/init.d# chown root:root alertRsensorFIFO.sh
root@raspberrypi:/etc/init.d# chmod 775 alertRsensorFIFO.sh
root@raspberrypi:/etc/init.d# alertRsensorFIFO.sh

#!/bin/sh
### BEGIN INIT INFO
# Provides:          alertRsensorFIFO
# Required-Start:    $all
# Should-Start:      $all
# Required-Stop:     $remote_fs $syslog $network
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: h4des.org alertRclient daemon start/stop script
# Description:       Start/Stop script for the h4des.org alertRclient daemon
### END INIT INFO

set -e

# change USER to the user which runs the alertRclient
USER=someUser
# change DAEMON to the path to run the alertRclient
DAEMON=/home/someUser/alertRsensorFifo/alertRclient.py

[...]

---

root@raspberrypi:/etc/init.d# update-rc.d alertRsensorFIFO.sh defaults


#################### configure alertR ####################

someUser@raspberrypi:~/alertRsensorFifo/config# vim config.xml

<?xml version="1.0"?>

<config version="0.300">

	<general>

		<log
			file="/home/someUser/alertRsensorFifo/logfile.log"
			level="INFO" />

		<server
			host="alertR.h4des.org"
			port="6666"
			caFile="/home/someUser/alertRsensorFifo/server.crt" />

		<client
			certificateRequired="False"
			certFile="none"
			keyFile="none" />

		<credentials
			username="sensor_fifo"
			password="password8" />

	</general>


	<smtp>

		<general
			activated="True"
			fromAddr="alertR@h4des.org"
			toAddr="mainProblemAddress@someaddress.org" />

		<server
			host="127.0.0.1"
			port="25" />

	</smtp>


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


	<sensors>

		<sensor>

			<general
				id="0"
				description="asterisk incoming"
				alertDelay="0"
				triggerAlert="True"
				triggerAlertTriggered="False"
				triggerState="1" />

			<alertLevel>0</alertLevel>

			<fifo
				umask="0000"
				fifoFile="/home/someUser/alertRsensorFifo/config/asterisk_incoming_sensor.fifo" />

		</sensor>

	</sensors>

</config>


#################### asterisk script ####################

This script has to be called by asterisk and needs as the first (and only) argument the caller id of the caller.

---

someUser@raspberrypi:~/alertRsensorFifo/scripts# vim asterisk_alertr.sh

#!/bin/bash

sensorFIFO="/home/someUser/alertRsensorFifo/config/asterisk_incoming_sensor.fifo"


firstPart='{"message": "statechange", "payload": {"state": 1, "dataTransfer": true, "data": {"message": "Incoming call from '
lastPart='"}}}'


resetMessage='{"message": "statechange", "payload": {"state": 0, "dataTransfer": false}}'


# check for the needed argument
if [ "$#" -ne 1 ]; then
	echo "Illegal number of arguments."
	exit 0
fi

# create trigger message
message=$firstPart$1$lastPart

# send trigger message to alerR FIFO
echo $message > $sensorFIFO

# wait 2 seconds before setting state of sensor back to normal
sleep 2

# send reset message to alertR FIFO
echo $resetMessage > $sensorFIFO


#################### example: change state of FIFO sensor ####################

# set state of the sensor to 0

echo '{"message": "statechange", "payload": {"state": 0, "dataTransfer": false}}' > sensor.fifo

# set state of the sensor to 1

echo '{"message": "statechange", "payload": {"state": 1, "dataTransfer": false}}' > sensor.fifo

# set state of the sensor to 1 and also send a data message with the sensor alert

echo '{"message": "statechange", "payload": {"state": 1, "dataTransfer": true, "data": {"message": "some message"}}}' > sensor.fifo
```