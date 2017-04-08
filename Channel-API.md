A Channel maintains a [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html) of [WebSocket](WebSocket-API) connections.

### getId()

@returns `string` - the `id` or `name` of the channel.

### getSubscriberCount()

@returns `int` - the number of subscribers to the channel

### getSubscribers()

@returns `Set` - a new [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html) of [WebSocket](WebSocket-API)
