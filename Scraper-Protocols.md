Commons Control Data Scraping
=============================

This document describes the different data types and protocols of each of the building systems.

# Overview

The server copy of this repository is in `/home/dataupload/code/commonssite`. The server uses [Django](http://www.djangoproject.com) to handle HTTP requests and serving pages. It was written with Django 1.6, which is of course no longer supported, but upgrading would not be straightforward.

Django uses the concept of 'apps' to manage sub-modules of a site. We have one app per building system, plus a generic `timeseries` app that defines base classes from which other systems' classes are defined. In an attempt to make things extensible (that may have backfired), each building system's classes derive from `timeseries` base classes, and the the base class uses introspection to automatically build web forms to access data from any system (models defined in other apps that derive from `timeseries.models.TimeseriesBase` inherit a the `time` and `temporary` fields automatically). The `timeseries` base classes also handle the logic for averaging data; we keep one data point ever 30 or 60 seconds, flagged with a `temporary=1` field. The `ScraperBase` class in `timeseries.scrapers` has a function to average together multiple of these temporary data points into a single aggregate point (one per 20 minutes). For numeric data, it integrates over time and takes the average. For non-numeric data it computes the plurality vote. The results of this averaging are saved as a new data point flagged with `temporary=0`. Data flagged with `temporary=1` that are older than 24 hours are removed.

A more robust system would have MySQL do these averaging calculations for us instead of pulling the data into python, possibly storing the results into a table or maybe using a cache. It would also allow more flexible time spans (instead of 20min aggregates, allow 1-week or 1-month worth of data to be summarized).

Look at `/commonssite/settings.py` - it contains local IP addresses of each subsystem and table names.

# HVAC

Mitsubishi provides a web interface using Java Applets. Safe to say it is not well-designed. Authentication on the home page is a simple redirect, so it's super easy to get into the system without a password if you know where to point your requests. This same security-less interface lets you request data AND change settings, so anyone with the right address could, in theory, set all the rooms to 80 degrees remotely. Consider yourself warned..? The bright side of this is that it makes it, in theory, easy to write our own temperature control scripts if we ever wanted to.

The HVAC system (at the time of writing) serves data at `10.1.6.200:80`. Using packet sniffing and some online resources, we were able to reverse-engineer the HTTP+XML protocol for getting and setting system values. There is a protocol doc you can purchase from Mitsubishi, but we got a lot of our information by reading someone else's open-source project to scrape data. That project no longer exists..

To query data, __POST__ to `10.1.6.200:80/servlet/MIMEReceiveServlet' with the body:

	<?xml version="1.0" encoding="UTF-8"?>
	<Packet>
		<Command>getRequest</Command>
		<DatabaseManager>
			<Mnet Group="1" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
			<Mnet Group="2" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
			...
			<Mnet Group="15" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
		</DatabaseManager>
	</Packet>

and headers:

	{
		'Content-type': 'text/xml',
		'Accept': 'text/html, image/gif, image/jpeg, *;'
	}

Each `Mnet` tag specifies an air handler in the building. We have 15 of them in the commons, and their ids are:

	1  : CCE
	2  : Classroom 202
	3  : Workshop
	4  : 3rd Floor Office
	5  : CMEE
	6  : 2nd Floor Hall
	7  : Classroom 201
	8  : Mezzanine
	9  : Project Space
	10 : Control Room
	11 : Mechanical Room
	12 : Workshop ERV
	13 : Classroom 202 ERV
	14 : Project Space ERV
	15 : Classroom 201 ERV

(1-11 are VRF). The response of this request is also in XML. Looking at the `Mnet` tags we get in the response, each will also have a `Group` attribute. No guarantee that they come back in the same order they were requested. Things get really messy here. Each `Mnet` tag reports back its status as one big concatenated hexadecimal string inside an attribute called `Bulk`. (Can you see why `/hvac/scrapers.py` is a big file? We did our best to abstract away all of this XML and hex mess, and even unit conversions...)

__Example Request body__

	<?xml version="1.0" encoding="UTF-8"?>
	<Packet>
		<Command>getRequest</Command>
		<DatabaseManager>
			<Mnet Group="1" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
			<Mnet Group="2" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
			<Mnet Group="12" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
			<Mnet Group="15" Bulk="*" EnergyControl="*" SetbackControl="*" ScheduleAvail="*" />
		</DatabaseManager>
	</Packet>

__Example Response__

	<?xml version="1.0" encoding="UTF-8"?>\\r\\n<Packet>\\r\\n  <Command>getResponse</Command>\\r\\n  <DatabaseManager>\\r\\n    <Mnet Group="1" Bulk="010102110500C8000100000100000001001F0100640101010100010100000000192626171926055005000101010000000000FFFF000000000000000001000000000000011C050063000000000000FF000100007FFF7FFF7FFF7FFF7FFF0000000000007FFF0000007FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF" EnergyControl="OFF" SetbackControl="OFF" ScheduleAvail="ON" />\\r\\n    <Mnet Group="2" Bulk="010102120000C3010100000000000001001F0100640101010100010100000000192626171926055005000101010000000000FFFF000000000000000001000000000000011C050063000000000000FF000100007FFF7FFF7FFF7FFF7FFF0000000000007FFF0000007FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF" EnergyControl="OFF" SetbackControl="OFF" ScheduleAvail="ON" />\\r\\n    <Mnet Group="12" Bulk="010080000000FA04010000000000000000020100640100000000000000010101000000000000000000000100010000000000FFFF000000000000000000000000000000011C05006300000000000080000000007FFF7FFF7FFF7FFF7FFF0000000000007FFF0000007FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF" EnergyControl="OFF" SetbackControl="OFF" ScheduleAvail="ON" />\\r\\n    <Mnet Group="13" Bulk="010080000000FA04010000000000000000020100640100000000000000010101000000000000000000000100010000000000FFFF000000000000000000000000000000011C05006300000000000080000000007FFF7FFF7FFF7FFF7FFF0000000000007FFF0000007FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF7FFF" EnergyControl="OFF" SetbackControl="OFF" ScheduleAvail="ON" />\\r\\n  </DatabaseManager>\\r\\n</Packet>

This is not the easiest protocol to describe concisely. Take a look at `server/hvac/scrapers.py` - it is full of lookup tables and the like and may actually clarify some things. Here is how to decode the 124 bytes (248 ascii chars) in `Bulk`.

	Address: 0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123
	Value:   01 01 02 11 05 00 C8 00 01 00 00 01 00 00 00 01 00 1F 01 00 64 01 01 01 01 00 01 01 00 00 00 00 19 26 26 17 19 26 05 50 05 00 01 01 01 00 00 00 00 00 FF FF 00 00 00 00 00 00 00 00 01 00 00 00 00 00 00 01 1C 05 00 63 00 00 00 00 00 00 FF 00 01 00 00 7F FF 7F FF 7F FF 7F FF 7F FF 00 00 00 00 00 00 7F FF  00  00  00  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF  7F  FF

	Address | Length | Value
	------------------------
	0       | 1B     | n/a
	1       | 1B     | hex id of 'Drive' (lookup table from id to value)
	2       | 1B     | hex id of 'Mode' (lookup table from id to value)
	3       | 2B     | hex val of 'SetTemp', where the second byte is the 'tenths' place. 0x1105 is 17.5 degrees C
	5       | 2B     | hex val of 'InletTemp' x 10. 0x00C8 is 20.0 degrees C.
	7       | 1B     | hex id 'AirDirection' (lookup table from id to value)
	8       | 1B     | hex id 'FanSpeed' (lookup table from id to value)
	9       | 1B     | hex val of 'RemoteControl'; special case with 0 ENABLED and 1 DISABLED
	10      | 1B     | hex val of 'DriveItem'; 0=OFF 1=ON
	11      | 1B     | hex val of 'ModeItem'; 0=OFF 1=ON
	12      | 1B     | hex val of 'SetTempItem'; 0=OFF 1=ON
	13      | 1B     | hex val of 'FilterItem'; 0=OFF 1=ON
	14      | 1B     | hex id of 'Ventilation' (lookup table from id to value)
	15      | 1B     | hex val of 'FilterSign' 0=OFF 1=ON 2=RESET
	16      | 1B     | hex val of 'ErrorSign' 0=OFF 1=ON 2=RESET
	17      | 1B     | hex id of 'Model' (lookup table from id to value)
	18      | 1B     | hex val of 'ModeStatus' 0=DISABLED 1=ENABLED
	19      | 1B     | hex val of 'MidTemp' 0=DISABLED 1=ENABLED
	20      | 1B     | the field is 'ControlValue' but we don't know how to use it
	21      | 1B     | hex val of 'Timer' 0=OFF 1=ON
	22      | 1B     | hex id of 'IcKind' (lookup table from id to value)
	23      | 1B     | hex val of 'AutoModeSW' 0=DISABLED 1=ENABLED
	24      | 1B     | hex val of 'DryModeSW' 0=DISABLED 1=ENABLED
	25      | 1B     | hex id of 'FanSpeedSW' (lookup table from id to value)
	26      | 1B     | hex val of 'AirDirectionSW' 0=DISABLED 1=ENABLED
	27      | 1B     | hex val of 'SwingSW' 0=DISABLED 1=ENABLED
	28      | 1B     | hex val of 'VentilationSW' 0=DISABLED 1=ENABLED
	29      | 1B     | hex val of 'BypassSW' 0=DISABLED 1=ENABLED
	30      | 1B     | hex val of 'LcAutoSW' 0=DISABLED 1=ENABLED
	31      | 1B     | hex val of 'HeatRecoverySW' 0=DISABLED 1=ENABLED

Now `32-40` are especially weird. Address `32-37` are _base 10 integers_ for the temperature limits (celcius, of course) in the order

	32 CoolMin
	33 HeatMax
	34 CoolMax
	35 HeatMin
	36 AutoMin
	37 AutoMax

then bytes `38-40` are each subdivided into two 4-bit values that are the tenths place for each of the above. Basically they interleaved the bytes of each value, as if they didn't want us reverse-engineering it..

	38, 1st 4 bits: hex tenths place of CoolMin
	38, 2nd 4 bits: hex tenths place of HeatMax
	39, 1st 4 bits: hex tenths place of CoolMax
	39, 2nd 4 bits: hex tenths place of HeatMin
	40, 1st 4 bits: hex tenths place of AutoMin
	40, 2nd 4 bits: hex tenths place of AutoMax

An example would help here. Take the values from above:

	... 32 33 34 35 36 37 38 39 40 ...
	... 19 26 26 17 19 26 05 50 05 ...
	    ^^                ^        CoolMin
	       ^^              ^       HeatMax

Means `CoolMin` has a value of `19 + 0.1 * 0 = 19.0 degrees` and `HeatMax` has a value of `26 + 0.1 * 5 = 26.5 degrees`. Now, continuing with the table above with address `41` and above:

	Address | Length | Value
	------------------------
	41      | 1B     | hex val of 'TurnOff' 0=OFF 1=ON
	42      | 1B     | hex val of 'TempLimit' 0=DISABLED 1=ENABLED
	43      | 1B     | hex val of 'TempDetail' 0=DISABLED 1=ENABLED
	44      | 1B     | hex val of 'FanModeSW' 0=DISABLED 1=ENABLED
	45      | 1B     | hex val of 'AirStageSW' 0=DISABLED 1=ENABLED
	46      | 1B     | hex val of 'AirAutoSW' 0=DISABLED 1=ENABLED
	47      | 1B     | hex val of 'FanAutoSW' 0=DISABLED 1=ENABLED
	48+     | ???    | ???


...That was a lot. See [hvac/scrapers.py](https://github.com/HarleySchool/commonssite/blob/master/server/hvac/scrapers.py) for the lookup tables. The example above is parsed by our python code as

	{
		'AirAutoSW': 'DISABLED',
		'AirDirection': 'Swing',
		'AirDirectionSW': 'ENABLED',
		'AirStageSW': 'DISABLED',
		'AutoMax': 26.5,
		'AutoMin': 19.0,
		'AutoModeSW': 'ENABLED',
		'BypassSW': 'DISABLED',
		'ControlValue': '0x64 (Unknown)',
		'CoolMax': 26.5,
		'CoolMin': 19.0,
		'Drive': 'ON',
		'DriveItem': 'OFF',
		'DryModeSW': 'ENABLED',
		'ErrorSign': 'OFF',
		'FanAutoSW': 'DISABLED',
		'FanModeSW': 'ENABLED',
		'FanSpeed': 'Mid-Low',
		'FanSpeedSW': '2-Stage',
		'FilterItem': 'OFF',
		'FilterSign': 'ON',
		'HeatMax': 26.5,
		'HeatMin': 17.0,
		'HeatRecoverySW': 'DISABLED',
		'IcKind': 'Normal',
		'InletTemp': 20.0,
		'LcAutoSW': 'DISABLED',
		'MidTemp': 'DISABLED',
		'Mode': 'Heat',
		'ModeItem': 'ON',
		'ModeStatus': 'ENABLED',
		'Model': 'IC',
		'RemoteControl': 'ENABLED',
		'SetTemp': 17.5,
		'SetTempItem': 'OFF',
		'SwingSW': 'ENABLED',
		'TempDetail': 'ENABLED',
		'TempLimit': 'ENABLED',
		'Timer': 'ON',
		'TurnOff': 'OFF',
		'Ventilation': 'OFF',
		'VentilationSW': 'DISABLED'
	}



# Veris Electric

(TODO)

# SMA Solar

(TODO)

# Greenhouse Arduino

(TODO)

# Weather Station

(TODO)

# Solar Hot Water

(TODO)