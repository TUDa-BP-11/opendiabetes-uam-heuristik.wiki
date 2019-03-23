The implentation to access your Nightscout server is located in the "NSApi" module. It can be used both as an commandline tool and as a library for other java projects.

#### Table of contents
* [Commandline Usage](#commandline-usage)
  * [Arguments](#arguments)
  * [Examples](#command-examples)
* [Library Usage](#library-usage)
  * [Documentation](#javadoc)
  * [Examples](#nsapi)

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
| `-s` | `--secret` | Option | *false* |

Specifies your Nightscout API secret.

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
* `cgm` - continuous glucose measurements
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

## Command Examples

In the following examples replace `NSApi.jar` with the actual name of your jar file.

    java -jar NSApi.jar

Prints an argument explanation.

    java -jar NSApi.jar -h https://host.tld:1234 --status

Connects to a Nightscout server and prints its status.

    java -jar NSApi.jar -h https://host.tld:1234 -s mysecret --get cgm --file entries.json

Exports all glucose measurements that can be found to a file named `entries.json`.

    java -jar NSApi.jar -h https://host.tld:1234 -s mysecret --get bolus,basal,meal --file treatments.json --oldest 2019-03-01T12:00:00

Exports all treatments that aren't older than 01.03.2019 12:00 to a file named `treatments.json`.

    java -jar NSApi.jar -h https://host.tld:1234 -s mysecret --post all --file data.json --latest 2018-12-31T23:59:59.999Z

Uploads all data from the file `data.json` that is from the year 2018 or earlier to the server.

# Library usage
## Javadoc
Documentation for the NSApi class and all other classes can be found [here](https://tuda-bp-11.github.io/opendiabetes-uam-heuristik/index.html?de/opendiabetes/vault/nsapi/NSApi.html).

## NSApi
The following example will connect to a Nightscout server locatet on your local machine listening to port 1234. The `checkStatusOk()` utility method is used to print any problems with the logger. If no problems occur the `printStatus()` utility method is used to create a human readable status message, which is then printed to STDOUT. In the end the connection to the Nightscout server is closed using the `NSApi.shutdown()` method. This methods shuts down any event threads that were created in the background by the REST API which may stop your application from exiting properly.

    public static void main(String[] args) {
        NSApi api = new NSApi("http://localhost:1234");
        if (!api.checkStatusOk())
            return;
        System.out.println(api.printStatus());
        try {
            NSApi.shutdown();
        } catch (NightscoutIOException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }
    }

The next example will again connect to a Nightscout server located on your local machine listening to port 1234, this time with the API secret `mysecret`. After checking the status of the Nightscout server, an `entries.json` file is loaded and the contents are uploaded to the Nightscout server. In the end the `NSApi.shutdown()` is used to allow the application to exit.

    public static void main(String[] args) {
        NSApi api = new NSApi("http://localhost:1234", "mysecret");
        if (!api.checkStatusOk())
            return;
        try {
            List<VaultEntry> data = NSApiTools.loadDataFromFile("entries.json", false);
            api.postEntries(data);
        } catch (NightscoutIOException | NightscoutServerException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }
        try {
            NSApi.shutdown();
        } catch (NightscoutIOException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }
    }

## DataCursor
The DataCursor class can be used to iterate through Nightscout data by lazily loading more objects during the iteration. The cursor is initialized with a latest and oldest point in time and will load all objects it can find between the two date times. It uses an internal buffer to load more data when needed. Nightscout always returns data in descending order sorted by date, so the cursor walks from the latest point in time to the oldest point. Any Nightscout api path that returns an array of JSON obejcts when receiving a GET request can be used, as long as the returned objects contain a field that describes their date.

The following example loads all entries from the last 12 hours and prints their `sgv` value to STDOUT:

    public static void main(String[] args) {
        NSApi api = new NSApi("http://localhost:1234");
        if (!api.checkStatusOk())
            return;

        ZonedDateTime latest = ZonedDateTime.now();
        ZonedDateTime oldest = ZonedDateTime.now().minus(12, ChronoUnit.HOURS);
        DataCursor cursor = new DataCursor(api, "entries", "dateString", latest, oldest, 100);
        while (cursor.hasNext()) {
            JsonObject entry = cursor.next();
            System.out.println(entry.get("sgv"));
        }

        try {
            NSApi.shutdown();
        } catch (NightscoutIOException e) {
            NSApi.LOGGER.log(Level.SEVERE, e, e::getMessage);
        }
    }
