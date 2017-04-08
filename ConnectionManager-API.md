The ConnectionManager object keeps track of all of the open connections and channels for a specific WebSocket server endpoint.

### broadcast(string channel, string message)

### getChannel(string id)

@returns `Channel` - the [Channel](Channel-API) with the given id, or `null` if no such Channel exist

### getChannels()

### log(string message)

### subscribe(string channel, WebSocket connection)

### unsubscribe(string channel, WebSocket connection)

### unsubscribeAll(WebSocket connection)


