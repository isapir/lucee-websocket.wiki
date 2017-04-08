The ConnectionManager object keeps track of all of the open connections and channels for a specific WebSocket server endpoint.

### broadcast(string channel, string message)

Sends the `message` to all of the subscribers of the Channel `channel`.

@param `channel` the id of the Channel

@param `message` the message to send

### getChannel(string id):Channel

@returns the [Channel](Channel-API) with the given id, or `null` if no such Channel exist

### getChannels():Map<String, Int>

@returns a [`java.util.Map`](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html) where the keys are Channel IDs and the values is the number of subscribers.

### log(string message)

Logs the `message` to the `websocket` log with level INFO.

### subscribe(string channel, WebSocket connection)

Subscribes the `connection` to the Channel identified by `channel`. The Channel is created if it does not exist.

### unsubscribe(string channel, WebSocket connection)

Unsubscribes the `connection` from the Channel identified by `channel`. If the Channel is empty it will be closed.

### unsubscribeAll(WebSocket connection)

Unsubscribes the `connection` from all of the Channles to which it is subscribed.

