# Network Configuration File

The network configuration file stores all the settings for a particular network connection.

## Identity Section 

Defined by **[Identity]** header on a section and configures the bot's identity on the IRC network.

    botnick = Snowboard

Specifies the bot's nick on IRC.  Defaults to _Snowboard_

    realname = Project Snowboard

Specifies the bot's real name on IRC.  Defaults to _Project Snowboard_

## Network Section

Defined by **[Network]** header on a section.

    network = Network

Specifies the name of the IRC network.  Defaults to _Network_

    servers = irc.server.com:6667
    servers = ssl.server.com:+6697
    servers = server1.com:6667,server2.com:6666,server3.com:+6697

**_Required_** setting.  Specifies the server:port of the IRC network.

To specify an SSL connection add a '+' sign in front of the port number, as in the 2nd example line.  Multiple servers are expressed through a comma separated list as in the 3rd example line.

## Messages Section

Defined by **[Messages]** header on a section.