# Python Classes
Snowboard uses several Class objects to store data, manage connections, etc...  This documentation provides an explanation of those functions.

## Snowboard Class
* Debug Library (this Library is used by almost every object throughout Snowboard)
* Main Library (manages interface between Booting, Connecting, and Network)
    * Config Class (stores all configuration data)
    * Network Class (stores all data and functions that deal directly with the Network)
        * [Connection Class](Connection Class) (handles the actual network connection)
            * [Server Class](Server Class) (stores information about a server)
        * Channel Class (stores and manages data for each channel)
        * Nick Class (stores and manages data for each nick)
        * Users Class (stores and manages the user database)
    * Scripts Class (stores all user-facing commands and scripts)
        * basicCommands Library (basic command triggers functions)
        * userCommands Library (user management triggers functions)
    * ircMessage Class (stores all data for a single message from the IRC Server)