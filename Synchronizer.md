The synchronizer module provides utility to synchronize two Nightscout instances. It reads objects from one instance of Nightscout and compares them via their date field to a second Nightscout instance. All objects that are found missing in the second instance will be uploaded there.

In theory all objects that are available via a Nightscout API endpoint can be synchronized, as long as they are returned as an array of JSON objects which contain a date field. You can specify the data that should be synchronized with the [Data](#data) argument.

The following data types are tested:
* CGM (api endpoint `/entries`, using `dateString`)
* Treatments (api endpoint `/treatments`, using `created_at`)
* Device Status (api endpoint `/devicestatus`, using `created_at`)

# Table of content
* [Function](#function)
* [Commandline Usage](#commandline-usage)
  * [Arguments](#arguments)
  * [Examples](#examples)
* [Library Usage](#library-usage)
  * [Documentation](#javadoc)
  * [Example](#example)

# Function
The Synchronizer uses the [DataCursor](Nightscout-API#DataCursor) from the NSApi module to allow synchronizing large data sets with a small memory profile. Since Nightscout always returns data ordered by the date field of the object in descending order, the synchronizer creates two cursors that iterate through the read and write instance. An object is declared missing in the write instance if the write cursor points to an object whos date field is older then the current object in the read cursor. Objects in the write instance that are missing in the read instance are ignored (That means if the write cursor points to an object whos date field is younger than the current object in the read cursor, it is skipped).

All missing objects will then be stripped of their `_id` field to prevent collisions in the MongoDB Server of the write instance. This can be turned off by the [With IDs](#with-ids) argument.

Main usage of the synchronizer module is as a commandline tool, but it is also possible to use it as a Java library.

# Commandline usage
The Synchronizer.jar takes several arguments that change its behaviour.

## Arguments
Arguments are parsed the same way as in the [NSApi module](Nightscout-API#Arguments).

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

#### Diff
| Short | Long | Type | Default |
|-|-|-|-|
| | `--diff` | Switch | false |

With this enabled all missing objects are exported to a file instead of being uploaded to the target instance. The name and location of the file can be modifield with the File argument.

#### File
| Short | Long | Type | Default |
|-|-|-|-|
| `-f` | `--file` | Option | `missing.json` |

Sets the path and name of the file where missing objects will be exported to. Only effective with the Diff argument. The actual filename will be constructed from the given filename and the api path of the object. With default argements entries will be exported to `entries.missing.json`, treatments will be exported to `treatments.missing.json` and so on. If this option is used the path is kept intact so specifying `path/to/myfile.json` will result in `path/to/entries.myfile.json`, `path/to/treatments.myfile.json` and so on.

#### Overwrite
| Short | Long | Type | Default |
|-|-|-|-|
| `-o` | `--overwrite` | Switch| `false` |

Overwrites existing files when using the Diff option.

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

## Examples
In the following examples replace `Synchronizer.jar` with the actual name of your .jar file.

    java -jar Synchronizer.jar

Prints an argument explanation

    java -jar Synchronizer.jar -h https://host1.tld:1234 -s mysecret -H https://host2.tld:1337 -s myothersecret

Compares entries, treatments and device status from host1 to host2 and uploads all missing objects to host2

    java -jar Synchronizer.jar -h https://host1.tld:1234 -s mysecret -H https://host2.tld:1337 -s myothersecret --diff

Compares entries, treatments and device status from host1 to host2 and exports all missing objects to entries.missing.json, treatments.missing.json and devicestatus.missing.json in the current directory.

    java -jar Synchronizer.jar -h https://host1.tld:1234 -s mysecret -H https://host2.tld:1337 -s myothersecret --data entries:dateString

Compares entries from host1 to host2 using the dateString field of the entries. Uploads any missing entries to host2.

    java -jar Synchronizer.jar -h https://host1.tld:1234 -s mysecret -H https://host2.tld:1337 -s myothersecret --data treatments --data uam

Compares treatments and unannounced meals from host1 to host2 using the created_at field (the default field). Uploads any missing objects to host2.

# Library Usage
## Javadoc
Documentation for the Synchronizer module can be found [here](https://tuda-bp-11.github.io/opendiabetes-uam-heuristik/index.html?de/opendiabetes/vault/synchronizer/package-summary.html).

## Example
The following example compares treatments from host1 to host2 using the created_at field and uploads all missing treatments to the second server.

    public static void main(String[] args) {
        NSApi read = new NSApi("https://host1.tld:1234", "mysecret");
        NSApi write = new NSApi("https://host2.tld:1337", "myothersecret");
        
        Synchronizable treatments = new Synchronizable("treatments", "created_at");
        Synchronizer synchronizer = new Synchronizer(read, write);

        try {
            synchronizer.findMissing(treatments);
            synchronizer.postMissing(treatments);
        } catch (NightscoutIOException | NightscoutServerException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }

        try {
            NSApi.shutdown();
        } catch (NightscoutIOException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }
    }