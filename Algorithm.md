The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the algorithm will start a demo run with pre generated data.

### Arguments
    WIP!
|Argument|Possible values|Default|Description|
|--------|---------------|-------|-----------|
| `-dataprovider` | `demo`, `nightscout`, `files` | demo | Sets the dataprovider (explained down below) |
| `-algorithm` | `demo`, `foo`, `bar` | demo | Sets the algorithm (explained down below) |
| `-carbratio` | double | 10 | Sets the ratio of carbs to blood glucose |
| `-insulinsensitivity` | double | 35 | Sets the insulin sensitivity |
| `-absorptiontime` | double | 120 | Sets the carb absorption time in minutes |
| `-insulinduration` | double | 180 | Sets the effective insulin duration in minutes |
| `-debug` | `true`, `false` | false | Enables debug mode (more detailed error messages) |

### Data providers
    WIP!
#### Demo
#### Nightscout
#### Files

### Algorithms
    WIP!
#### Demo