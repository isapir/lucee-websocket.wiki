This example is a simple Echo server, which accepts messages from client connections, and returns them with some arbitrary prefix.

First, create the [listener component](Listener-Component-API):

    /** EchoListener.cfc */
    component {

        function onMessage(websocket, message, sessionScope, applicationScope){

            var message = "Echo from Lucee #Server.lucee.version# [#arguments.message#] @ #getTickCount()#";
            return message;
        }
    }

Note that inside onMessage() you can send messages via the websocket argument, e.g.  `arguments.websocket.sendText(message)` but, for convenience, simply returning a String value will send that message on your behalf.

Now all you have to do is register that listener with an endpoint, e.g.

    /** Application.cfc */
    component {

        // ... more stuff goes here ...

        function onApplicationStart(){

            var endpoint = "/ws/echo";
            var listener = new EchoListener();

            WebsocketRegister(endpoint, listener);
        }
    }

