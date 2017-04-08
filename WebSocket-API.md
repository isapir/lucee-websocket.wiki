# WebSocket API

The WebSocket object is passed into many of the event handling methods as an argument named `websocket`.  It implements the [`javax.websocket.Session`](https://docs.oracle.com/javaee/7/api/javax/websocket/Session.html) interface, and allows you to interact with the connection via the methods below.

### getAsyncRemote()

### getBasicRemote()

### getConnectionManager()

### getId()

### getApplicationScope()

### getSessionScope()

### getMaxIdleTimeout()

### getOpenSessions()

### getRequestURI()

### getUserProperties()

### isOpen()

### isSecure()

### sendText(string message)

### sendTextAsync(string message)

### setMaxIdleTimeout(long milliseconds)

### subscribe(string channel)

### unsubscribe(string channel)

### unsubscribeAll(string channel)


