# Data Structures

The below data structures are used to communicate between the various
plugin methods. Unless otherwise mentioned, they are all standard perl
hash references with the detailed members.

## Mark

The mark hash contains all information about a target. It contains the
below members. It should be read-only.

**Members of the Mark structure**

|Key|Description|
|---| ---------------------------------------------------------------------------------------------------------------------------------------------------------|
|ident   |    Host identifier, usually equivalent to what was passed on the command line.|
|hostname  |Host name of the target.|
|ip        |     IP address of the target.|
|port       |    TCP port of the target.|
|display_name|   Either the hostname, or the IP address of the target, dependant on whether a hostname has been discovered.|
|ssl          |  Flag to indicate whether the target runs over SSL. If it is set to 0, then the plugin should not use SSL. Any other value indicates SSL should be used.|
|vhost         | Virtual hostname to use for the target.|
|root           |Root URI to use for the target.|
|banner         |Banner of the target\'s web server.|

