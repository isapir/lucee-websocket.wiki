# WebSocket API

The WebSocket object is passed into many of the event handling methods as an argument named `websocket`.  It implements the [`javax.websocket.Session`](https://docs.oracle.com/javaee/7/api/javax/websocket/Session.html) interface, and allows you to interact with the connection via the methods below.

### getApplicationScope()

@returns the Application Scope that is associated with this connection

### getAsyncRemote()

### getBasicRemote()

### getConnectionManager()

see [ConnectionManager API](ConnectionManager-API)

### getId()

@returns `string` - the WebSocket Session Id. see https://docs.oracle.com/javaee/7/api/javax/websocket/Session.html#getId--

### getMaxIdleTimeout()

@returns `long` - the idle timeout. see https://docs.oracle.com/javaee/7/api/javax/websocket/Session.html#getMaxIdleTimeout--

### getOpenSessions()

@returns - all the open WebSocket connections for the raw endpoint. see https://docs.oracle.com/javaee/7/api/javax/websocket/Session.html#getOpenSessions--

### getRequestURI()

### getSessionScope()

@returns the Session Scope that is associated with this connection

### getUserProperties()

### isOpen()

### isSecure()

### sendText(string message)

### sendTextAsync(string message)

### setMaxIdleTimeout(long milliseconds)

### subscribe(string channel)

### unsubscribe(string channel)

### unsubscribeAll()



# TODO: add close() and close(reason)