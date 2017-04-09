The WebsocketRegister function is used to configure the server to accept WebSocket connections, and registers a Listener component to connections made to the specified endpoint.

    WebsocketRegister(String endpoint, Component listener):ConnectionManager

It takes two arguments:

@param endpoint - a String that specifies the URI for incoming connections

@param listener - a Component that utilizes the [WebSocket API](WebSocket-API)

And returns: 

@returns - a [ConnectionManager](ConnectionManager-API) object

## Usage

You only need to call WebsocketRegister() once, so one good place to put it is in Application.cfc's `onApplicationStart()` method.  If your listener component changes for whatever reason, though, you will have to register the new once with the endpoint by calling that function again.


