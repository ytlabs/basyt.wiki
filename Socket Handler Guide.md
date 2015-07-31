Since we have designed Basyt not-to-be-restrictive and handling websocket communication is a free style implementation Basyt does not have further features on websocket connections. Another reason to leave websocket handler out of Basyt's boundaries is that communication is highly dependent with client-side implementation and that is not Basyt's main concern, even if we have **basyt-angular**. 

Websocket connection is enabled by Basyt Configuration `basyt.enable_ws` property.
It is ready to receive connections.
If builtin user management is enabled as well, connection waits for authentication for 15 seconds.
Once connection is authenticated it generates an event **authenticated**.
This is the right point to engage socket handler.

### Binding socket handler function

A minimalist socket handler function can be implemented as given below;

```js
var socketHandler = function (socket) {
  socket.on('disconnect', function(){
    console.log('socket is disconnected');
  })
}
```

`socketHandler` function can be bound to socket-io object's **authenticated** event on the file Basyt is initialized. Following is a minimalist file template to initialize a Basyt application.

```js
var basyt = require('basyt'),
  config = require('./config'),
  basytApp;

var socketHandler = function (socket) {
    // setup
    socket.on('disconnect', function(){
      // tear down
    })
  };  


basytApp = new basyt();

basytApp.ws_server.on('authenticated', socketHandler);

module.exports = basytApp.app;
```

### Credentials of connected authenticated user

[socketio-jwt](https://github.com/auth0/socketio-jwt) handles the jwt authentication for us and sets  `decoded_token` property of `socket` argument to have jwt payload. So it is the same data with `request.auth_user`.
