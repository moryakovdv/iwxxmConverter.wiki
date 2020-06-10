## 1. Project iwxxmCore
Contains basement classes to provide intermediate level of architecture from TAC representation of data to XML-form

Each data type of aviation weather has it's internal representation as number of java classes.
Many of them have self-describing names. 
We use this classes as a building blocks to construct the full object for further conversion

Example:
- `MetarCommonWeatherSection.java` - class describes mandatory weather section in METAR message - wind,temperatures,pressure etc. Also this class is used in optional TREND sections of METAR.
- `METARRunwayStateSection.java` - describes current state of the aerodrome runway - contamination type, depth, break coefficients etc.

### Regular expressions
Regexps are the main part of this converter. They allow to split the initial text message to small pieces of data and link them to the corresponding class inside the data type structure.

For each old-TAC data type we have the class describing all regexps to completely parse it into java-classes.

Example - using regexp to extract the wind information from text of METAR `14004MPS 110V200` 
 
`public final static Pattern metarWind = Pattern.compile(
			"(?<windDir>\\d{3})(?<windSpeed>\\d{2})((?<speedUnits>[A-Z]{2,3})|G(?<gustSpeed>\\d{2,3})(?<gustSpeedUnits>[A-Z]{2,3}))");
`

