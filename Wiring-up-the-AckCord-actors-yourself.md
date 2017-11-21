# Intro
While AckCord comes with a default setup to connect using `DiscordClient`, it is by far not the only approach. In this section we will look at other ways to wire up the actors, and what to remember when doing so. For all of these approaches, I would recommend looking at how the [default client](https://github.com/Katrix-/AckCord/blob/master/ackCord/src/main/scala/net/katsstuff/ackcord/DiscordClient.scala) is wired up, and base your code off that. One special thing about the client actor is that it is tagged, so you cannot pass any arbitrary actor to a method that expects the client actor. Use the method `DiscordClient.tagClient` to get such a tagged actor.

# Sharding the bot
AckCord still doesn't have any sharding support at all. That does not stop you from setting it up though. While this technically doesn't require you to wire up the actors yourself, it is still placed here because it is the place that fits it the best. To shard your bot with AckCord, simply create several clients, and give them a different setting object where the shard information is different.

# Removing the cache
Another thing you can do is to remove the cache. The most obvious sign of not working the cache is working the raw objects and events that come directly from the gateway instead. First of, what you want to do is to create the `GatewayHandler`. To work with the gateway events, pass a sink to the gateway handler, which controls what happens with the events. For sending requests, you can use one of the more heavyweight flows in `RequestStreams` You can get the credentials for these from class `BotAuthentification`. For the request streams, remember that the default streams do not replay the response to the response actor in the request wrapper. If you want behavior like that, you need to implement it yourself.

# Using multiple request streams
While you can send all your requests to the client actor, in many cases, it might be much more convenient to use one of the simpler flows in the `RequestStreams` object. This is especially true if you want the response object from a request.


# Using only the request flows
You can also choose to only use request flows, for example, if you have an OAuth2 application. Just remember to use the correct authentification.
