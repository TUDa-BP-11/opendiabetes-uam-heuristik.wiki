The synchronizer module provides utility to synchronize two Nightscout instances. It reads objects from one instance of Nightscout and compares them via their date field to a second Nightscout instance. All objects that are found missing in the second instance will be uploaded there.

In theory all objects that are available via a Nightscout API endpoint can be synchronized, as long as they are returned as an array of JSON objects which contain a date field. You can specify the data that should be synchronized with the [Data](#data) argument.

The following data types are tested:
* CGM (api endpoint `/entries`, using `dateString`)
* Treatments (api endpoint `/treatments`, using `created_at`)
* Device Status (api endpoint `/devicestatus`, using `created_at`)

## How it works
The Synchronizer uses the [DataCursor](NS-API#DataCursor) from the NSApi module to allow synchronizing large data sets with a small memory profile. Since Nightscout always returns data ordered by the date field of the object in descending order, the synchronizer creates two cursors that iterate through the read and write instance. An object is declared missing in the write instance if the write cursor points to an object whos date field is older then the current object in the read cursor. Objects in the write instance that are missing in the read instance are ignored (That means if the write cursor points to an object whos date field is younger than the current object in the read cursor, it is skipped).

All missing objects will then be stripped of their `_id` field to prevent collisions in the MongoDB Server of the write instance. This can be turned off by the [With IDs](#with-ids) argument.

Main usage of the synchronizer module is as a commandline tool, but it is also possible to use it as a Java library.

# Commandline usage
The Synchronizer.jar takes several arguments that change its behaviour.

## Arguments
Arguments are parsed the same way as in the [NSApi module](NS-API#Arguments).

### Nightscout
These arguments tell the program how to connect to the Nightscout servers.

#### Read Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-h` | `--read-host` | Option | *true* |

Specifies the Nightscout server location where data will be read from. Has to include protocol and port: `https://mydomain.tld:1234`

#### Read API secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-s` | `--read-secret` | Option | *true* |

Specifies the API secret for the read host.

#### Write Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-h` | `--write-host` | Option | *true* |

Specifies the Nightscout server location where data will be written to. Has to include protocol and port: `https://mydomain.tld:1234`

#### Write API secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-s` | `--write-secret` | Option | *true* |

Specifies the API secret for the write host.

### Actions
#### Data
| Short | Long | Type | Default |
|-|-|-|-|
| | `--data` | Option | `entries:dateString`, `treatments:created_at`, `devicestatus:created_at` |

Defines what data will be synchronized. Can be declared multiple times. Specifies a Nightscout API path that supports GET and POST requests and returns an array of JSON objects. The default date field is `created_at`, but it can be overwritten by appending a colon (`:`) and the name of the date field to the api path.

#### Latest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--latest` | Option | current date and time |

The latest point in time to synchronize data. ISO-8601 formatted date and time.

#### Oldest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--oldest` | Option | `1970-01-01T00:00:00.000Z` |

The oldest point in time to synchronizer data. ISO-8601 formatted date and time.

### Tuning
#### Batch Size
| Short | Long | Type | Default |
|-|-|-|-|
| | `--batch-size` | Option | `100` |

Defines the buffer size of the used DataCursors.

#### With IDs
| Short | Long | Type | Default |
|-|-|-|-|
| | `--with-ids` | Switch | disabled *(ids will be stripped)* |

With this option *enabled* the `_id` field of objects will *not* be stripped before uploading them to the write server.

### Debugging
Helpful for debugging unexpected behaviour.

#### Verbose
| Short | Long | Type | Default |
|-|-|-|-|
| `-v` | | Switch | disabled |

Enables verbose output.

#### Debug
| Short | Long | Type | Default |
|-|-|-|-|
| `-d` | | Switch | disabled |

Enables debug mode. Prints exception stack traces to STDERR.