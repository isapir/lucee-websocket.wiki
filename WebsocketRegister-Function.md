The WebsocketRegister function is used to configure the server to accept WebSocket connections at the specified `endpoint`, and registers a `listener` component to handle events of WebSocket connections made to that endpoint.

    WebsocketRegister(String endpoint, Component listener):ConnectionManager

It takes two arguments:

@param endpoint - a String that specifies the URI for incoming connections

@param listener - a Component that utilizes the [WebSocket API](WebSocket-API)

And returns: 

@returns - a [ConnectionManager](ConnectionManager-API) object that is specific to that endpoint

## Usage

You only need to call WebsocketRegister() once, so one good place to put it is in Application.cfc's `onApplicationStart()` method.  If your listener component changes for whatever reason, though, you will have to register the new one with the endpoint by calling that function again.

    /** Application.cfc */
    function onApplicationStart(){

        var endpoint = "/ws/echo";
        var listener = new EchoListener();

        WebSocketRegister(endpoint, listener);
    }

At this point your listener object will receive events to the methods that it implements as per the [Listener Component API](Listener-Component-API).

So if your `EchoListener` component implements the `onMessage()` method, it will be called each time a new message arrives at the registered `endpoint`.

    /** EchoListener.cfc */
    function onMessage(websocket, message, sessionScope, applicationScope){

        var appName = arguments.applicationScope.applicationName;
        var message = "Echo from Lucee #Server.lucee.version# in #appName#: #arguments.message#";

        /* you can send messages via the websocket argument, e.g.
             arguments.websocket.sendText(message);
        // but an easier way is to simply return a String value which will be sent for you by the extension //*/

        return message;
    }