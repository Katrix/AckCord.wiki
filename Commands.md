# Intro
AckCord comes with a command module to more easily define commands. Commands in AckCord are streams that receive partially parsed messages.  To create a `Commands` object, AckCord needs 3 things.

The first thing is if a command should require a mention of the bot at the start.

The second thing is the valid prefixes to use so that AckCord knows what to look for when parsing the commands.  AckCord looks for any command formatted like this, and categorizes it as a command, `[bot mention] <prefix><command> [args]`. It knows this in the form of a set of categories (`CmdCategory`) containing the prefixes that you pass in. AckCord does not use the description itself, and you can set it to an empty string if you want, or you can use it with an help command or similar.

The third thing is a source of API messages. For simplicity, you can just give it the `Cache` object. You can also give it a custom stream, for example, one from the cache with a filter on it. For example, you could use `GuildStreams` to limit it to a specific guild.


# The handlers
Typically you would create a command factory that contains the name, category, filters, and description for the command to use. You then call the `subscribe` method on the commands object with this factory.  You also specify a combine function which returned parameter to return. The return parameters are a future that returns when the command is unregistered, and the materialized result of running the command (remember, commands are streams).

You can however also call one of the other methods on the commands object to register a command without a factory which returns a source of command messages, which you then handle from there.

# Unregistering commands
Commands can be unregistered by completing the stream. The best way to do this is to use a KillSwitch from Akka. Another less common option is to register another command when one command is used. This command then returns a value once it is used once. The external command then uses this value a `mapAsync` from the external command.

# MessageParser
`ParsedCmdFactory` takes both the handler of the parsed message and a `MessageParser`. A `MessageParser` is a typeclass that simplifies parsing command arguments. It also has auto derivation for ADTs. While `MessageParser` is part of the core module, it is included here because of its use and relevancy.

# CmdFilters
Have you ever had a command that could only be used in a guild, or if the user had some specific permissions or something else like that? That is where the `CmdFilter` comes in.  A `CmdFilter` is NOT a flow, and should not store any state. Instead, it is an object that describes if a given message can execute. If it cannot, it supplies an error message.

# Error handling
By default, AckCord ignores unknown commands or commands with unknown categories. It does however still emit objects for them. You can subscribe to the source of the raw command objects and emit errors for these if you want.

# HelpCmd
AckCord supplies a unique abstract actor called `HelpCmd` which you can use as a base for an help command. To register command to it, send it an `AddCmd` message with the factory for the command, and a future which signals when the future is unregistered. When registering a command, a future like this is returned. You need to specify a factory for the help command yourself.