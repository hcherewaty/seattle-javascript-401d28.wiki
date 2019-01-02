# Socket.IO - a JavaScript library for real-time web applications

## Notes

Real-time Application examples:  Instant messenger (Whatsapp, Facebook messenger), push notifications, collaboration applications (google docs), online gaming (Call of Duty).

Real-time applications like these are that function within a timeframe that the user senses as immediate, or "real-time".  Sockets are a common architecture real-time apps compared to slower alternatives as they allow for bi-directional communication channel between client and server.

### Sockets work on events.

Reserved events that are accessed via the socket object on server side:
* Connect
* Message
* Disconnect
* Reconnect
* Ping
* Join 
* Leave

Some reserved events via the socket object on the client side:
* Connect
* Connect_error
* Connect_timeout
* Reconnect

### Broadcasting
Broadcasting can be used to send messages to all connected clients.  Message recipients can be narrowed down to:  all connected clients, clients on a namespace, and clients in a particular room.

### Namespace
Socket.IO allow namespaces, meaning ability to assign different endpoints or paths.  This allows for the minimization of resources (TCP connections) and separate concerns of app by way of separation of channels.  Multiple namespaces share the same websockets connection (and reduced socket ports on server).  Namespaces are on the server side, but joined by clients by way of request to the server.

* The root namespace is '/' is default.  This is what clients will connect to if not otherwise specified upon connection. 

### Rooms 
Rooms are a way to allow sockets arbitrary channels that they can join and leave within a namespace.  Rooms can, however, only be joined server-side.
* To join a room, use the join method on the socket to subscribe.  
* To join a room, provide the room name as an argument in the function call.

### Handling errors client-side
To handle errors in production code, use out-socket object that was created for the client.
Built-in events from API:
*Connect − When the client successfully connects.
* Connecting − When the client is in the process of connecting.
* Disconnect − When the client is disconnected.
* Connect_failed − When the connection to the server fails.
* Error − An error event is sent from the server.
* Message − When the server sends a message using the send function.
* Reconnect − When reconnection to the server is successful.
* Reconnecting − When the client is in the process of connecting.
* Reconnect_failed − When the reconnection attempt fails.

### Debugging
Socket.IO provides the **debug** module to allow for easier debugging on both server-side and client-side.
* Server-side example:  `DEBUG=* node app.js` - this colorizes the output on the server console.
* Client-side example:  `localStorage.debug = '*';` - Refresh page and same debugging tools on console for client-side.  
* Client-side:  `localStorage.debug = 'socket.io-client:socket';` limits the output to get debug info with incoming data from socket.

### Fallbacks
Socket.IO provides fallback mechanisms to deal with constraints due to cross-browser issues, websocket implementations, firewalls, port blocking, etc.
* WebSockets
* FlashSocket
* XHR long polling
* XHR multipart streaming
* XHR polling
* JSONP polling
* iframes


  