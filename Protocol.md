# Protocol

In this document the protocol schematics for version 0.700 are shown.


# Table of Contents

[Protocol Schematics: AlertR System](#protocol_schematics_alertr)
* [Client: All (General)](#protocol_schematics_all)
  * [Error Response](#protocol_schematics_all_error)
  * [Communication Initialization (First Part)](#protocol_schematics_all_init)
  * [Ping Request](#protocol_schematics_ping)
* [Client: Sensor](#protocol_schematics_sensor)
  * [Communication Initialization (Second Part)](#protocol_schematics_sensor_init)
  * [Sensor Status Update](#protocol_schematics_sensor_update)
  * [Sensor Alert Triggered](#protocol_schematics_sensor_sensoralert)
    * [Optional Data](#protocol_schematics_sensor_sensoralert_optionaldata)
      * [Sensor Client Executer](#protocol_schematics_sensor_sensoralert_optionaldata_sensorexecuter)
      * [Sensor Client FIFO](#protocol_schematics_sensor_sensoralert_optionaldata_sensorfifo)
      * [Sensor Client iCalendar](#protocol_schematics_sensor_sensoralert_optionaldata_sensoricalendar)
      * [Sensor Client Ping](#protocol_schematics_sensor_sensoralert_optionaldata_sensorping)
      * [Sensor Client Raspberry Pi](#protocol_schematics_sensor_sensoralert_optionaldata_sensorraspberrypi)
      * [Sensor Client Weather Service](#protocol_schematics_sensor_sensoralert_optionaldata_sensorweather)
      * [Server Internal Sensor "Node Timeout"](#protocol_schematics_sensor_sensoralert_optionaldata_servernodetimeout)
      * [Server Internal Sensor "Sensor Timeout"](#protocol_schematics_sensor_sensoralert_optionaldata_serversensortimeout)
      * [Server Internal Sensor "Version Informer"](#protocol_schematics_sensor_sensoralert_optionaldata_serverversion)
  * [State Change Of Sensor](#protocol_schematics_sensor_statechange)
* [Client: Manager](#protocol_schematics_manager)
  * [Communication Initialization (Second Part)](#protocol_schematics_manager_init)
  * [Alert System State Update](#protocol_schematics_manager_update)
  * [Option Change](#protocol_schematics_manager_option)
  * [Sensor Alert Triggered](#protocol_schematics_manager_sensoralert)
  * [State Change Of Sensor](#protocol_schematics_manager_statechange)
* [Client: Alert](#protocol_schematics_alert)
  * [Communication Initialization (Second Part)](#protocol_schematics_alert_init)
  * [Sensor Alert Triggered](#protocol_schematics_alert_sensoralert)
  * [Sensor Alerts Deactivated](#protocol_schematics_alert_sensoralertsoff)

[Protocol Schematics: AlertR Server Alert Level Instrumentation](#protocol_schematics_server_alert_level_instrumentation)
* [Script Argument](#protocol_schematics_server_alert_level_instrumentation_arg)
* [Script Return Values](#protocol_schematics_server_alert_level_instrumentation_return)

[Protocol Schematics: AlertR Sensor Client FIFO](#protocol_schematics_fifo_sensor)
* [Sensor Alert Triggered](#protocol_schematics_fifo_sensor_sensoralert)
* [State Change Of Sensor](#protocol_schematics_fifo_sensor_statechange)

[Protocol Schematics: AlertR Sensor Client Executer](#protocol_schematics_executer_sensor)
* [Sensor Alert Triggered](#protocol_schematics_executer_sensor_sensoralert)
* [State Change Of Sensor](#protocol_schematics_executer_sensor_statechange)

[Protocol Schematics: AlertR Manager Client Database](#protocol_schematics_manager_database)
* [Option Change](#protocol_schematics_manager_database_option)

[Protocol Schematics: AlertR Alert Client Push Notification](#protocol_schematics_alert_push)
* [Push Notification](#protocol_schematics_alert_push_notification)


<a name="protocol_schematics_alertr"/>

# Protocol Schematics: AlertR System

The RTS/CTS messages are inspired from the WiFi standards. The used connection between client and server are a shared channel. Every side can start the communication any time. This means server and client can collide when they start to communicate with each other. In order to prevent this, the communication initiator has to request the channel (RTS - request-to-send) and the other side has to grant the channel (CTS - clear-to-send). When both parties collide during the RTS/CTS messages, each one backoffs a random time between 0 and 1 second. This assures that only one party will get the channel at a given time.


<a name="protocol_schematics_all"/>

## Client: All (General)


<a name="protocol_schematics_all_error"/>

### Error Response

The error response of a client or server.

```python
c->s/s->c:
{
    # unixtimestamp of client/server utc
    "clientTime"/"serverTime": <int>,

    # type of message this one respond to
    "message": <string>,

    # error description message
    "error": <string>,
}
```


<a name="protocol_schematics_all_init"/>

### Communication Initialization (First Part)

A client initializes communication to the server (all clients).

```python
# First part: version verification and authentication
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the registration
    # "c->s" message).
    "size": <int>,

    "message": "initialization",

    "payload": {
        "type": "request",

        # x.y for example 0.700
        "version": <float>,

        "rev": <int>

        "username": <string>,

        "password": <string>,
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "initialization",

    "payload": {
        "type": "response",

        "result": "ok",

        # x.y for example 0.700
        "version": <float>,

        "rev": <int>
    }
}

# Second part: registration
# for the details of the registration part of the communication look in the section of each client
```


<a name="protocol_schematics_ping"/>

### Ping Request

A client Ping request that is sent to the server.

```python
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "ping",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "ping",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "ping",

    "payload": {
        "type": "request",
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "ping",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_sensor"/>

## Client: Sensor


<a name="protocol_schematics_sensor_init"/>

### Communication Initialization (Second Part)

The client initializes the communication to the server.

```python
# First part: version verification and authentication
# For the details of the version verification and authentication part of the communication look in the "all clients" section.

# Second part: registration
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "initialization",

    "payload": {
        "type": "request",

        "hostname": <string>,
        "nodeType": "sensor",

        # Instance name, e.g., sensorClientPing>
        "instance": <string>,

        # Flag indicates if this client has constantly a connection
        # to the server or is allowed to go offline
        # (NOTE: sensor clients are always considered "persistent")
        # 0 => False
        # 1 => True
        "persistent": <int>,

        "sensors": [
            {
                "clientSensorId": <string>,
                "alertDelay": <int>,

                # List of Alert Levels the Sensor belongs to.
                "alertLevels": [<int>, <int>, ...]

                "description": <string>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            {
                "clientSensorId": <string>,
                "alertDelay": <int>,

                # List of Alert Levels the Sensor belongs to.
                "alertLevels": [<int>, <int>, ...]

                "description": <string>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            # [...]
        ]
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "initialization",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_sensor_update"/>

### Sensor Status Update

The client sends a complete sensor status update.

```python
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "status",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "status",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "status",

    "payload": {
        "type": "request",

        "sensors": [
            {
                "clientSensorId": <string>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            {
                "clientSensorId": <string>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            # [...]
        ]
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "status",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_sensor_sensoralert"/>

### Sensor Alert Triggered

The client sends the notification to the server that a sensor alert has been triggered.

```python
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "request",

        "clientSensorId": <int>,

        # 0 = normal, 1 = triggered
        "state": <int>,

        # Sets if optional data is set in Sensor Alert.
        "hasOptionalData": <bool>,

        # A dictionary that is only set if hasOptionalData is set.
        "optionalData": {...}

        # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
        "dataType": <int>,

        # Only set if dataType is not 0.
        "data": <None/int/float>,

        # Flag indicates if this sensor alert also holds
        # the data the sensor has. For example, the data send
        # with this alarm message could be the data that triggered
        # the alarm, but not necessarily the data the sensor
        # currently holds. Therefore, this flag indicates
        # if the data contained by this message is also the
        # current data of the sensor and can be used
        # to update the data the sensor has.
        "hasLatestData": <bool>,

        # Flag indicates if this sensor alert also changes
        # the state the sensor has. For example, a timeout sensor
        # could watch multiple hosts and has the state "triggered"
        # when at least one host has timed out. When one host
        # connects back and still at least one host is timed out,
        # the sensor can issue a sensor alert for the "normal"
        # state of the host that connected back, but the sensor
        # can still has the state "triggered".
        "changeState": <bool>,
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_sensor_sensoralert_optionaldata"/>

#### Optional Data

The optional data field is used by many sensors in order to give more detailed information about the occurred alarm. For example, the "message" attribute is used by multiple sensors to have a text message that can be displayed if the alert client supports it. The following gives a list of attributes that different sensors will send with their sensor alert message as optional data.


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensorexecuter"/>

##### Sensor Client Executer

This optional data is sent when the executer sensor does not parse the output of the command.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # Exit code of command process as integer.
    "exitCode": <int>
}

# [...]

```

__IMPORTANT__: When the output of the executed command is parsed (configuration setting for the executer sensor) then the executed command decides the optional data that is sent with the sensor alert message. Please refer to the [protocol schematics for the executer sensor](#protocol_schematics_executer_sensor_sensoralert) to see how to send optional data.


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensorfifo"/>

##### Sensor Client FIFO

When the data written into the FIFO file contains the optional data field, then the sensor alert that is sent will also contain it. Please refer to the [protocol schematics for the FIFO sensor](#protocol_schematics_fifo_sensor_sensoralert) to see how to send optional data.


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensoricalendar"/>

##### Sensor Client iCalendar

This optional data is sent when a reminder triggers an alarm.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # name of the calendar as string
    "calendar": <string>,

    "type": "reminder",

    # title of the event as string
    "title": <string>,

    # description of the event as string
    "description": <string>,

    # location of the event as string
    "location": <string>,

    # unix timestamp (UTC) when reminder of calendar event triggered
    "trigger": <int>,

    # unix timestamp (UTC) when calendar event starts
    "start": <int>,
}

# [...]

```

This optional data is sent when fetching the calendar fails multiple times.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # name of the calendar as string
    "calendar": <string>, 

    "type": "timeout",
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensorping"/>

##### Sensor Client Ping

This optional data is sent when the ping sensor triggers an alarm.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {

    # address of host pinged as string
    "host": <string>,

    # processtimeout/reachable/notreachable
    "reason": <string>, 

    # exit code of ping process as integer
    "exitCode": <int>,
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensorraspberrypi"/>

##### Sensor Client Raspberry Pi

This optional data is sent when an alarm for a DS18b20 sensor occurs.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {

    # name of DS18b20 sensor as string
    "sensorName": <string>,
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_sensorweather"/>

##### Sensor Client Weather Service

This optional data is sent when an alarm is generated by a temperature or humidity sensor.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # country as string
    "country": <string>,

    # city as string
    "city": <string>,

    # longitude of the city
    "lon": <float>,

    # latitude of the city
    "lat": <float>,

    # temperature/humidity
    "type": <string>,
}

# [...]

```

This optional data is sent when an alarm is generated by a temperature forecast sensor.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # country as string
    "country": <string>,

    # city as string
    "city": <string>,

    # longitude of the city
    "lon": <float>,

    # latitude of the city
    "lat": <float>,

    "type": "forecasttemp",

    # LOW/HIGH
    "kind": <string>,

    # day of forecast as integer
    "day": <int>,
}

# [...]

```

This optional data is sent when an alarm is generated by a rain forecast sensor.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # country as string
    "country": <string>,

    # city as string
    "city": <string>,

    # longitude of the city
    "lon": <float>,

    # latitude of the city
    "lat": <float>,

    "type": "forecastrain",

    # day of forecast as integer
    "day": <int>,
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_servernodetimeout"/>

##### Server Internal Sensor "Node Timeout"

This optional data is sent when a node timed out.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # hostname of node as string
    "hostname": <string>,

    # username of node as string
    "username": <string>,

    # instance of node as string
    "instance": <string>,

    # type of node as string
    "nodeType": <string>,
}

# [...]

```

This optional data is sent when a node has reconnected.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # hostname of node as string
    "hostname": <string>,

    # username of node as string
    "username": <string>,

    # instance of node as string
    "instance": <string>,

    # type of node as string
    "nodeType": <string>,
}

# [...]

```

This optional data is sent when at least one node is still timed out after a longer time period.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    "nodes": [
        {
            # hostname of node as string
            "hostname": <string>,

            # username of node as string
            "username": <string>,

            # instance of node as string
            "instance": <string>,

            # type of node as string
            "nodeType": <string>,
        },

        {
            # hostname of node as string
            "hostname": <string>,

            # username of node as string
            "username": <string>,

            # instance of node as string
            "instance": <string>,

            # type of node as string
            "nodeType": <string>,
        },

        # [...]
    ],
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_serversensortimeout"/>

##### Server Internal Sensor "Sensor Timeout"

This optional data is sent when a sensor timed out.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # description of the sensor as string
    "description": <string>,

    # hostname of node as string
    "hostname": <string>,

    # username of node as string
    "username": <string>,

    # instance of node as string
    "instance": <string>,

    # type of node as string
    "nodeType": <string>,
}

# [...]

```

This optional data is sent when a sensor has reconnected.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # description of the sensor as string
    "description": <string>,
    
    # hostname of node as string
    "hostname": <string>,

    # username of node as string
    "username": <string>,

    # instance of node as string
    "instance": <string>,

    # type of node as string
    "nodeType": <string>,
}

# [...]

```

This optional data is sent when at least one sensor is still timed out after a longer time period.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    "sensors": [
        {
            # description of the sensor as string
            "description": <string>,
            
            # hostname of node as string
            "hostname": <string>,

            # username of node as string
            "username": <string>,

            # instance of node as string
            "instance": <string>,

            # type of node as string
            "nodeType": <string>,

            # sensor's last update as unix timestamp integer
            "lastStateUpdated": <int>,
        },

        {
            # description of the sensor as string
            "description": <string>,
            
            # hostname of node as string
            "hostname": <string>,

            # username of node as string
            "username": <string>,

            # instance of node as string
            "instance": <string>,

            # type of node as string
            "nodeType": <string>,

            # sensor's last update as unix timestamp integer
            "lastStateUpdated": <int>,
        },

        # [...]
    ],
}

# [...]

```


<a name="protocol_schematics_sensor_sensoralert_optionaldata_serverversion"/>

##### Server Internal Sensor "Version Informer"

This optional data is sent when a new version is available.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,

    # hostname of node as string
    "hostname": <string>,

    # username of node as string
    "username": <string>,

    # instance of node as string
    "instance": <string>,

    # type of node as string
    "nodeType": <string>,

    # version of node as float
    "version": <float>,

    # revision of node as integer
    "rev": <int>,

    # new available version of node as float
    "newVersion": <float>,

    # new available revision of node as integer
    "newRev": <int>,
}

# [...]

```

This optional data is sent when at least one node had an update available and now all nodes were updated and have the newest version.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,
}

# [...]

```

This optional data is sent when the online update check failed multiple times in a row.

```python

# [...]

# Only sent/processed when hasOptionalData = true.
# Contains additional to sensor specific data.
"optionalData": {
    # message string
    "message": <string>,
}

# [...]

```


<a name="protocol_schematics_sensor_statechange"/>

### State Change Of Sensor

The client sends the notification to the server that the state of a sensor has changed (only sent if no sensor alert was triggered).

```python
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "statechange",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "request",

        "clientSensorId": <string>,

        # 0 => normal
        # 1 => triggered
        "state": <int>,

        # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
        "dataType": <int>,

        # Only set if dataType is not 0.
        "data": <None/int/float>,
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_manager"/>

## Client: Manager


<a name="protocol_schematics_manager_init"/>

### Communication Initialization (Second Part)

```python
# First part: version verification and authentication
# for the details of the version verification and authentication part of the communication look in the "all clients" section

# Second part: registration
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "initialization",

    "payload": {
        "type": "request",

        "hostname": <string>,
        "nodeType": "sensor",

        # Instance name, e.g., managerClientConsole>
        "instance": <string>,

        # Flag indicates if this client has constantly a connection
        # to the server or is allowed to go offline
        # (NOTE: sensor clients are always considered "persistent")
        # 0 => False
        # 1 => True
        "persistent": <int>,

        "manager": {
            "description": <string>,
        }
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "initialization",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}

# When successfully registered, a complete alert system state is sent to the client.
```


<a name="protocol_schematics_manager_update"/>

### Alert System State Update

A complete alert system state update is sent from the server to the client.

```python
s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "s->c" message).
    "size": <int>,

    "message": "status",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "status",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}


s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "status",

    "payload": {
        "type": "request",

        "options": [
            {
                "type": <string>,
                "value": <float>,
            },

            {
                "type": <string>,
                "value": <float>,
            },

            # [...]
        ],

        "nodes": [
            {
                "nodeId": <int>,

                "hostname": <string>,

                "nodeType": <string>,

                "instance": <string>,

                # 1 => connected
                # 0 => disconnected
                "connected": <int>,

                "version": <float>,

                "rev": <int>,

                "username": <string>,

                # 0 => False
                # 1 => True
                "persistent": <int>,
            },

            {
                "nodeId": <int>,

                "hostname": <string>,

                "nodeType": <string>,

                "instance": <string>,

                # 1 => connected
                # 0 => disconnected
                "connected": <int>,

                "version": <float>,

                "rev": <int>,

                "username": <string>,

                # 0 => False
                # 1 => True
                "persistent": <int>,
            },

            # [...]

        ],

        "sensors": [
            {
                "nodeId": <int>,

                "sensorId": <int>,

                "alertDelay": <int>,

                "alertLevels": [<int>, <int>, ...],

                "description": <string>,

                "lastStateUpdated": <int>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # ID used by the client for this sensor.
                # The same as the clientSensorId in other messages.
                "remoteSensorId": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            {
                "nodeId": <int>,

                "sensorId": <int>,

                "alertDelay": <int>,

                "alertLevels": [<int>, <int>, ...],

                "description": <string>,

                "lastStateUpdated": <int>,

                # 0 => normal
                # 1 => triggered
                "state": <int>,

                # ID used by the client for this sensor.
                # The same as the clientSensorId in other messages.
                "remoteSensorId": <int>,

                # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
                "dataType": <int>,

                # Only set if dataType is not 0.
                "data": <None/int/float>,
            },

            # [...]
        ],

        "managers": [
            {
                "nodeId": <int>,

                "managerId": <int>,

                "description": <string>,
            },

            {
                "nodeId": <int>,

                "managerId": <int>,

                "description": <string>,
            },

            # [...]
        ],

        "alerts": [
            {
                "nodeId": <int>,

                "alertId": <int>,

                "description": <string>,

                "alertLevels": [<int>, <int>, ...],

                # ID used by the client for this alert.
                # The same as the clientAlertId in other messages.
                "remoteAlertId": <int>,
            },

            {
                "nodeId": <int>,

                "alertId": <int>,

                "description": <string>,

                "alertLevels": [<int>, <int>, ...],

                # ID used by the client for this alert.
                # The same as the clientAlertId in other messages.
                "remoteAlertId": <int>,
            },

            # [...]
        ],

        "alertLevels": [
            {
                "alertLevel": <int>,

                "name": <string>,

                # 0 => False
                # 1 => True
                "triggerAlways": <int>,

                "instrumentation_active": <bool>,

                "instrumentation_cmd": <string>,

                "instrumentation_timeout": <int>,
            },

            {
                "alertLevel": <int>,

                "name": <string>,

                # 0 => False
                # 1 => True
                "triggerAlways": <int>,

                "instrumentation_active": <bool>,

                "instrumentation_cmd": <string>,

                "instrumentation_timeout": <int>,
            },

            # [...]
        ],
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "status",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_manager_option"/>

### Option Change

The client sends an option change to the server.

```python
c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "option",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "option",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "option",

    "payload": {
        "type": "request",

        "optionType": <string>,

        "value": <float>,

        "timeDelay": <int>,
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "option",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_manager_sensoralert"/>

### Sensor Alert Triggered

The server sends the notification to the client that a sensor alert has been triggered.

```python
s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "clientTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "request",

        "sensorId": <int>,

        "alertLevels": [<int>, <int>, ...],

        "description": <string>,

        # 0 = normal, 1 = triggered
        "state": <int>,

        # Sets if optional data is set in Sensor Alert.
        "hasOptionalData": <bool>,

        # A dictionary that is only set if hasOptionalData is set.
        "optionalData": {...}

        # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
        "dataType": <int>,

        # Only set if dataType is not 0.
        "data": <None/int/float>,

        # Flag indicates if this sensor alert also holds
        # the data the sensor has. For example, the data send
        # with this alarm message could be the data that triggered
        # the alarm, but not necessarily the data the sensor
        # currently holds. Therefore, this flag indicates
        # if the data contained by this message is also the
        # current data of the sensor and can be used
        # to update the data the sensor has.
        "hasLatestData": <bool>,

        # Flag indicates if this sensor alert also changes
        # the state the sensor has. For example, a timeout sensor
        # could watch multiple hosts and has the state "triggered"
        # when at least one host has timed out. When one host
        # connects back and still at least one host is timed out,
        # the sensor can issue a sensor alert for the "normal"
        # state of the host that connected back, but the sensor
        # can still has the state "triggered".
        "changeState": <bool>,
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "sensoralert",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_manager_statechange"/>

### State Change Of Sensor

The server sends the notification to the client that the state of a sensor has changed (only sent if no sensor alert was triggered).

```python
s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    # Size refers to the next message send by the initator
    # to the receiver (in this case the next "c->s" message).
    "size": <int>,

    "message": "statechange",

    "payload": {
        "type": "rts"

        # Unique ID
        "id": <int>
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "cts"

        # Unique ID from the rts message.
        "id": <int>
    }
}

s->c:
{
    # unixtimestamp of server utc
    "serverTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "request",

        "sensorId": <string>,

        # 0 => normal
        # 1 => triggered
        "state": <int>,

        # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
        "dataType": <int>,

        # Only set if dataType is not 0.
        "data": <None/int/float>,
    }
}

c->s:
{
    # unixtimestamp of client utc
    "clientTime": <int>,

    "message": "statechange",

    "payload": {
        "type": "response"
        "result": "ok"
    }
}
```


<a name="protocol_schematics_alert"/>

## Client: Alert


<a name="protocol_schematics_alert_init"/>

### Communication Initialization (Second Part)

The client initializes the communication to the server.

```python
# first version verification and authentication
# for the details of the version verification and authentication part of the communication look in the "all clients" section

# second registration
c->s:   json(
            dict(
                clientTime = <unixtimestamp of client utc>
                message = "initialization"
                payload = dict(
                    type = "request"
                    hostname = hostname
                    nodeType = "alert"
                    instance = <instance name, e.g. alertClientDbus>

                    # Flag indicates if this client has constantly a connection
                    # to the server or is allowed to go offline
                    # (NOTE: sensor clients are always considered "persistent")
                    persistent = (0 or 1)

                    alerts = list(
                        dict(
                            clientAlertId = clientAlertId
                            description = description
                            alertLevels = list(
                                alertLevel1,
                                alertLevel2,
                                [...]
                            )
                        ),
                        dict(
                            clientAlertId = clientAlertId
                            description = description
                            alertLevels = list(
                                alertLevel1,
                                alertLevel2,
                                [...]
                            )
                        ),
                        [...]
                    )
                )
            )
        )
s->c:   json(
            dict(
                serverTime = <unixtimestamp of server utc>
                message = "initialization"
                payload = dict(
                    type = "response"
                    result = "ok"
                )
            )
        )
```


<a name="protocol_schematics_alert_sensoralert"/>

### Sensor Alert Triggered

The server sends the notification to the client that a sensor alert has been triggered.

```python
s->c:   json(
            dict(
                serverTime = <unixtimestamp of server utc>

                # Size refers to the next message send by the initator
                # to the receiver (in this case the next "s->c" message).
                size = <size of message in Bytes>

                message = "sensoralert"
                payload = dict(
                    type = "rts"
                    id = <uniqueId>
                )
            )
        )
c->s:   json(
            dict(
                clientTime = <unixtimestamp of client utc>
                message = "sensoralert"
                payload = dict(
                    type = "cts"
                    id = <uniqueId from the rts message>
                )
            )
        )
s->c:   json(
            dict(
                serverTime = <unixtimestamp of server utc>
                message = "sensoralert"
                payload = dict(
                    type = "request"
                    alertLevels = list(
                        alertLevel1,
                        alertLevel2,
                        [...]
                    )
                    description = description

                    sensorId = sensorId

                    state = state (0 or 1)

                    hasOptionalData = (true or false)

                    # Only sent/processed when hasOptionalData = true.
                    # Contains additional to sensor specific data.
                    optionalData = dict(
                        # Optional: message that for example can be displayed
                        # by notification alert clients.
                        message = "message string"

                        [...]
                    )

                    # Gives the type of the carried data.
                    # If type is "none", data field is not set.
                    dataType = (0 = none, 1 = int, 2 = float)
                    data = <int/float> (not processed if type "none")

                    # Flag indicates if this sensor alert also holds
                    # the data the sensor has. For example, the data send
                    # with this alarm message could be the data that triggered
                    # the alarm, but not necessarily the data the sensor
                    # currently holds. Therefore, this flag indicates
                    # if the data contained by this message is also the
                    # current data of the sensor and can be used for example
                    # to update the data the sensor has.
                    hasLatestData = (true or false)

                    # Flag indicates if this sensor alert also changes
                    # the state the sensor has. For example, a timeout sensor
                    # could watch multiple hosts and has the state "triggered"
                    # when at least one host has timed out. When one host
                    # connects back and still at least one host is timed out,
                    # the sensor can issue a sensor alert for the "normal"
                    # state of the host that connected back, but the sensor
                    # can still has the state "triggered".
                    changeState = (true or false)
                )
            )
        )
c->s:   json(
            dict(
                clientTime = <unixtimestamp of client utc>
                message = "sensoralert"
                payload = dict(
                    type = "response"
                    result = "ok"
                )
            )
        )
```


<a name="protocol_schematics_alert_sensoralertsoff"/>

### Sensor Alerts Deactivated

The server sends to the client that all sensor alerts were deactivated.

```python
s->c:   json(
            dict(
                serverTime = <unixtimestamp of server utc>

                # Size refers to the next message send by the initator
                # to the receiver (in this case the next "s->c" message).
                size = <size of message in Bytes>

                message = "sensoralertsoff"
                payload = dict(
                    type = "rts"
                    id = <uniqueId>
                )
            )
        )
c->s:   json(
            dict(
                clientTime = <unixtimestamp of client utc>
                message = "sensoralertsoff"
                payload = dict(
                    type = "cts"
                    id = <uniqueId from the rts message>
                )
            )
        )
s->c:   json(
            dict(
                serverTime = <unixtimestamp of server utc>
                message = "sensoralertsoff"
                payload = dict(
                    type = "request"
                )
            )
        )
c->s:   json(
            dict(
                clientTime = <unixtimestamp of client utc>
                message = "sensoralertsoff"
                payload = dict(
                    type = "response"
                    result = "ok"
                )
            )
        )
```


<a name="protocol_schematics_server_alert_level_instrumentation"/>

# Protocol Schematics: AlertR Server Alert Level Instrumentation

The following describes the protocol that is used to communicate with the instrumentation scripts executed
by the AlertR server when Alert Level instrumentation is activated.


<a name="protocol_schematics_server_alert_level_instrumentation_arg"/>

### Script Argument

When the AlertR Server executes an Alert Level instrumentation script, it passes the Sensor Alert object as argument
in JSON format. The following shows the layout of this argument:

```python
{
    "sensorId": <int>,

    "sensorAlertId": <int>,

    "nodeId": <int>,

    "description": <string>,

    # Flag indicates if this sensor alert also holds
    # the data the sensor has. For example, the data send
    # with this alarm message could be the data that triggered
    # the alarm, but not necessarily the data the sensor
    # currently holds. Therefore, this flag indicates
    # if the data contained by this message is also the
    # current data of the sensor and can be used
    # to update the data the sensor has.
    "hasLatestData": <bool>,

    # Flag indicates if this sensor alert also changes
    # the state the sensor has. For example, a timeout sensor
    # could watch multiple hosts and has the state "triggered"
    # when at least one host has timed out. When one host
    # connects back and still at least one host is timed out,
    # the sensor can issue a sensor alert for the "normal"
    # state of the host that connected back, but the sensor
    # can still has the state "triggered".
    "changeState": <bool>,

    # Sets if optional data is set in Sensor Alert.
    "hasOptionalData": <bool>,

    # A dictionary that is only set if hasOptionalData is set.
    "optionalData": {...}
    
    # UTC timestamp when Sensor Alert was received.
    "timeReceived": <int>,

    # List of Alert Levels the Sensor Alert belongs to.
    "alertLevels": [<int>, <int>, ...],

    # List of Alert Levels the Sensor Alert triggers (satisfy trigger condition).
    "triggeredAlertLevels": [<int>, <int>, ...],

    # Delay this Sensor Alert has to wait.
    "alertDelay": <int>,

    # 0 = normal, 1 = triggered
    "state": <int>,

    # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
    "dataType": <int>,

    # Only set if dataType is not 0.
    "data": <None/int/float>,
}
```


<a name="protocol_schematics_server_alert_level_instrumentation_return"/>

### Script Return Values

When the instrumentation script finishes execution, it has to output the results. The results are again the
Sensor Alert object in JSON format. However, the instrumentation script has two options:

1. If the Sensor Alert should no longer be processed (meaning it will be suppressed) the following output should be created:

```python
{}
```

2. If the Sensor Alert was processed and necessary changes were performed, the following layout is expected.
__IMPORTANT:__ Note that some fields are immutable and cannot be changed by the instrumentation.

```python
{
    # IMMUTABLE
    "sensorId": <int>,

    # IMMUTABLE
    "sensorAlertId": <int>,

    # IMMUTABLE
    "nodeId": <int>,

    # IMMUTABLE
    "description": <string>,

    # Flag indicates if this sensor alert also holds
    # the data the sensor has. For example, the data send
    # with this alarm message could be the data that triggered
    # the alarm, but not necessarily the data the sensor
    # currently holds. Therefore, this flag indicates
    # if the data contained by this message is also the
    # current data of the sensor and can be used
    # to update the data the sensor has.
    "hasLatestData": <bool>,

    # Flag indicates if this sensor alert also changes
    # the state the sensor has. For example, a timeout sensor
    # could watch multiple hosts and has the state "triggered"
    # when at least one host has timed out. When one host
    # connects back and still at least one host is timed out,
    # the sensor can issue a sensor alert for the "normal"
    # state of the host that connected back, but the sensor
    # can still has the state "triggered".
    "changeState": <bool>,

    # Sets if optional data is set in Sensor Alert.
    "hasOptionalData": <bool>,

    # A dictionary that is only set if hasOptionalData is set.
    "optionalData": {...}
    
    # IMMUTABLE
    # UTC timestamp when Sensor Alert was received.
    "timeReceived": <int>,

    # IMMUTABLE
    # List of Alert Levels the Sensor Alert belongs to.
    "alertLevels": [<int>, <int>, ...],

    # IMMUTABLE
    # List of Alert Levels the Sensor Alert triggers (satisfy trigger condition).
    "triggeredAlertLevels": [<int>, <int>, ...],

    # IMMUTABLE
    # Delay this Sensor Alert has to wait.
    "alertDelay": <int>,

    # 0 = normal, 1 = triggered
    "state": <int>,

    # IMMUTABLE
    # Gives the type of the carried data (0 = none, 1 = int, 2 = float).
    "dataType": <int>,

    # Only set if dataType is not 0.
    "data": <None/int/float>,
}
```


<a name="protocol_schematics_fifo_sensor"/>

# Protocol Schematics: AlertR Sensor Client FIFO

The following describes the protocol that is used by the FIFO file of the
AlertR Sensor Client FIFO. An example implementation for this protocol is shown in the [Developer Tutorial for AlertR Sensor Client FIFO Write](Tutorial-Developer-SensorClientFIFOWrite).


<a name="protocol_schematics_fifo_sensor_sensoralert"/>

### Sensor Alert Triggered

A sensor alert is triggered either for the state "triggered" or "normal". Optional data can be sent with a sensor alert as well as data the sensor normally holds.

```python

json(
    dict(
        message = "sensoralert"
        payload = dict(

            # 0 => normal
            # 1 => triggered
            state = state (0 or 1)

            hasOptionalData = (true or false)

            # Only sent/processed when hasOptionalData = true.
            # Contains additional to sensor specific data.
            optionalData = dict(
                # Optional: message that for example can be displayed
                # by notification alert clients.
                message = "message string"

                [...]
            )

            # Gives the type of the carried data.
            # If type is "none", data field is not set.
            dataType = (0 = none, 1 = int, 2 = float)
            data = <int/float> (not processed if type "none")

            # Flag indicates if this sensor alert also holds
            # the data the sensor has. For example, the data send
            # with this alarm message could be the data that triggered
            # the alarm, but not necessarily the data the sensor
            # currently holds. Therefore, this flag indicates
            # if the data contained by this message is also the
            # current data of the sensor and can be used for example
            # to update the data the sensor has.
            hasLatestData = (true or false)

            # Flag indicates if this sensor alert also changes
            # the state the sensor has. For example, a timeout sensor
            # could watch multiple hosts and has the state "triggered"
            # when at least one host has timed out. When one host
            # connects back and still at least one host is timed out,
            # the sensor can issue a sensor alert for the "normal"
            # state of the host that connected back, but the sensor
            # can still has the state "triggered".
            changeState = (true or false)
        )
    )
)

```

Example on a bash shell (triggers a sensor alert with the state "triggered" that does not hold sensor data but has a message as optional data):

```bash

sqall@pc:~/alertR/sensorClientFIFO$ echo '{"message": "sensoralert", "payload": {"state": 1, "hasOptionalData": true, "optionalData": {"message": "test sensor alert"}, "dataType": 0, "hasLatestData": false, "changeState": true}}' > sensor0fifo

```


<a name="protocol_schematics_fifo_sensor_statechange"/>

### State Change Of Sensor

The state of the sensor is set to either "triggered" or "normal". The sensor can also hold data. This message only changes the state of the sensor but does not trigger a sensor alert.

```python

json(
    dict(
        message = "statechange"
        payload = dict(

            # 0 => normal
            # 1 => triggered
            state = state (0 or 1)

            # Gives the type of the carried data.
            # If type is "none", data field is not set.
            dataType = (0 = none, 1 = int, 2 = float)
            data = <int/float> (not processed if type "none")
        )
    )
)

```

Example on a bash shell (sets state of the sensor to "triggered" and also updates the integer data the sensor holds):

```bash

sqall@pc:~/alertR/sensorClientFIFO$ echo '{"message": "statechange", "payload": {"state": 1, "dataType": 1, "data": 42}}' > sensor0fifo

```


<a name="protocol_schematics_executer_sensor"/>

# Protocol Schematics: AlertR Sensor Client Executer

The following describes the protocol that is used by the executed command of the AlertR Sensor Client Executer. The executed command has to use the following protocol as generated output to control the sensor state. An example implementation for this protocol is shown in the [Developer Tutorial for AlertR Sensor Client Executer Processable Output](Tutorial-Developer-SensorClientExecuterProcessableOutput).


<a name="protocol_schematics_executer_sensor_sensoralert"/>

### Sensor Alert Triggered

A sensor alert is triggered either for the state "triggered" or "normal". Optional data can be sent with a sensor alert as well as data the sensor normally holds.

```python

json(
    dict(
        message = "sensoralert"
        payload = dict(

            # 0 => normal
            # 1 => triggered
            state = state (0 or 1)

            hasOptionalData = (true or false)

            # Only sent/processed when hasOptionalData = true.
            # Contains additional to sensor specific data.
            optionalData = dict(
                # Optional: message that for example can be displayed
                # by notification alert clients.
                message = "message string"

                [...]
            )

            # Gives the type of the carried data.
            # If type is "none", data field is not set.
            dataType = (0 = none, 1 = int, 2 = float)
            data = <int/float> (not processed if type "none")

            # Flag indicates if this sensor alert also holds
            # the data the sensor has. For example, the data send
            # with this alarm message could be the data that triggered
            # the alarm, but not necessarily the data the sensor
            # currently holds. Therefore, this flag indicates
            # if the data contained by this message is also the
            # current data of the sensor and can be used for example
            # to update the data the sensor has.
            hasLatestData = (true or false)

            # Flag indicates if this sensor alert also changes
            # the state the sensor has. For example, a timeout sensor
            # could watch multiple hosts and has the state "triggered"
            # when at least one host has timed out. When one host
            # connects back and still at least one host is timed out,
            # the sensor can issue a sensor alert for the "normal"
            # state of the host that connected back, but the sensor
            # can still has the state "triggered".
            changeState = (true or false)
        )
    )
)

```

Example output of an executed command (triggers a sensor alert with the state "triggered" that does not hold sensor data but has a message as optional data):

```bash
{"message": "sensoralert", "payload": {"state": 1, "hasOptionalData": true, "optionalData": {"message": "test sensor alert"}, "dataType": 0, "hasLatestData": false, "changeState": true}}

```


<a name="protocol_schematics_executer_sensor_statechange"/>

### State Change Of Sensor

The state of the sensor is set to either "triggered" or "normal". The sensor can also hold data. This message only changes the state of the sensor but does not trigger a sensor alert.

```python

json(
    dict(
        message = "statechange"
        payload = dict(

            # 0 => normal
            # 1 => triggered
            state = state (0 or 1)

            # Gives the type of the carried data.
            # If type is "none", data field is not set.
            dataType = (0 = none, 1 = int, 2 = float)
            data = <int/float> (not processed if type "none")
        )
    )
)

```

Example output of an executed command (sets state of the sensor to "triggered" and also updates the integer data the sensor holds):

```bash

{"message": "statechange", "payload": {"state": 1, "dataType": 1, "data": 42}}

```


<a name="protocol_schematics_manager_database"/>

# Protocol Schematics: AlertR Manager Client Database

The following describes the protocol that is used by the UNIX TCP socket
server of the AlertR Manager Client Database. In this case, "s" (server) is the AlertR Manager Client Database and "c" (client) is any entity that connects to the local UNIX TCP socket server of the AlertR Manager Client Database.


<a name="protocol_schematics_manager_database_option"/>

### Option Change

When the AlertR Manager Client Database receives this message, it forwards
the option change message to the server. Note, the only option that
is used at the moment is the "alertSystemActive" option with the value
0 or 1.

```python

c->s:   json(
            dict(
                message = "option"
                payload = dict(
                    optionType = type
                    value = value
                    timeDelay = timeDelay
                )
            )
        )
s->c:   json(
            dict(
                serverTime = <unixtimestamp of client utc>
                message = "option"
                payload = dict(
                    type = "response"
                    result = "ok"
                )
            )
        )
```


<a name="protocol_schematics_alert_push"/>

# Protocol Schematics: AlertR Alert Client Push Notification

The following describes the protocol that is used by the push notification service. In this case, "s" (server) is the alertr.de push service and "c" (client) is the AlertR Alert Client Push Notification (or any entity that directly connects to the push service).


<a name="protocol_schematics_alert_push_notification"/>

### Push Notification

When the AlertR Alert Client Push Notification receives a sensor alert, it generates a notification message and sends it to the alertr.de push service.

```python

c->s:   json(
            dict(
                username = alertr.de account username
                password = alertr.de account password
                channel = channel the notification is sent to
                version = 0.1
                data = ENCRYPTED_DATA
            )
        )
s->c:   json(
            dict(
                Code = error code
            )
        )
```

The ENCRYPTED_DATA is encrypted via a shared secret between the AlertR Alert Client Push Notification and the receiving devices. Only devices in possession of the shared secret are able to read the message. ENCRYPTED_DATA looks like the following:

```python

base64(
    16 bytes of random data as IV

    aes256_cbc(
        4 bytes of random data

        json(
            dict(
                sbj = Subject of the notification
                msg = Message
                tt = UTC time the sensor alert triggered
                ts = UTC time the notification was sent
                is_sa = is sensor alert? (true or false)
                st = state of the sensor alert (0 or 1)
            )
        )
    )
)

```
