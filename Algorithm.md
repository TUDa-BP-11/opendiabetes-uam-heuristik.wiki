The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the algorithm will start a demo run with pre generated data.

## Arguments
    WIP!
All DateTime arguments must be represented in the [ISO-8601](https://de.wikipedia.org/wiki/ISO_8601) format without timezone data.

|Key|Possible values|Default|Description|
|-|-|-|-|
| `-dataprovider` | `demo`, `nightscout`, `files` | demo | Sets the data provider (explained down below) |
| `-algorithm` | `demo`, `foo`, `bar` | demo | Sets the algorithm (explained down below) |
| `-config` | String | | Provide a config file. Different config files might be needed for different data providers or algorithms |
| `-absorptiontime` | double | 120 | Sets the carb absorption time in minutes |
| `-insulinduration` | double | 180 | Sets the effective insulin duration in minutes |
| `-debug` | | | Enables debug mode (more detailed error messages) |

## Data providers
Data providers represent the different possibilities to pass data to the algorithm. They can take different additional arguments. Required arguments have to be provided either in a config file or as arguments when starting the program. If you want to use a config file, arguments must be given in the following style: `key=value` with one key-value-pair per line. Arguments in the commandline must be given in the following style: `-key value`. Values that contain spaces must be surrounded by quotes (`"`).

### Demo
Generates 10 demo data points based on the [Glucodyn](http://perceptus.org/about/glucodyn) model.

### Nightscout
Fetches entries and treatments from a Nightscout instance. 

|Argument|Possible values|Required/Default|Description|
|--------|---------------|----------------|-----------|
| `host` | URL | **yes** | The host string of your Nightscout instance. Complete URL with protocol and possibly port |
| `secret` | String | **yes** | The api secret of your Nightscout instance. |
| `batchsize` | int | **no** - 100 | amount of entries fetched at once |
| `latest` | DateTime | **no** - the current date and time | latest point in time to look for data |
| `oldest` | DateTime | **no** - 30 minutes before latest | oldest point in time to look for data |

### Files
Reads data from disk. Data has to be provided in three files formatted the same as a Nightscout api would return its data.
* `entries.json` - list of glucose measurements
* `treatments.json` - list of bolus and basal treatments
* `profile.json` - profile for carbratio and insulin sensitivity

|Argument|Possible values|Required/Default|Description|
|--------|---------------|----------------|-----------|
| `base` | Path | **no** - current working directory | Path to the base directory containing all data files |
| `entries` | Path | **no** - entries.json | Path to entries data file, relative to base directory |
| `treatments` | Path | **no** - treatments.json | Path to treatments data file, relative to base directory |
| `profile` | Path | **no** - profile.json | Path to profile data file, relative to base directory |
| `latest` | DateTime | **no** - the current date and time | latest point in time to look for data |
| `oldest` | DateTime | **no** - 30 minutes before latest | oldest point in time to look for data |

## Algorithms
    WIP!
### Demo

## Examples
`java -jar Algo.jar -data nightscout -host https://mynightscouthost.com:1234 -secret mysecret -algo foo`

Reads data from the last 30 minutes from the given Nightscout instance and passes it to the _foo_ algorithm.

`java -jar Algo.jar -data nightscout -config ../config.properties -algo bar`

Reads data from a Nightscout instance specified in the _config.properties_ file in the parent directory and passes it to the _bar_ algorithm.

`java -jar Algo.jar -data files -base /home/me/nightscoutexport -latest 2019-01-10T15:00 -oldest 2019-01-10T14:00 -algo demo`

Reads data from disk with the base directory _/home/me/nightscoutexport_ and passes all data in the timespan of 14:00 to 15:00 from January 10, 2019 to the _demo_ algorithm.