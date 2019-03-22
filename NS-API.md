The implentation to access your Nightscout server is located in the "NSApi" module. It can be used both as an commandline tool and as a library for other java projects.

* [Commandline Usage](#commandline-usage)
  * [Arguments](#arguments)
  * [Examples](#examples)
* [Library Usage](#library-usage)

# Commandline usage
The NSApi.jar takes several arguments that change its behaviour. It can be used to download data from Nightscout and save it to a file, to load data from a file and upload it to Nightscout, and more.

## Arguments
Arguments are parsed with the [JSAP Framework](http://www.martiansoftware.com/jsap/). They can have a long and a short version, the long version is more then one character and is always prefixed by two dashes (`--`), the short version is always one character and is prefixed by one dash (`-`). Arguments can either be Options that take more information or switches that enable or disabe something. Short arguments can be combined in any order - provided that at most one of them is an Option (as opposed to a Switch) and it's the last one in the list: `-vdh https://mydomain.tld:1234 -s mysecret` is the same as `-v -d -h https://mydomain.tld:1234 -s mysecret`

### Nightscout
These arguments tell the program how to connect to your Nightscout server.

#### Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-h` | `--host` | Option | *true* |

Specifies your Nightscout server location with protocol and port: `https://mydomain.tld:1234`

#### API secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-s` | `--secret` | Option | *true* |

Specifies your Nightscout API secret

### Actions
These arguments tell the program what it actually should do.

#### Status
| Short | Long | Type | Default |
|-|-|-|-|
| | `--status` | Switch | |

Prints the status of your Nightscout server and exits.

#### File
| Short | Long | Type | Default |
|-|-|-|-|
| `-f` | `--file` | Option | |

Specifies the path to a file. Has to be combined with the Post or the Get option and behaves differently depending on which you use. Represents your data source if used with the Post option or your data target if used with the Get option.

#### Post
| Short | Long | Type | Default |
|-|-|-|-|
| `-p` | `--post` | Option | `all` |

Uploads data to your Nightscout instance. You can specify what type of data should be uploaded:
* `cgm` - blood glucose entries
* `bolus` - bolus treatments
* `meal` - meal treatments
* `basal` - basal treatments
* `all` - all data

Types are not case sensitive and it's also possible to specify multiple types as a comma seperated list: `cgm,bolus` or `"CGM, Bolus"`. Has to be combined with the File option.

#### Get
| Short | Long | Type | Default |
|-|-|-|-|
| `-g` | `--get` | Option | `all` |

Downloads data from your Nightscout instance. Same types as the Post option. Has to be combined with the File option.

#### Overwrite
| Short | Long | Type | Default |
|-|-|-|-|
| `-o` | `--overwrite` | Switch| `false` |

Overwrites existing files when downloading with the Get option.

#### Latest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--latest` | Option | current date and time |

The latest point in time to load data for. ISO-8601 formatted date and time. Can be used with both the Get and the Post option.

#### Oldest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--oldest` | Option | `1970-01-01T00:00:00.000Z` |

The oldest point in time to load data for. ISO-8601 formatted date and time. Can be used with both the Get and the Post option.

### Tuning
#### Merge Window
| Short | Long | Type | Default |
|-|-|-|-|
| | `--merge-window` | Option | `60` |

Sets the maximum amount of seconds two entries can be apart from one another for them to be considered the same entry. This only applies when exporting treatments, as meal and bolus treatments are internally treated as two different treatments but can be merged as one treatment with both carbs and insulin information before exporting.
Set to 0 or negative to disable merging.

#### Batch Size
| Short | Long | Type | Default |
|-|-|-|-|
| | `--batch-size` | Option | `100` |

Defines how many entries should be downloaded or uploaded at once when sending GET or POST requests to the Nightscout server.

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

# Library usage
## Example
The following example will connect to a Nightscout server locatet on your local machine listening to port 1234 with the API-Secret "foobar" and will get the current server status and print it to STDOUT.

    public static void main(String[] args) {
        NSApi api = new NSApi("http://localhost:1234", "foobar");
        try {
            System.out.println(api.getStatus());
        } catch (UnirestException e) {
            e.printStackTrace();
        }
    }

## DataCursor
The DataCursor class can be used to iterate through Nightscout data by lazily loading more objects during the iteration. The cursor is initialized with a latest and oldest point in time and will load all objects it can find between the two date times. It uses an internal buffer to load more data when needed. Nightscout always returns data in descending order sorted by date, so the cursor walks from the latest point in time to the oldest point. Any Nightscout api path that returns an array of JSON obejcts when receiving a GET request can be used, as long as the returned objects contain a field that describes their date.

## Available methods
WIP
