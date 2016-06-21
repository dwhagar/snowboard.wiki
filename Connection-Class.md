# Connection Class
Stores all the information for making a connection to or disconnecting from an IRC server.

## Constructor
    connection.Connection(srv)

Accepts one parameter:
* srv : a _[Server Object](Server Class)_

## Data Members
    connection.Connection.host

The host name or IP address of the IRC server to connect to.  _str_

    connection.Connection.port

The numeric port of the server to connect to.  _int_

    connection.Connection.ssl

Whether to use SSL with the connection or not.  _bool_

    connection.Connection.sslVerify

Whether or the bot should verify SSL certificates.  _bool_

    connection.Connection.retries

How many times Snowboard should try to connect to a particular server.  _int_

    connection.Connection.delay

How much time, in seconds, that the server should wait between connection attempts.  _int_
