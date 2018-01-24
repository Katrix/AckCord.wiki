# Intro
While AckCord comes with a default setup to connect using `DiscordShard`, it is by far not the only approach. In this section we will look at other ways to wire up the actors, and what to remember when doing so. For all of these approaches, I would recommend looking at how the [default shard](https://github.com/Katrix-/AckCord/blob/master/ackCordCore/src/main/scala/net/katsstuff/ackcord/DiscordShard.scala) is wired up, and base your code off that. One special thing about the shard actor is that it is tagged, so you cannot pass any arbitrary actor to a method that expects the shard actor. Use the method `DiscordShard.tagClient` to get such a tagged actor.

# Removing the cache
One thing you can do is to remove the cache. The most obvious sign of not working the cache is working the raw objects and events that come directly from the gateway instead. First of, what you want to do is to create the `GatewayHandler`. To work with the gateway events, pass a `Source` and a `sink` to the gateway handler, which are the inputs and outputs of the gateway. For sending requests, you can use one of the more heavyweight flows in `RequestStreams`. You can get the credentials for these from class `BotAuthentification`.

# Using only the request flows
You can also choose to only use request flows, for example, if you have an OAuth2 application. Just remember to use the correct authentification.
