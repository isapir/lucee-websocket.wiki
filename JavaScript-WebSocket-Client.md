WebSockets are supported for about 94% of Web users at the time of this writing (meaning that it might be even more by the time you read this).  To see browser support for WebSocket please visit [Can I Use > WebSockets](http://caniuse.com/#feat=websockets)

The idea is simple: create a new WebSocket object by passing the server endpoint, configure event handlers for the events that you want to... well... handle, and use its `send()` method to send messages to the server:

    var wsecho = new WebSocket("ws://localhost:8080/ws/echo");

Now you have a WebSocket client instance named wsecho which you can use to send and receive messages (assuming that the server was configured properly for this endpoint and has accepted the connection, of course).

