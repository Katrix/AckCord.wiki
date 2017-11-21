# Intro
AckCord comes with a command module to more easily define commands. Commands in AckCord are actors that receive messages with the arguments, the message, the cache, and maybe some other stuff. An actor called `CmdRouter` parses sent messages, and decide if a message is a command, and where to send the command message. The commands themselves are then a pipeline of actors processing a message, how many depends on how much processing you do.

# The handlers
The most basic of these is an actor that receives `Command` messages. Normally you will probably either use the `CmdHandler` or `ParsedCmdHandler` actor traits to define commands. The `CmdHandler` takes the arguments unparsed, while `ParsedCmdHandler` tries to parse them beforehand. To do this, you need a `CmdParser`, which is a normal actor that takes `Command` messages. This actor parses the command, and then relay the parsed arguments to the `ParsedCmdHandler` (or whatever next step is in the pipeline).

# MessageParser
`CmdParser` takes both the handler of the parsed message and a `MessageParser`. A `MessageParser` is a typeclass that simplifies parsing command arguments. It also has auto derivation for ADTs. While `MessageParser` is part of the core module, it is included here because of its use and relevancy.

# CmdFilters
Another actor you can add to your pipeline is the command filter actor. Have you ever had a command that could only be used id a guild, or if the user had some specific permissions or something else like that? That is where the filter actor comes in. To use it, you need a `CmdFilter`. A `CmdFilter` is NOT an actor, and should not store any state. Instead, it is an object that describes if a given message can execute. If it cannot, it supplies an error message. Then once you have a bunch of filters, you pass them all to `CommandFilter.createActorFilter` together with the command handler and the client.

# CmdCategory
AckCord used objects to group commands into categories. Just extend CmdCategory and create a category. The category also has a name for the help command to use.

# CmdFactory
Creating this pipeline by hand can be both tiresome and error-prone. As such, AckCord groups all of this together in a factory object which is what you normally use to register your commands. If you use a parsed command handler, you use `ParsedCmdFactory`, if not you use `BaseCmdFactory`.

# CommandRouter
Once you finally have all of that together, you can create a `CmdRouter` to handle your commands. To create a `CmdRouter`, you need the client, if a mention should be required before the command, an error handler, and a help command. Once you have the router, send `RegisterCmd` messages to it. To unregister a command, stop the command actor itself. When the actor is stopped, it is unregistered from both the command handler and the help command.

# CmdErrorHandler
`CmdErrorHandler` is an actor that handles what happens when an invalid command is used, or if no command was used.

# HelpCmd
When creating the `CmdRouter`, you can also pass in an help command. This command is registered as soon as the router starts up. In addition to that, it is also sent messages whenever a command is registered. It can also automatically unregister a command when it is stopped.
