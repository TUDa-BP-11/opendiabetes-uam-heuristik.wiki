The synchronizer is a command line tool to synchronize entries and treatments between two Nightscout instances. It reads all entries and treatments from one instance of Nightscout and compares them via the date field of the entry to a second Nightscout instance. All entries that are found missing in the second instance will be uploaded there.

### Arguments

There are several optional arguments you can pass to the tool on start:

|Argument|Default|Description|
|--------|-------|-----------|
| -config _path/to/config.properties_ | config.properties | path to the config file |
| -start _DateString_ | 1970-01-01 | the earliest date to start looking for missing entries. Hast to start with a date, can have a time. This string will be passed to the nightscout instace directly. All [ISO 8601](https://de.wikipedia.org/wiki/ISO_8601) dates should work. |
| -end _DateString_ | current date and time | the latest date to stop looking for missing entries. Same format as start |
| -batchSize _n_ | 100 | how many entries should be fetched at once | 

### Examples
`java -jar Synchronizer.jar` 

`java -jar Synchronizer.jar -config ../config.properties -start 2018-12-01 -end 2018-12-10T12-30-00`