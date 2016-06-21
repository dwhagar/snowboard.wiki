# Technical Documentation
Documentation on how **Snowboard** works internally.

* [Configuration File](Config File)
* [Python Class Documentation](Class Docs)
* [Command Line Options](Command Line)
* [CTCP Queries & Replies](CTCP Queries and Replies)

## Boot Process
When Snowboard boots up.  It will parse command lines and create a [Config Object](Config Class) and load the configuration file specified with the -c / --config command line option.

Once arguments are passed and the configuration is loaded properly it will create a [Network Object](Network Class) and pass into that the instance of the Config object created earlier.  This will then tell the Network Object everything it needs to know to connect to the server.

All parts of the Network Object are called externally and controlled from the [Main Library](Main Library) which contains the event loop to check for new server messages, toss those messages around, and call the timer functions.

### Authentication with the IRC Server
Authentication is both simple and tricky on IRC.

On a basic level you just need to tell an IRC server who you are (provide a Nick with the NICK command) and some user information such as a Real Name and a User Name (via the USER command).  Then, in theory, the server lets you on.  Problems creep up though.

The most basic issue is that the server only sends one confirmation message which is a "001" response that means a person is authenticated.  Then it dumps onto the user the MOTD (Message of the Day) and all the server information it thinks a person might need.  If, however, your Nick is taken or you need a password (which Snowboard does not handle right now) it responds differently.

The Authentication system is divided into stages.  Each stage requires to move onto the next stage or wait for confirmation.  In the case of a Nick problem, the server requires the connection to have a valid Nick to understand the USER command.  The USER command is required before authentication is done.  This means that the bot can't wait for a Nick confirmation the way it does when a Nick change happens during normal use.  Instead it has to wait for there to be nothing happening - if something happens, then it knows that the Nick is bad and to make a new on.  However, if the nick is good it needs to send the USER command before timeout.  This means the Authentication system can be failure prone during heavy lag periods and it is best to use a Nick that is registered with NickServ (if available) to ensure that the Nick is available when the bot goes to use it.

To complicate matters many IRC servers behave, in what I call, a douchey way.  They expect the connected system to accept incoming information, and even respond to it, before the connection is really live.  Undernet, in particular, wants the system to respond to a series of at least two PING/PONG cycles before it will accept both the NICK and USER commands.  Othe servers will not accept the login information until they have sent the client at least one or two NOTICE messages.  This means Snowboard has to decide for itself if it has to wait for incoming data, respond to a PING, or just login before the server times out the attempt.

### Ready to Use
Once authenticated Snowboard will wait until it knows the MOTD is finished before flagging authentication as complete.  Once that is complete, the bot joins all configured channels and initializes its timers.

Up until this point Main isn't handling events, they are handled by the connect() and auth() functions of the Network object.  Once auth() completes and the connection is found to be good, Main starts to process server messages.  Up until this point, Main does not pass any messages onto scripts and has not yet initialized any timers.  This means scripts cannot act on messages that occur before the MOTD has completed, and the joinAll() function will run before any scripts are allowed to act.

## Breakdown of Functions
Ideally the organization of objects and what they deal with is built-in functions for maintaining a connection to the network are handled by the Network Object.  This object contains all the required options and data for a connection to a single network.  It manages its list of Nicks, Channels, who is Authenticated, and is capable of Pinging the server.

Main acts as a go-between.  It passes network messages from the Network Object back and forth between the Network Object and then decides what to do with them.  Some things get passed back into the Network Object in the form of calling functions to deal with certain responses that are intergal to maintaining a connection to the server and staying up to date what what is going on.

When Main calls functions within Network, it is generally something that the administrator should not have to deal with or look at.  These are just part of staying on IRC and keeping data structures up to date.

All user commands (and additional scripts) are processed through the [Scripts Object](Scripts Class) which receives calls from Main passing along the required information using either the Network object or an [ircMessage Object](ircMessage Class) with contains the data on who sent a message, where it was supposed to go to, what the message is, and the Network Object.

Commands to be returned to the IRC server are processed in the form of a list of strings each composing a single command to send back to the IRC server.  Main gets lists from Scripts or from Network and then passes them back into Network via the sendCommand function.  In general (unless required) something called on from Scripts should not need to access the sendCommand function of the Network object directly.  They should add commands to the command list and pass it back through to Main where it will be sent with everything else.  This isn't required, the Network object can be called directly, it is just not recommended.