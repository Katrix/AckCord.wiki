# Intro
AckCord comes with a command module to more easily define commands. Commands in AckCord are actors that receive messages with the arguments, the message, the cache, and maybe some other stuff. An actor called `CommandRouter` parses sent messages, and decide where to send the command message. The commands themselves are then a pipeline of actors processing a message, how many depends on how much processing you do.

# The handlers
The most basic of these is an actor that receives `Command` messages. Normally you will probably either use the `CommandHandler` or `ParsedCommandHandler` actor traits to define commands. The `CommandHandler` takes the arguments unparsed, while `ParsedCommandHandler` tries to parse them beforehand. To do this, you need a `CommandParser`, which is a normal actor that takes `Command` messages. This actor parses the command, and then relay the parsed arguments to the `ParsedCommandHandler` (or whatever next step is in the pipeline).

# MessageParser
`CommandParser` takes both the handler or the parsed message and a `MessageParser`. A `MessageParser` is a typeclass that simplifies parsing command arguments. It also has auto derivation for ADT.