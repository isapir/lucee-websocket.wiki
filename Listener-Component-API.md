# Listener Component API

The Listener Component is a simple CFC that you write in order to handle WebSocket events.  It may implement any of the methods below, which will be called by the WebSocket extension when certain events are triggered.

All of the methods are optional, meaning that you don't need to implement any method that handles an event which you prefer to ignore.

All of the methods are called with named arguments, meaning that using different names or order in the method signature will have no affect on the arguments.

onHandshake:

    onHandshake():[boolean]

onOpen:

    onOpen():[boolean]

onMessage:

    onMessage():[string]

onError:

    onError()

onClose:

    onClose()

    

