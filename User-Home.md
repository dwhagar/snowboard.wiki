Please note, in this early stage all commands are in flux, and could change from what is posted here.  I will try to keep it up to date.

# Snowboard Commands
## In Channel Commands

    <Bot Nick>, who are you?

Causes the bot to tell everyone who it is.

## Private Message Commands

    quit

Quits from IRC.

    who are you?

Causes the bot to tell the person who it is.

### User Management

    adduser user hostmask password level [flags]

Adds a user to the global user database.  If a user with that name already exists, the command will fail.  Also, be aware that the bot doesn't distinguish between similar hostmasks very well which could lead to user miss-identification.

_user_ : Username of the person to be added.

_hostmask_ : A single hostmask to add for the bot to identify the user against.

_level_ : The numeric user level for the new user.

_flags_ : Optional, in the format of _approved:denied_, _approved_, or _:denied_ it adds a list of flags for the bot to control access with.

    deluser user

Deletes a user from the global database by user name.

_user_ : Username of the person to be deleted.

    ident password

Identifies a user to the bot.

_password_ : The users password.
   
    listusers [#Channel]

Lists all the users in a database.

_#Channel_ : When specified, the database is listed for a specific channel.