The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the algorithm will start a demo run with pre generated data.

## Arguments
    WIP!
All DateTime arguments must be represented in the [ISO-8601](https://de.wikipedia.org/wiki/ISO_8601) format without timezone data.

|Key|Possible values|Default|Description|
|-|-|-|-|
| `-dataprovider` | `demo`, `nightscout`, `files` | demo | Sets the data provider (explained down below) |
| `-algorithm` | `demo`, `foo`, `bar` | demo | Sets the algorithm (explained down below) |
| `-config` | String | | Provide a config file. Different config files might be needed for different data providers or algorithms |
| `-carbratio` | double | 10 | Sets the ratio of carbs to blood glucose |
| `-insulinsensitivity` | double | 35 | Sets the insulin sensitivity |
| `-absorptiontime` | double | 120 | Sets the carb absorption time in minutes |
| `-insulinduration` | double | 180 | Sets the effective insulin duration in minutes |
| `-debug` | | | Enables debug mode (more detailed error messages) |

## Data providers
Data providers represent the different possibilities to pass data to the algorithm. They can take different additional arguments or config files:

### Demo
Generates 10 demo data points based on the [Glucodyn](http://perceptus.org/about/glucodyn) model.

### Nightscout
Fetches entries and treatments from a Nightscout instance. The following arguments have to be provided either in a config file or as arguments when starting the program. If you want to use a config file, arguments must be given in the following style: `key=value` with one key-value-pair per line. Arguments in the commandline must be given in the following style: `-key value`. Values that contain spaces must be surrounded by quotes (`"`).

|Argument|Possible values|Required/Default|Description|
|--------|---------------|----------------|-----------|
| `host` | URL | **yes** | The host string of your Nightscout instance. Complete URL with protocol and possibly port |
| `secret` | String | **yes** | The api secret of your Nightscout instance. |
| `latest` | DateTime | **no** - the current date and time | latest point in time to look for data |
| `oldest` | DateTime | **no** - 30 minutes before latest | oldest point in time to look for data |
| `batchsize` | int | **no** - 100 | amount of entries fetched at once |

### Files
    WIP!

## Algorithms
    WIP!
### Demo