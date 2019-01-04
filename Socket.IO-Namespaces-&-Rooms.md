# Namespaces

In socket.IO to assign a new path you can use namespaces to do so.  This reduces the number of TCP connections and separates concerns within the app by way of different communication channels.  The default namespace to which users are connected to and use by default is path the '/' route.

* Example on client side of a custom namespace connection:  `const numbers = io.connect('http://localhost:3000/numbers');`
* Exmaple on server side of a custom namespace creation and connection:  `const numbers = io.of('/numbers');` & `numbers.on('connection', (socket) => {
    console.log('Connected to numbers', socket.id); });`

# Rooms 
Arbitrary channels, or "rooms", can be connected to by sockets within a namespace.  Sockets can join and leave these.

* Example to join a room within a namespace:  `  socket.on('join', (room, cb) => {
    socket.join(room);
    cb && cb(`Joined ${room}`);

});`

* Example of connecting to a room:  `numbers.on('connection', (socket) => {
    console.log('Connected to numbers', socket.id);`

# Default room
All sockets within socket.IO are given a random and unique identifier.  This id is used when joining a room and makes broadcasting messages to other sockets easier.

# Disconnection
Sockets will leave all channels automatically upon disconnection.

# Messages from outside 
If sending messages from the outside world, ie., emitting to sockets from outside the socket.IO processes, you can use do this by creating channels that send messages into the process.

* Facilitators to help:  socket.io-redis & socket.io-emitter

