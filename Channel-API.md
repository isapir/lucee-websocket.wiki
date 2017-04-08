A Channel maintains a [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html) of [WebSocket](WebSocket-API) connections.

### getId():String

@returns the `id` or `name` of the channel.

### getSubscriberCount():int

@returns the number of subscribers to the channel

### getSubscribers():Set<WebSocket>

@returns a new [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html) of [WebSocket](WebSocket-API)
