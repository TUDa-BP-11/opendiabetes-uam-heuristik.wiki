The implentation to access your Nightscout server is located in the "NSApi" module. It can be used both as an commandline tool and as a library for other java projects. 

# Commandline usage
The NSApi.jar takes several arguments that change its behaviour. It can be used to download data from Nightscout and save it to a file, to load data from a file and upload it to Nightscout, and more.

## Arguments
Arguments are parsed with the [JSAP Framework](http://www.martiansoftware.com/jsap/). They can have a long and a short version, the long version is more then one character and is always prefixed by two dashes (`--`), the short version is always one character and is prefixed by one dash (`-`). Arguments can either be Options that take more information or switches that enable or disabe something. Short arguments can be combined in any order - provided that at most one of them is an Option (as opposed to a Switch) and it's the last one in the list: `-vdh https://mydomain.tld:1234 -s mysecret` is the same as `-v -d -h https://mydomain.tld:1234 -s mysecret`

### Nightscout Host
| Short | Long | Type | Required | Default |
|-|-|-|-|-|
| `-h` | `--host` | Option | no | |

Specifies your Nightscout server location with protocol and port: `https://mydomain.tld:1234`

### Nightscout API secret
| Short | Long | Type | Required | Default |
|-|-|-|-|-|
| `-s` | `--secret` | Option | no | |

Specifies your Nightscout API secret

### Debug
| Short | Long | Type | Required | Default |
|-|-|-|-|-|
| `-d` | | Switch | no | disabled |

Enables debug mode. Prints exception stack traces to STDERR. If combined with the verbose switch prints the stack trace of the cause of the exception.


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

## Available methods
WIP
