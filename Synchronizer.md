The synchronizer is a command line tool to synchronize entries and treatments between two Nightscout instances. It reads all entries and treatments from one instance of Nightscout and compares them via the date field of the entry to a second Nightscout instance. All entries that are found missing in the second instance will be uploaded there.

### Config

The tool will look for a `config.properties` file which should specify the locations of the two Nightscout instances and a valid token to authenticate read and write operations. The token for the first Nightscout instance has to grant read permissions, the token for the second instance has to grant read and write permissions. The config.properties.default file in the resources directory contains all needed keys and can be copied to your desired location.

### Arguments

There are several optional arguments you can pass to the tool on start:

|Argument|Default|Description|
|--------|-------|-----------|
| `-config path/to/config.properties` | config.properties | Path to the config file |
| `-start DateString` | 1970-01-01 | The earliest date to start looking for missing entries. Hast to start with a date, can have a time. This string will be passed to the Nightscout instance directly. All [ISO 8601](https://de.wikipedia.org/wiki/ISO_8601) dates without timezone information should work. |
| `-end DateString` | none | The latest date to stop looking for missing entries. Same format as start. If left empty the tool will synchronize everything newer than the start date. |
| `-batchsize n` | 100 | How many entries should be fetched at once. The tool will read this many entries from the first Nightscout instance, compare them to the second, and then repeat until no more entries can be found. | 

### Examples
`java -jar Synchronizer.jar` 

`java -jar Synchronizer.jar -config ../config.properties -start 2018-12-01 -end 2018-12-10T12:42:42.420`