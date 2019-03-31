The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.vault.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the program will display help messages for all arguments.

# Table of Contents
* [Arguments](#arguments)
  * [Data Provider](#data-providers)
  * [Algorithm](#algorithms)
  * [Output](#output)
  * [Options and Tuning](#options-and-tuning)

## Arguments
### Data Providers
Data providers represent the different possibilities to pass data to the algorithm. They can take different additional required arguments.

#### DataProvider
| Short | Long | Type | Required |
|-|-|-|-|
| `-p` | `--dataprovider` | Option | *true* |

Sets the dataprovider used. Possible arguments: `nightscout` and `file`.

#### Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-h` | `--host` | Option | *true* |

Use with the `nightscout` dataprovider. Specifies your Nightscout server location with protocol and port: `https://mydomain.tld:1234`

#### API secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-s` | `--secret` | Option | *false* |

Use with the `nightscout` dataprovider. Specifies your Nightscout API secret.

#### Entries File
| Short | Long | Type | Required |
|-|-|-|-|
| `-E` | `--entries` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing all cgm values.

#### Treatments File
| Short | Long | Type | Required |
|-|-|-|-|
| `-T` | `--treatments` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing all treatments.

#### Profile File
| Short | Long | Type | Required |
|-|-|-|-|
| `-P` | `--profile` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing the nightscout profile.

### Algorithms
#### Algorithm
| Short | Long | Type | Default |
|-|-|-|-|
| `-a` | `--algorithm` | Option | `lm` |

Sets the algorithm used. Possible arguments: `lm` (more to come)

#### Absorption Time
| Short | Long | Type | Default |
|-|-|-|-|
| `-t` | `--absorption-time` | Option | `120` |

Time to absorb a meal in minutes

#### Insulin Duration
| Short | Long | Type | Default |
|-|-|-|-|
| `-i` | `--insulin-duration` | Option | `180` |

Duration of used insulin in minutes

#### Peak
| Short | Long | Type | Default |
|-|-|-|-|
| | `--peak` | Option | `55` |

Duration in minutes until insulin action reaches it’s peak activity level

### Output
#### Target Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-H` | `--target-host` | Option | *false* |

URL of the Nightscout server that you want to calculated upload meals to. Make sure to include the protocol and port.

#### Target Secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-S` | `--target-secret` | Option | *false* |

API secret of the target Nightscout server.

#### File
| Short | Long | Type | Required |
|-|-|-|-|
| `-o` | `--output-file` | Option | *false* |

Path to file where the meals should be saved in.

#### Plot
| Short | Long | Type | Required |
|-|-|-|-|
| | `--plot` | Option | *false* |

Plot meals, blood glucose and predicted values with pythons matplotlib. Make sure to have python and matplotlib installed.

### Options and Tuning
#### Overwrite File
| Short | Long | Type | Default |
|-|-|-|-|
| | `--overwrite` | Switch | `false` |

Overwrite existing files when using the [File](#file) option.

#### Upload All Data
| Short | Long | Type | Default |
|-|-|-|-|
| | `--upload-all` | Switch | `false` |

Use with the [Target Host](#target-host) option. Upload all used meals, bg-values, bolus and basal treatments.

#### Batch Size
| Short | Long | Type | Default |
|-|-|-|-|
| | `--batch-size` | Option | `100` |

Defines how many entries should be downloaded or uploaded at once when sending GET or POST requests to a Nightscout server.

#### Latest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--latest` | Option | current date and time |

The latest point in time to load data for calculations. ISO-8601 formatted date and time.

#### Oldest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--oldest` | Option | `1970-01-01T00:00:00.000Z` |

The oldest point in time to load data for calculations. ISO-8601 formatted date and time.

## Examples (WIP!)
`java -jar Algo.jar -data nightscout -host https://mynightscouthost.com:1234 -secret mysecret -algo foo`

Reads data from the last 30 minutes from the given Nightscout instance and passes it to the _foo_ algorithm.

`java -jar Algo.jar -data nightscout -config ../config.properties -algo bar`

Reads data from a Nightscout instance specified in the _config.properties_ file in the parent directory and passes it to the _bar_ algorithm.

`java -jar Algo.jar -data files -base /home/me/nightscoutexport -latest 2019-01-10T15:00 -oldest 2019-01-10T14:00 -algo demo`

Reads data from disk with the base directory _/home/me/nightscoutexport_ and passes all data in the timespan of 14:00 to 15:00 from January 10, 2019 to the _demo_ algorithm.