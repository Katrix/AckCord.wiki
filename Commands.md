# Intro
AckCord comes with a command module to more easily define commands. Commands in AckCord are actors that receive messages with the arguments, the message, the cache, and maybe some other stuff. An actor called `CommandRouter` parses sent messages, and decide where to send the command message. The commands themselves are then a pipeline of actors processing a message, how many depends on how much processing you do.

# The handlers
The most basic of these is an actor that receives `Command` messages. Normally you will probably either use the `CommandHandler` or `ParsedCommandHandler` actor traits to define commands. The `CommandHandler` takes the arguments unparsed, while `ParsedCommandHandler` tries to parse them beforehand. To do this, you need a `CommandParser`, which is a normal actor that takes `Command` messages. This actor parses the command, and then relay the parsed arguments to the `ParsedCommandHandler` (or whatever next step is in the pipeline).

# MessageParser
`CommandParser` takes both the handler or the parsed message and a `MessageParser`. A `MessageParser` is a typeclass that simplifies parsing command arguments. It also has auto derivation for ADTs. While `MessageParser` is part of the core module, it is included here because of its use and relevancy.

# CommandFilters
Another actor you can add to your pipeline is the command filter actor. Have you ever had a command that could only be used id a guild, or if the user had some specific permissions or something else like that? That is where the filter actor comes in. To use it, you need a `CommandFilter`. A `CommandFilter` is NOT an actor. Instead, it is an object that describes if a given message can execute. If it cannot, it supplies an error message. Then once you have a bunch of filters, you pass them all to `CommandFilter.createActorFilter` together with the command handler and the client.

# CmdCategory
AckCord used objects to group commands into categories. Just extend CmdCategory and create a category. The category also has a name for the help command to use.

# CommandRouter
Once you finally have all of that together, you can create a `CommandRouter` to handle your commands. To create a `CommandRouter`, you need a map, from the categories, to a map from the strings to the command props (`Map[CmdCategory, Map[String, Props]`). The strings in the inner map are the name of the commands.

# CommandMeta
Juggling all of these different concepts at the same time can quickly become tiring. That is where CommandMeta comes to the rescue. CommandMeta groups together all these different ideas into a single object. You usually represent CommandMeta as a method `cmdMeta` that sits beside the props method for the command. Once you have all your `CommandMeta`s, you can then call `CommandMeta.routerMap` and it automatically constructs the command map of all the commands, including parsers and filters.
