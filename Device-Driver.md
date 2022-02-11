# Introduction 

Here is the description of the API for the CIAX-v2 software being used in MOIRCS motion control and CIAX system control. It provides ''Command line'' or ''Web'' user interface for the control system. It will control devices with human readable command or status. Each device driver will take care of an associated single device. Every single device is identified by the site name of three characters. The device driver has three layers of "frame (Frm)", "application (App) and "watch (Wat)". Their modules are running on its own thread. All the drivers for each site are also bundled in one process (''device server''). Device server can be run anywhere on a PC. All of the configuration files are written in XML.

# Improvement of Data Format 
The configuration of the devices of the older version of the CIAX driver had been described in CVS file. But the increase of various functional requirement had been exceeded its limit of notation. While there had been avoiding these problems sometimes with a tricky technique, it was done a resolution to upgrade the format of the configuration file to XML. Also, the format for communication should also match the modern standards, it was decided to adopt the JSON format. By using XML format for the configuration file, we get the following advantages.
* There are many tools for handling XML files.
* The XML format can be strictly specified by XML schema and validate a configuration data.
* Easy to describe for asynchronous motion.

# Software Layers 
There are three layers in the device driver. Frame, Application and Watch layer. All the layer have status channel to serve own status open to the public in http protocol .  Frame and Application layer have command channel to the upper layer or user client individually via UPD/IP protocol.
## Frame Layer 
[[File:CIAX Field.PNG|thumb|Status Conversion from Response frame to Fields]]
Frame layer communicates to the devices directly via streaming I/O in hardware level. The communication method to the device can be Ethernet (TCP/UDP), RS-232C by using 'socat' or another CLI command. The configuration of Frame layer is identified by the command/response frame format on the communication protocol (not exactly corresponding to the model number of the devices.). It will send a command specific to the device and receive the response data and store into the server as a raw data (Fields). The command response of this layer will be blocked until the device response comes back.

※ 'socat' is a command line application that converts the network communication or serial communication to the stream.

```
 Example:
 socat - tcp:hostname:9999 (TCP Socket)
 socat - /dev/ttyS0,clocal,echo=0,ixon=0,icrnl=0,b9600,cs8 (RS232C)
```

## Application Layer 
[[File:CIAX Status.PNG|thumb|Status Conversion from Frm layer to App layer]]
Application Layer communicates to both user level and Frame Layer side. It translates from more abstract command of the user client to raw commands for Frame Layer. Also, it translates the status of Frame Layer (Fields) to more significant data with labeling and classifying (highlighting).
The command communication on this layer will absorb the timing of Frame Layer response. When this layer receives the command from the upper layer, it sends the generated multiple Frame layer commands to its own buffer and immediately returns to the standby state. The buffer (command queue) is a bridge between Frame layer and Application layer. The "App" command will be associated with the priority like "emergency stop", "user operation" or "Automated status update". The lower level (Frm) commands will be re-ordered by their priority and put into the buffer. In case of being detected duplicated command in the buffer, the later command will be ignored.

## Watch Layer 
Watch Layer doesn't communicate with user level. It handles the Application Layer automatically depending on those status (Event driven). It works as a regular status updater on the data acquisition devices. For the motor driving devices, it will block the duplicated commands, set the emergency stop command for interrupt ('stop' command will be rewritten by this) and set more frequently update during the motor moving. And some complicated procedure in the protocol like three-way handshake will be done in this layer. You can get the status of this layer from http.

# Communication Protocol 
[[File:CIAX Protocol.png|thumb|CIAX Communication Protocol]]
There are two channels to connect with the server, which is ''Command channel'' and ''Status channel''. Those data format is JSON for ease of importing to JavaScript.
*''Command channel''
*: handles the client command and server response. The command includes a status update request or other motion commands in order to drive the devices. The response contains only server status (command acceptance, server internal error message, command queue contents, etc.). Note that the response of Command Channel doesn't include any of device status. (Device error, motion info. Even if device gets a fatal error, the command response doesn't show any error.) It will take place on UDP communication.
*''Status channel''
*: gives the device status including device error, motion states, etc. The device status is still given by HTTP protocol. You can find the status of specific URL on the server.

