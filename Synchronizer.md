The synchronizer is a command line tool to synchronize entries and treatments between two Nightscout instances. It reads all entries and treatments from one instance of Nightscout and compares them via the date field of the entry to a second Nightscout instance. All entries that are found missing in the second instance will be uploaded there.

Since Nightscout returns entries in descending order the tool will actually synchronize in "reverse" order from newest to oldest. Without any arguments the synchronization will start from the current time und synchronize everything until the start of the unix epoch, 01/01/1970.

### Config

The tool will look for a `config.properties` file which should specify the locations of the two Nightscout instances and their API secrets. The `config.properties.default` file in the resources directory contains all needed keys and can be copied to your desired location. The `read.*` keys specify the NS instance from which data will be read and the `write.*` keys specify the NS instance where missing keys will be synchronized to.

### Arguments

There are several optional arguments you can pass to the tool on start:

|Argument|Default|Description|
|--------|-------|-----------|
| `-config path/to/config.properties` | config.properties | Path to the config file |
| `-end DateString` | now | The latest date to start looking for missing entries. Hast to start with a date, can have a time. This string will be passed to the Nightscout instance directly. All [ISO 8601](https://de.wikipedia.org/wiki/ISO_8601) dates without timezone information should work. If left empty the tool will synchronize everything older then the current date and time. |
| `-start DateString` | 1970-01-01 | The oldest date to stop looking for missing entries. Same format as end |
| `-batchsize n` | 100 | How many entries should be fetched at once. The tool will read this many entries from the first Nightscout instance, compare them to the second, and then repeat until no more entries can be found. | 

### Examples
`java -jar Synchronizer.jar` 

`java -jar Synchronizer.jar -config ../config.properties -start 2018-12-01 -end 2018-12-10T12:42:42.420`

### Compiling
The following modules need to be compiled in the given order to create a Synchronizer.jar (ant targets: `full`):
1. OpenDiabertesVault-Engine
2. OpenDiabetes-Parser
3. OpenDiabetes-NSApi
4. OpenDiabetes-Synchronizer

Alternatively you can execute the ant target `Synchronizer` from the main build.xml file. The new Synchronizer.jar can be found in the `dist` directory of the Synchronizer module.