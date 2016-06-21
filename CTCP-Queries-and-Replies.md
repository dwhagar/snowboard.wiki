# CTCP
CTCP stands for Client-to-Client Protocol and allows clients to talk to each other using a call-and-response format.

The easy question to ask is, why...  Since clients can already talk to each other over the network anyway.  Well, the short answer to this is, I'm not sure why CTCP is a thing, but it is used and used a lot.

More information can be found [here](http://www.irchelp.org/irchelp/rfc/ctcpspec.html) which goes into a lot more detail than I'm personally willing to.  That document does give the impression that CTCP could be used for clients to attach requests for extended information within a normal IRC message.  I can't say for sure if I've ever seen that happen, if it has happened when I've been on IRC it did so completely behind the scenes.

## What is CTCP used for?

The two most common things CTCP is used for are client-to-client _pings_ and _actions_.

You know when you type:

    /me does some crazy shit!
And the other side sees:

    * Bob does some crazy shit!

That is a CTCP ACTION command.

A CTCP PING is just as useful and a lot more obvious.  On most IRC clients, you send a ping just by typing it as its own command.

    /ping Someone

But what is actually happening is you're sending a specially encoded message to someone, their client then sends you a response that will come back to you something like this:

    -Someone CTCP- PING (0.28587 sec)
    [PING reply] Someone 0 seconds

Or some other similar scheme of displaying it.

As one can tell, CTCP can be quite important.

## How to do CTCP with Snowboard

CTCP is a complicated protocol in some ways, and simple in others.

Basically the idea is that a CTCP message is sent either via a PRIVMSG or NOTICE command but differs in the fact that its data is tagged with ASCII character code 1 (01 or 001 if you prefer) in terms of Python this is represented by "\x01".  Normally a CTCP query is sent using a PRIVMSG command to the server, the data of that command (i.e. the message) is tagged with \x01 on either side, so you end up with a kind of strange message:

You send:

    PRIVMSG Someone :\x01SOMETHING\x01

The other side receives:

    :You!you@yourhost.com PRIVMSG Someone :\x01SOMETHING\x01

Additionally a _query_ will use a PRIVMSG command to send the message where as a _reply_ will send its reply using a NOTICE message.

To tell the difference Snowboard changes things a bit on their way from the IRC server back to the user scripts (and from the user scripts back to the server) to make things a bit easier for the user to deal with.

Snowboard converts queries and replies so that they show the following as their command:
* ACTION (there is no reply for this CTCP command)
* VERSION / VERSIONREPLY
* SOURCE / SOURCEREPLY
* PING / PINGREPLY
* TIME / TIMEREPLY
* USERINFO / USERREPLY
* CLIENTINFO / CLIENTREPLY

This way a person wanting to send a CTCP query or CTCP reply need not worry about encoding it or how to send it, they just tell Snowboard to send the command:

    ACTION Someone :does something

Snowboard will then process it, and turn it into:

    PRIVMSG Someone :\x01does something\x01

Or if someone wants to send a ping or a ping reply:

    PING Someone :1234567890.1234567
    PINGREPLY Someone :1234567890.1234567

Snowboard will translate these into:

    PRIVMSG Someone :\x01PING 1234567890.1234567\x01
    NOTICE Someone :\x01PING 1234567890.1234567\x01

## Why translate it?
Well, I wouldn't normally.  I prefer to give the person running Snowboard as accurate data as possible for what the server sends back to them (and what they need to send to the server), I think that gives Snowboard a lot of power for developers.  However, when I was trying to figure out how to make Snowboard do a proper ping reply I found surprisingly little documentation on CTCP.  A server ping is easy enough to find documentation for, but a CTCP PING proved very difficult in discovering how to format a response.

Since it is encoded using an unprintable character, even with Snowboard set for full verbosity once cannot see the special \x01 character on either end of the text.

I don't want to make my users dig down through the IRC protocol specs to be able to use CTCP in their bots, thus, I provided the known commands that I could find and in doing so also provided a framework for adding new ones.