***Communication channel***

| Channel | protocol | Request from client | Server vs. Client | Response from server |
| --- | --- | --- | --- | --- |
| Command | UDP | control command | 1:1 | Server error message. Busy or not for command acceptance. Command queue contents. Vital sign of the threads. Communication status to the device. |
| Status | HTTP | HTTP get request | 1:n | Device status (Motion status, Device Error, etc.) |

For MOIRCS, see [https://docs.google.com/spreadsheets/d/1zeyvDQuaoTdHhBrJcI011tNdiq-br_RlU2ts0-mUlmQ/edit?usp=sharing Google Spreadsheet] for the specific data items.

## Command Channel Communication 
The Command Channel is served on UDP protocol. The benefit of UDP communication is as follows.
* Robust to the communication failure. (Just re-send for communication error. No congestion like TCP.)
* Fast, lightweight, simple and secure for 1:1 communication in LAN.
Basically, the client needs to connect to specific port with UDP on the server. The client will send status update request or control request. "App" and "Frm" layer have the command channel (Assigned specific UDP port number).

### Request Data 
The format of request data is an array of command and parameters in JSON.
```
 Example:
 ["abs","1","1"]
```
### Response Data 
After sending a request, the response is immediately given from the server. The response data is also given in JSON object that includes information of the command acceptance and server status like busy status, error status.
```
 Example:
 {"msg":"ISSUED","busy":true,"queue":["upd"],"watch":true,"auto":true,"comerr":false}
```
For "App" layer, the response data will be written out to ''server_site_[site].json'' besides UDP transmission.

***Server Response for App Layer***
 
| Key | Value(Example) | Description|
| --- | --- | --- |
| time | Integer | Timestamp (microsecond)|
| id | (mix) | Site ID|
| auto | true/false | Regular Update Thread is Active? (Usually true)|
| action | true/false | Latest command type is ''action'' (Takes time to end motion)|
| watch | true/false | Event Driven Thread is Active? (Usually true)|
| busy | true/false | Frm Layer is Busy? (Waiting for the response?). The command is added to the queue whatever.|
| queue | array | Command queue (Processing or waiting commands.)|
| commerr | true/false | Communication error with the device (Normally false)|
| msg | Text | Server Message (Command accepted(issued) or rejected.)|

For example, MOIRCS turret motor (mix) has 6 axes in one driver. But the server response doesn't include command result information about individual motor status (motor error or moving). The server response merely gives you the command validation result (format is OK or not, the parameter range is OK or not, duplicated motion command is rejected) and another server status at that time regardless of the issued command. All the result of the individual motor motions (busy or not) is in the Status file. So the command blocking (waiting) for the individual motors will be handled by the client side. Note that, the 'isu' status in the server response doesn't mean the motor busy status. It is the busy status for Frm layer thread.

For "Frm" layer, the response data will be written out to ''server_dev_[site].json'' besides UDP transmission. The server response will be blocked during waiting for the device's response in this layer, unlike App layer response.

***Server Response for Frm Layer***
 
| Key | Value(Example) | Description |
| --- | --- | --- |
| time | Integer | Timestamp (microsecond)
| id | (mix) | Site ID
| host | (moircsobcp) | Server host name
| ioerr | true/false | Open Stream Failure flag. (Normally false)
| commerr | true/false | Communication error with the device (Normally false)
| msg | Text | Server Message (Command accepted(issued) or rejected.)

### Data flow in Command Channel 
[[file:CIAX-XML-TimingChart.png|thumb|Timing Chart of Data Flow]]
The data flow of the request and response is shown in the chart. The text circled in oval represents the process of generating data. The oval above the horizontal line represents a status. The oval under the horizontal line represents the generated commands. As the receiving command from 'User', 'App' layer module generated a bundle of 'Frm' layer commands and send it to the ''command buffer''. And it sends back a response as soon as possible to 'User'. 'Frm' layer will send multiple commands to the device via stream I/O. Each response frame of stream updates the ''field data''. After finishing the bundle of command, 'App' layer flushes the ''command buffer'' and generates the ''status data'' by converting the ''field data'' with accumulated changes. At the same time, the symbolized message and type of data (Class) is generated and put into the status files. Busy status of the response doesn't relate to the device motion states. It merely represents the situation of waiting for the device response. 'Watch' layer is watching the status. It detects some specific status change (event) and takes an action as it is specified. Usually, it performs the frequent update automatically during the motion of the actuator.

## Status Channel Communication 
The Status Channel is served on Http protocol. Device server will just write out the status to the file in the http document directory. The http server which is reliable on a bunch of read-only requests from multiple sites will take care of exporting the status. The format of the Status file is JSON. The structure of the data is the dictionary of basic data (header) and sub dictionary parts. 

***Status files via HTTP (url-path /json/)***
 
| File | Layer | Description
| --- | --- | --- |
| field_(id).json | Frame | Device Status of Frame layer|
| status_(id).json | Application | Device Status of Application layer|
| event_(id).json | Watch | Event Status of Watch layer|
| record_(unixtime).json | Macro | Sequence record of Macro layer|
| server_dev_(id).json | Frame | Server status of Frame layer (Copy of UDP response, deprecated) |
| server_site_(id).json| Application | Server status of Application layer (Copy of UDP response, deprecated)|
| server_mcr_(proj).json| Macro | Server status of Macro layer (Copy of UDP response, deprecated)|


### Frm Layer 
The dictionary of ''data'' coming from a device includes a String data or Array containers. The contents of them are cut out from Streaming data. This also contains the server status like ''site id'', ''version of data format'', ''data generated time'', ''hostname of the server'' and ''communication error flag''. These data are used for App Layer's status.

***Content of Status Data for Frm Layer (field_*.json)***
 
| Key | Type | Description
| --- | --- | --- |
| time | Integer | UNIX time by msec (Compatible with JavaScript)
| id | String | Site ID
| ver | Integer | Data content version
| host | String | Server Hostname
| comerr | T/F | Communication (with device) Error Flag 
| data | Dictionary | String (Text or Number) or Nested array


### App Layer 
[[File:JSON status format.png|thumb|Data Structure]]
There are three dictionaries related to the device data, which are ''data'', ''class'' and ''msg'' in the Status file. ''Data'' dictionary is generated from Field data. It is converted from Field data by combining, extracting, multiplying with a constant number, substituting sign character and so on. ''Class'' and ''Msg'' dictionary represent the meaning of the corresponding value of ''Data'' with a specific pattern for text or a certain range for numeric value. ''Class'' is a significant information affecting to the progress of sequence and also is used as the coloring the messages. (Alert, Warn, Normal.). ''Msg'' is message corresponding to the ''data'' which is a status name or slot number, error text and so on. These are converted by looking up the symbol table described in the XML file. The most significant sub-dictionary is ''data''. The other dictionaries are re-generated anytime as the symbol tables are updated.


***Content of Status Data for App Layer (status_*.json)***
 
| Key | Type | Description
| --- | --- | --- |
| time | Integer | UNIX time by msec (Compatible with JavaScript)
| id | String | Site ID
| ver | Integer | Data content version
| host | String | Server Hostname
| data | Dictionary | Numeric or Symbol data which is made with a combination of Field data.
| class | Dictionary | Label for judgement. You can use it for coloring status. (Alert, Warn, Normal, Hidden) 
| msg | Dictionary | Message of the data. (OFF/ON, Slot number, etc)


### Wat Layer 
'Wat' layer takes an action based on the status change or comparison with a reference value. For detecting a value changes, this layer reserves 'current' and 'last' values of the target variables. And it is used in the judgment of some actions. 'result' dictionary contains the list of the events. During an action, it blocks conflicting commands and prepares the interrupt command for the case of stop the motion. The period of 'active' (any of event flag is up. It doesn't mean the period of moving actuator.) will be recorded in 'act_time'. 'Wat' layer also makes a periodic status update.'upd_next' is next status update time. 

 ***Content of Status Data for Wat Layer (event_*.json)***
 
| Key | Type | Description
| --- | --- | --- | 
| time | Integer | UNIX time by msec (Compatible with JavaScript)
| id | String | Site ID
| ver | Integer | Data content version
| host | String | Server Hostname
| active | Array | Active Event List
| exec | Array | Executed Commands Activated as an Event 
| block | Array | Blocked Commands during Active
| int | Array | Interrupt Command during Active
| crnt | Dictionary | Current Data for Reference of Conditions
| last | Dictionary | Previous Data for Reference of Conditions (Last Updated Data)
| res | Dictionary | Event List with Result of Conditional Judgement
| act_time | Array | Active Time [from, to]
| upd_next | Integer | Next Update Time


# Data Logging 
This software generates various type of log files. Basically, the structure of the file is a gathering of JSON object. Each JSON object will be packed to one line and separated with ''new-line'' in the file. This structure is good for searching by the line base text processing command like 'grep'. And some data will be logged into also SQL Database for faster search.
## Command Log 
Command Log has been required to help to track down the software failures. It contains the command properties as ''When'', ''Where'', ''Who'', ''What'' and so on. The file structure is the lines of JSON object.

 ***Command Log Files (url-path /log/)***
 
| Log File | Layer | Description
| --- | --- | --- |
| input_frm_(id)_(year).log | Frame | Frame Layer Command Log
| input_app_(id)_(year).log | Application | Application layer Command Log


 ***Content of JSON Object Line (input_*.log)***
 
| Key | Type | Description
| --- | --- | --- |
| time | Integer | UNIX time by msec (Compatible with JavaScript)
| id | String | Site ID
| ver | Integer | Command set version
| host | String | Server Hostname
| cid | String | Command Name and Argument (Separated with ':') 
| src | String | Command Issue Source by (User, Buffer, Auto and etc.)
| pri | Integer | Command Priority by (Interrupt, User, Event, Regular Update and etc.)


## Status Log 
Each line in the Status Log corresponds the Status files exported in HTTP. 

 ***Status Log Files (url-path /log/)***
 
| Log File | Layer | Description
| --- | --- | --- |
| stream_(id)_(year).log | Frame | Streaming I/O Data Log
| status_(id)_(year).log | Application | Device Status Log of Application layer
| event_(id)_(year).log | Watch | Event Status Log of Watch layer
| server_dev_(id)_(year).log | Frame | Server Status Log of Frame layer
| server_site_(id)_(year).log | Application | Server Status Log of Application layer

Streaming I/O data is logged instead of ''Field'' data in ''Frm'' layer. The flowing data on the stream I/O will be encoded with "base64", along with the additional information and is recorded in the log. 

 ***Content of Streaming I/O Data (A line of stream_*.log)***
 
| Key | Type | Description
| --- | --- | --- |
| time | Integer | UNIX time by msec (Compatible with JavaScript)
| id | String | Site ID
| ver | Integer | Data content version
| host | String | Server Hostname
| dir | String | Data flow direction (send to or receive from a device) 
| cmd | String | Command Name and Argument (Separated with ':')
| base64 | String | Flow Data encoded with Base64

## Logging to SQL Database 
Some data is logged into the SQL database. It is fast and useful to search for the past data with various conditions. The application used here is "sqlite3" for portability of the database file. The databases are assigned to each site in the file name of "sqlog_[site].sq3". Multiple tables for the logs are provided in the database file. Each log is input to the corresponding table named with the version number like "status_[version]". Basically, the record of the database is same structure as the Status file. But if it contains nested array, the data will be broken down and stored with indexed field names. These data are mainly used by Graph module in the Web interface for faster access.

***Tables in RDB (url-path /log/sqlog_(id).sq3)***
 
| Table Name | Layer | Description
| --- | --- | --- |
| field_[version] | Frame | Device Status of Frame layer
| status_[version] | Application | Device Status Log of Application layer

While it is a simple system without any user setting, it can't handle the multiple requests simulitaneously from each layer threads. So the module for handling data is run an independent thread as an agent from other layer threads.