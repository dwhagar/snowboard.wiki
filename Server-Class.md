# Server Class
Stores all the information needed to connect to a single IRC server.

## Constructor
    server.Server(host, port, ssl)
Accepts 3 inputs: 
* host : Server IP / Hostname (string)
* port : Connection Port (numeric)
* ssl : Whether the server should be connected to using SSL or not (boolean)

## Data Members
    server.Server.host

Stores a _str_, the name or IP address of the server to be connected to.

    server.Server.port

Stores an _int_, the numeric port of the server to be connected.

    server.Server.ssl

Stores a _bool_, whether or not to use SSL in the connection.

## Class Methods
None