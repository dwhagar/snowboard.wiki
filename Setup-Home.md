# Setting up and Configuring Snowboard

All configuration is done through a configuration file.  At this time, the parameters of the configuration file are still in flux.  See [Technical Documentation](Tech-Home) for information as it is made available on configuration file options as well as command line options.

## User Security
User security is largely done through passwords and hostmasks to authenticate an individual and then a numeric user level (between 0 and 255) and various configurable user flags.

[Flags & Access Levels](Flags and Access Levels)

#### What is a Hostmask?
When you connect to IRC it records a unique hostname, username, and Nick for you in the format of:

    Nick!user@host.com

This combination is called your user host.  A mask us then used to verify that someone really is you by the combination of those three things, Nick, User, and Host.

Generally the your host is unique to your ISP and your username comes from your IRC client along with your Nick.  A hostmask looks like this:

    *!Bobby@*.cust.charter.net

This allows the bot to say that any Nick, with a username of "Bobby" and connecting to IRC from any host that ends in ".cust.charter.net" is a user in question.  This way

    Clive!Bobby@5-6-22-5.dynamic.cust.charter.net

Fits the bill, but someone from another ISP or another user name would not.

While it isn't perfect, it does provide some measure of security because it is difficult to fake what ISP you come.