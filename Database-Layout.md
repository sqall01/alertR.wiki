Database Layout
======

In this document the database layout is shown for version 0.300.


Table of Contents
======
[Database Layout - Server](#database_layout_server) 
* [Internals](#database_layout_server_internals) 
* [Options](#database_layout_server_options) 
* [Nodes](#database_layout_server_nodes) 
* [Sensors](#database_layout_server_sensors) 
* [SensorAlerts](#database_layout_server_sensor_alerts) 
* [Alerts](#database_layout_server_alerts) 
* [AlertsAlertLevels](#database_layout_server_alerts_alert_levels) 
* [SensorsAlertLevels](#database_layout_server_sensors_alert_levels)
* [Managers](#database_layout_server_managers) 


<a name="database_layout_server"/>
Database Layout - Server
======

In the following the database layout of the alertR server is described.


<a name="database_layout_server_internals"/>
Internals
------

Used for internal settings/options/values that should not be changed from the outside.

table: **internals**
* id
* type
* value


<a name="database_layout_server_options"/>
Options
------

Used for options of the alert system (at the moment only if active or not).

table **options**
* id
* type
* value


<a name="database_layout_server_nodes"/>
Nodes
------

Used for each client that connects to the server.

table **nodes**
* id
* hostname (hostname of the client)
* username (username used by the client; is also the unique identifier of the client)
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)
* connected (0 = no, 1 = yes)
* version
* rev


<a name="database_layout_server_sensors"/>
Sensors
------

Used for each sensor watched by a client.

table **sensors**
* id
* nodeId (id to the entry in the _nodes_ table)
* remoteSensorId (id used by the client for this sensor)
* description
* state (0 = not triggered, 1 = triggered)
* lastStateUpdated (unix timestamp)
* alertDelay


<a name="database_layout_server_sensor_alerts"/>
SensorAlerts
------

Used for a triggered sensor alert (will be deleted after it is processed).

table **sensorAlerts**
* id
* nodeId (id to the entry in the _nodes_ table)
* sensorId (id to the entry in the _sensors_ table)
* timeReceived (unix timestamp)
* dataJson (json string that represents the data that was sent by the sensor)


<a name="database_layout_server_alerts"/>
Alerts
------

Used for each alert that is managed by a client. It has to be notified by the server when a sensor alert has triggered.

table **alerts**
* id
* nodeId (id to the entry in the _nodes_ table)
* remoteAlertId (id used by the client for this alert)
* description


<a name="database_layout_server_alerts_alert_levels"/>
AlertsAlertLevels
------

Used for the registered alert levels (you can think of an alert level as an category) for alert clients.

table **alertsAlertLevels**
* id
* alertId (id to the entry in the _alerts_ table)
* alertLevel


<a name="database_layout_server_sensors_alert_levels"/>
SensorsAlertLevels
------

Used for the registered alert levels (you can think of an alert level as an category) for sensor clients.

table **sensorsAlertLevels**
* id
* sensorId (id to the entry in the _sensors_ table)
* alertLevel


<a name="database_layout_server_managers"/>
Managers
------

Used for all registered manager clients.

table **managers**
* id
* nodeId (id to the entry in the _nodes_ table)
* description