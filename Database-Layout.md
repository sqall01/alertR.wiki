# Database Layout

In this document the database layout is shown for version 0.700.


# Table of Contents

[Database Layout - AlertR Server](#database_layout_server) 
* [Internals](#database_layout_server_internals) 
* [Options](#database_layout_server_options) 
* [Nodes](#database_layout_server_nodes) 
* [Sensors](#database_layout_server_sensors)
* [SensorsAlertLevels](#database_layout_server_sensors_alert_levels)
* [SensorsDataInt](#database_layout_server_sensors_data_int)
* [SensorsDataFloat](#database_layout_server_sensors_data_float)
* [SensorAlerts](#database_layout_server_sensor_alerts)
* [SensorAlertsDataInt](#database_layout_server_sensor_alerts_data_int)
* [SensorAlertsDataFloat](#database_layout_server_sensor_alerts_data_float)
* [Alerts](#database_layout_server_alerts) 
* [AlertsAlertLevels](#database_layout_server_alerts_alert_levels) 
* [Managers](#database_layout_server_managers)

[Database Layout - AlertR Manger Client Database](#database_layout_db_manager)
* [Internals](#database_layout_db_manager_internals)
* [Options](#database_layout_db_manager_options)
* [Nodes](#database_layout_db_manager_nodes)
* [Sensors](#database_layout_db_manager_sensors)
* [SensorsAlertLevels](#database_layout_db_manager_sensors_alert_levels)
* [SensorsDataInt](#database_layout_db_manager_sensors_data_int)
* [SensorsDataFloat](#database_layout_db_manager_sensors_data_float)
* [SensorAlerts](#database_layout_db_manager_sensor_alerts)
* [SensorAlertsAlertLevels](#database_layout_db_manager_sensor_alerts_alert_levels)
* [SensorAlertsDataInt](#database_layout_db_manager_sensor_alerts_data_int)
* [SensorAlertsDataFloat](#database_layout_db_manager_sensor_alerts_data_float)
* [Alerts](#database_layout_db_manager_alerts)
* [AlertsAlertLevels](#database_layout_db_manager_alerts_alert_levels)
* [Managers](#database_layout_db_manager_managers)
* [AlertLevels](#database_layout_db_manager_alert_levels)
* [Events](#database_layout_db_manager_events)
* [EventsSensorAlert](#database_layout_db_manager_events_sensor_alert)
* [EventsStateChange](#database_layout_db_manager_events_state_change)
* [EventsConnectedChange](#database_layout_db_manager_events_connected_change)
* [EventsSensorTimeOut](#database_layout_db_manager_events_sensor_timeout)
* [EventsNewVersion](#database_layout_db_manager_events_new_version)
* [EventsNewOption](#database_layout_db_manager_events_new_option)
* [EventsNewNode](#database_layout_db_manager_events_new_node)
* [EventsNewSensor](#database_layout_db_manager_events_new_sensor)
* [EventsNewAlert](#database_layout_db_manager_events_new_alert)
* [EventsNewManager](#database_layout_db_manager_events_new_manager)
* [EventsChangeOption](#database_layout_db_manager_events_change_option)
* [EventsChangeNode](#database_layout_db_manager_events_change_node)
* [EventsChangeSensor](#database_layout_db_manager_events_change_sensor)
* [EventsChangeAlert](#database_layout_db_manager_events_change_alert)
* [EventsChangeManager](#database_layout_db_manager_events_change_manager)
* [EventsDeleteNode](#database_layout_db_manager_events_delete_node)
* [EventsDeleteSensor](#database_layout_db_manager_events_delete_sensor)
* [EventsDeleteAlert](#database_layout_db_manager_events_delete_alert)
* [EventsDeleteManager](#database_layout_db_manager_events_delete_manager)
* [EventsDataInt](#database_layout_db_manager_events_data_int)
* [EventsDataFloat](#database_layout_db_manager_events_data_float)


<a name="database_layout_server"/>

# Database Layout - AlertR Server

In the following the database layout of the AlertR server is described.


<a name="database_layout_server_internals"/>

## Internals

Used for internal settings/options/values that should not be changed from the outside.

table: **internals**
* id (primary key)
* type
* value


<a name="database_layout_server_options"/>

## Options

Used for options of the alert system (at the moment only if active or not).

table **options**
* id (primary key)
* type
* value


<a name="database_layout_server_nodes"/>

## Nodes

Used for each client that connects to the server.

table **nodes**
* id (primary key)
* hostname (hostname of the client)
* username (username used by the client; is also the unique identifier of the client)
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)
* connected (0 = no, 1 = yes)
* version
* rev
* persistent (0 = no, 1 = yes)


<a name="database_layout_server_sensors"/>

## Sensors

Used for each sensor watched by a client.

table **sensors**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* remoteSensorId (id used by the client for this sensor)
* description
* state (0 = normal, 1 = triggered)
* lastStateUpdated (unix timestamp)
* alertDelay
* dataType (gives the type of data the sensor holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_server_sensors_alert_levels"/>

## SensorsAlertLevels

Used for the registered alert levels (you can think of an alert level as a group) for sensors.

table **sensorsAlertLevels**
* sensorId (id to the entry in the _sensors_ table, primary key)
* alertLevel (primary key)


<a name="database_layout_server_sensors_data_int"/>

## SensorsDataInt

Used to store the integer data of the corresponding sensor.

table **sensorsDataInt**
* sensorId (id to the entry in the _sensors_ table, primary key)
* data


<a name="database_layout_server_sensors_data_float"/>

## SensorsDataFloat

Used to store the floating point data of the corresponding sensor.

table **sensorsDataFloat**
* sensorId (id to the entry in the _sensors_ table, primary key)
* data


<a name="database_layout_server_sensor_alerts"/>

## SensorAlerts

Used for a triggered sensor alert (will be deleted after it is processed).

table **sensorAlerts**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* sensorId (id to the entry in the _sensors_ table)
* state (0 = normal, 1 = triggered)
* timeReceived (unix timestamp)
* dataJson (json string that represents the optional data that was sent by the sensor during an alert)
* changeState (0 = false, 1 = true)
* hasLatestData (0 = false, 1 = true)
* dataType (gives the type of data the sensor alert holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_server_sensor_alerts_data_int"/>

## SensorAlertsDataInt

Used to store the integer data of the corresponding sensor alert.

table **sensorAlertsDataInt**
* sensorAlertId (id to the entry in the _sensorAlerts_ table, primary key)
* data


<a name="database_layout_server_sensor_alerts_data_float"/>

## SensorAlertsDataFloat

Used to store the floating point data of the corresponding sensor alert.

table **sensorAlertsDataFloat**
* sensorAlertId (id to the entry in the _sensorAlerts_ table, primary key)
* data


<a name="database_layout_server_alerts"/>

## Alerts

Used for each alert that is managed by a client. It has to be notified by the server when a sensor alert has triggered.

table **alerts**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* remoteAlertId (id used by the client for this alert)
* description


<a name="database_layout_server_alerts_alert_levels"/>

## AlertsAlertLevels

Used for the registered alert levels (you can think of an alert level as a group) for registered alerts.

table **alertsAlertLevels**
* alertId (id to the entry in the _alerts_ table, primary key)
* alertLevel (primary key)


<a name="database_layout_server_managers"/>

## Managers

Used for all registered manager clients.

table **managers**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* description


<a name="database_layout_db_manager"/>

# Database Layout - AlertR Manger Client Database

In the following the database layout of the AlertR Manger Client Database is described.


<a name="database_layout_db_manager_internals"/>

## Internals

Used for internal settings/options/values that should not be changed from the outside.

table: **internals**
* id (primary key)
* type
* value


<a name="database_layout_db_manager_options"/>

## Options

Used for options of the alert system (at the moment only if active or not).

table **options**
* id (primary key)
* type
* value


<a name="database_layout_db_manager_nodes"/>

## Nodes

Used for each client that connects to the server.

table **nodes**
* id (primary key)
* hostname (hostname of the client)
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)
* connected (0 = no, 1 = yes)
* version
* rev
* newestVersion (the newest version that is available in the configured repository)
* newestRev (the newest revision that is available in the configured repository)
* username (username used by the client; is also the unique identifier of the client)
* persistent (0 = no, 1 = yes)


<a name="database_layout_db_manager_sensors"/>

## Sensors

Used for each sensor watched by a client.

table **sensors**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* remoteSensorId (id used by the client for this sensor)
* description
* state (0 = normal, 1 = triggered)
* lastStateUpdated (unix timestamp)
* alertDelay
* dataType (gives the type of data the sensor holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_db_manager_sensors_alert_levels"/>

## SensorsAlertLevels

Used for the registered alert levels (you can think of an alert level as a group) for sensors.

table **sensorsAlertLevels**
* sensorId (id to the entry in the _sensors_ table, primary key)
* alertLevel (primary key)


<a name="database_layout_db_manager_sensors_data_int"/>

## SensorsDataInt

Used to store the integer data of the corresponding sensor.

table **sensorsDataInt**
* sensorId (id to the entry in the _sensors_ table, unique, primary key)
* data


<a name="database_layout_db_manager_sensors_data_float"/>

## SensorsDataFloat

Used to store the floating point data of the corresponding sensor.

table **sensorsDataFloat**
* sensorId (id to the entry in the _sensors_ table, unique, primary key)
* data


<a name="database_layout_db_manager_sensor_alerts"/>

## SensorAlerts

Used for a triggered sensor alert (will be stored for the time given in the configuration file).

table **sensorAlerts**
* id (primary key)
* sensorId (id to the entry in the _sensors_ table)
* state (0 = normal, 1 = triggered)
* description
* timeReceived (unix timestamp)
* changeState (0 = False, 1 = True)
* hasLatestData (0 = False, 1 = True)
* dataJson (json string that represents the optional data that was sent by the sensor during an alert)
* dataType (gives the type of data the sensor alert holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_db_manager_sensor_alerts_alert_levels"/>

## SensorAlertsAlertLevels

Used for the alert levels that are triggered by the sensor alert.

table **sensorAlertsAlertLevels**
* sensorAlertId (id to the entry in the _sensorAlerts_ table, primary key)
* alertLevel (primary key)


<a name="database_layout_db_manager_sensor_alerts_data_int"/>

## SensorAlertsDataInt

Used to store the integer data of the corresponding sensor.

table **sensorAlertsDataInt**
* sensorAlertId (id to the entry in the _sensorAlerts_ table, unique, primary key)
* data


<a name="database_layout_db_manager_sensor_alerts_data_float"/>

## SensorAlertsDataFloat

Used to store the floating point data of the corresponding sensor.

table **sensorAlertsDataFloat**
* sensorAlertId (id to the entry in the _sensorAlerts_ table, unique, primary key)
* data


<a name="database_layout_db_manager_alerts"/>

## Alerts

Used for each alert that is managed by a client.

table **alerts**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* remoteAlertId (id used by the client for this alert)
* description


<a name="database_layout_db_manager_alerts_alert_levels"/>

## AlertsAlertLevels

Used for the registered alert levels (you can think of an alert level as a group) for registered alerts.

table **alertsAlertLevels**
* alertId (id to the entry in the _alerts_ table, primary key)
* alertLevel (primary key)


<a name="database_layout_db_manager_managers"/>

## Managers

Used for all registered manager clients.

table **managers**
* id (primary key)
* nodeId (id to the entry in the _nodes_ table)
* description


<a name="database_layout_db_manager_alert_levels"/>

## AlertLevels

Used for all registered manager clients.

table **alertLevels**
* alertLevel (primary key)
* name
* triggerAlways (sets if this alert level always triggers a sensor alert) (0 = no, 1 = yes)
* instrumentation_active (0 = no, 1 = yes)
* instrumentation_cmd
* instrumentation_timeout


<a name="database_layout_db_manager_events"/>

## Events

Used to store all received events.

table **events**
* id (primary key)
* timeOccurred (unix timestamp)
* type (type of the event)


<a name="database_layout_db_manager_events_sensor_alert"/>

## EventsSensorAlert

Used to store all sensor alert events.

table **eventsSensorAlert**
* eventId (id to the entry in the _events_ table, primary key)
* description
* state (0 = normal, 1 = triggered)
* dataType (gives the type of data the sensor alert holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_db_manager_events_state_change"/>

## EventsStateChange

Used to store all state change events.

table **eventsStateChange**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* description
* state (0 = normal, 1 = triggered)
* dataType (gives the type of data the sensor holds and consequentially where to find it: 0 = none, 1 = int, 2 = float)


<a name="database_layout_db_manager_events_connected_change"/>

## EventsConnectedChange

Used to store all connected change events.

table **eventsConnectedChange**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)
* connected (0 = no, 1 = yes)


<a name="database_layout_db_manager_events_sensor_timeout"/>

## EventsSensorTimeOut

Used to store all sensor time out events.

table **eventsSensorTimeOut**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* description
* state (0 = normal, 1 = triggered)


<a name="database_layout_db_manager_events_new_version"/>

## EventsNewVersion

Used to store all new version available events.

table **eventsNewVersion**
* eventId (id to the entry in the _events_ table, primary key)
* usedVersion
* usedRev
* newVersion
* newRev
* instance (i.e., alertClientDbus or sensorClientFIFO)
* hostname


<a name="database_layout_db_manager_events_new_option"/>

## EventsNewOption

Used to store all new option appeared events.

table **eventsNewOption**
* id
* eventId (id to the entry in the _events_ table)
* type
* value


<a name="database_layout_db_manager_events_new_node"/>

## EventsNewNode

Used to store all new node appeared events.

table **eventsNewNode**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)


<a name="database_layout_db_manager_events_new_sensor"/>

## EventsNewSensor

Used to store all new sensor appeared events.

table **eventsNewSensor**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* description
* state (0 = normal, 1 = triggered)


<a name="database_layout_db_manager_events_new_alert"/>

## EventsNewAlert

Used to store all new alert appeared events.

table **eventsNewAlert**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* description


<a name="database_layout_db_manager_events_new_manager"/>

## EventsNewManager

Used to store all new manager appeared events.

table **eventsNewManager**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* description


<a name="database_layout_db_manager_events_change_option"/>

## EventsChangeOption

Used to store all option change events.

table **eventsChangeOption**
* eventId (id to the entry in the _events_ table, primary key)
* type
* oldValue
* newValue


<a name="database_layout_db_manager_events_change_node"/>

## EventsChangeNode

Used to store all node change events.

table **eventsChangeNode**
* eventId (id to the entry in the _events_ table, primary key)
* oldHostname
* oldNodeType (sensor, alert, manager)
* oldInstance (i.e., alertClientDbus or sensorClientFIFO)
* oldVersion
* oldRev
* oldUsername
* newHostname
* newNodeType (sensor, alert, manager)
* newInstance (i.e., alertClientDbus or sensorClientFIFO)
* newVersion
* newRev
* newUsername


<a name="database_layout_db_manager_events_change_sensor"/>

## EventsChangeSensor

Used to store all sensor change events.

table **eventsChangeSensor**
* eventId (id to the entry in the _events_ table, primary key)
* oldAlertDelay
* oldDescription
* oldRemoteSensorId (id used by the client for this sensor)
* newAlertDelay
* newDescription
* newRemoteSensorId (id used by the client for this sensor)


<a name="database_layout_db_manager_events_change_alert"/>

## EventsChangeAlert

Used to store all alert change events.

table **eventsChangeAlert**
* eventId (id to the entry in the _events_ table, primary key)
* oldDescription
* oldRemoteAlertId (id used by the client for this alert)
* newDescription
* newRemoteAlertId (id used by the client for this alert)


<a name="database_layout_db_manager_events_change_manager"/>

## EventsChangeManager

Used to store all manager change events.

table **eventsChangeManager**
* eventId (id to the entry in the _events_ table, primary key)
* oldDescription
* newDescription


<a name="database_layout_db_manager_events_delete_node"/>

## EventsDeleteNode

Used to store all node delete events.

table **eventsDeleteNode**
* eventId (id to the entry in the _events_ table, primary key)
* hostname
* nodeType (sensor, alert, manager)
* instance (i.e., alertClientDbus or sensorClientFIFO)


<a name="database_layout_db_manager_events_delete_sensor"/>

## EventsDeleteSensor

Used to store all sensor delete events.

table **eventsDeleteSensor**
* eventId (id to the entry in the _events_ table, primary key)
* description


<a name="database_layout_db_manager_events_delete_alert"/>

## EventsDeleteAlert

Used to store all alert delete events.

table **eventsDeleteAlert**
* eventId (id to the entry in the _events_ table, primary key)
* description


<a name="database_layout_db_manager_events_delete_manager"/>

## EventsDeleteManager

Used to store all manager delete events.

table **eventsDeleteManager**
* eventId (id to the entry in the _events_ table, primary key)
* description


<a name="database_layout_db_manager_events_data_int"/>

## EventsDataInt

Used to store the integer data of the corresponding event.

table **eventsDataInt**
* eventId (id to the entry in the _events_ table, unique, primary key)
* data


<a name="database_layout_db_manager_events_data_float"/>

## EventsDataFloat

Used to store the floating point data of the corresponding event.

table **eventsDataFloat**
* eventId (id to the entry in the _events_ table, unique, primary key)
* data