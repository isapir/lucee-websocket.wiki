# Listener Component API

The Listener Component is a simple CFC that you write in order to handle WebSocket events.  It may implement any of the methods below, which will be called by the WebSocket extension when certain events are triggered.

All of the methods are optional, meaning that you don't need to implement any method that handles an event which you prefer to ignore.

All of the methods are called with named arguments, meaning that using different names or order in the method signature will have no affect on the arguments.

### onHandshake:

    onHandshake(endpointConfig, request, response, sessionScope, applicationScope)[:boolean]

@param `endpointConfig` - javax.websocket.server.ServerEndpointConfig - see https://docs.oracle.com/javaee/7/api/javax/websocket/server/ServerEndpointConfig.html

@param `request` - javax.websocket.server.HandshakeRequest - see https://docs.oracle.com/javaee/7/api/javax/websocket/server/HandshakeRequest.html

@param `response` - javax.websocket.HandshakeResponse - see https://docs.oracle.com/javaee/7/api/javax/websocket/HandshakeResponse.html

@param `sessionScope` - 

@param `applicationScope` -

### onOpen:

    onOpen(websocket, endpointConfig, sessionScope, applicationScope)[:boolean]

@param - `websocket` - see [WebSocket API](WebSocket-API)

@param `endpointConfig` - javax.websocket.EndpointConfig - see (https://docs.oracle.com/javaee/7/api/javax/websocket/EndpointConfig.html)

### onMessage:

    onMessage(websocket, message, sessionScope, applicationScope)[:string]

### onError:

    onError(websocket, throwable, sessionSCope, applicationScope)

### onClose:

    onClose(websocket, closeReason, sessionSCope, applicationScope)

    

