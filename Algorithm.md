The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the algorithm will start a demo run with pre generated data.

## Arguments
### Data Providers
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

    WIP

## Examples (WIP!)
`java -jar Algo.jar -data nightscout -host https://mynightscouthost.com:1234 -secret mysecret -algo foo`

Reads data from the last 30 minutes from the given Nightscout instance and passes it to the _foo_ algorithm.

`java -jar Algo.jar -data nightscout -config ../config.properties -algo bar`

Reads data from a Nightscout instance specified in the _config.properties_ file in the parent directory and passes it to the _bar_ algorithm.

`java -jar Algo.jar -data files -base /home/me/nightscoutexport -latest 2019-01-10T15:00 -oldest 2019-01-10T14:00 -algo demo`

Reads data from disk with the base directory _/home/me/nightscoutexport_ and passes all data in the timespan of 14:00 to 15:00 from January 10, 2019 to the _demo_ algorithm.