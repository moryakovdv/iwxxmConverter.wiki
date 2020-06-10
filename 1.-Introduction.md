## Welcome to the iwxxmConverter wiki!
Here are some notes about this project and IWXXM in general.

## Old good TAC
During the long time period the weather data for aviation purposes has been sent by abbreviated text forms. The avia community names it **TAC** (Textual Abbreviated code). Current weather conditions, forecasts, alarms of significant weather events have been coded as small pieces of text describing phenomenons, date-times, locations, aerodrome conditions and many other particles to provide pilots with critical weather data.
We can say that TAC was born as a meteorologist-to-pilot language. Of course it has both pros and contra.  
Nowadays we have huge and speedy networks and can provide large datasets for small amount of time. So the aviation community decided to reinvent meteorological language from scratch to eliminate disadvantages of TAC and provide more complex data to the all aviation (and non-aviation as well) users.

## What is IWXXM?
ICAO Weather XML eXchange Model is under development by several big world organizations. ICAO, WMO, FAA, EUROCONTROL and many other are taking part in architecture and implementation of the format.
The GML model was chosen as a basement for IWXXM model, because, any aviation data somehow is linked to geographical data (airport coordinates, wind directions, heights, space-weather impact regions etc.)
Around GML were developed several formats, such as AIXM, FIXM that become parent levels for IWXXM.
Contrary to TAC IWXXM is developing mainly as machine-to-machine communication language.

## Where to find information and models?
[General article on Wikipedia](https://en.wikipedia.org/wiki/IWXXM)

There are several GitHub repos, containing documentation and particular UML-models.

[WMO IWXXM repo](https://github.com/wmo-im/iwxxm)

[Modelling repo](https://github.com/wmo-im/iwxxm-modelling)

[Translation examples](https://github.com/wmo-im/iwxxm-translation)

  

