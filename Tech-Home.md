# Technical Documentation
Documentation on how ''''Snowboard'''' works internally.

## Command Line Options

#### -v / --verbose

Verbosity, controls how much information the bot displays back to the console.  Messages increase the more times this option is found in the command line, from 1 (low verbosity) instance to 3 (max verbosity).

#### -i / --init

Initialization mode.  This is a dangerous mode to run more than once.  It is designed to initialize the global database for a configuration with its first admin user and thus unlocks the rest of the commands.  When this option is used, the bot will send a warning to the console.

#### -c / --config

Specifies the configuration file to use.