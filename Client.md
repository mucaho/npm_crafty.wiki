# npm_crafty.client

The npm_crafty client module. <br />
Allows construction of crafty client instance with net features and offers methods to connect these net features to socket.io.


* * *

### npm_crafty.createClient(label) 

Construct a Crafty client instance with net features enabled. <br />
The <code>label</code> is used to determine which code to execute.

**Parameters**

**label**: `string`, the label to use for this client instance

**Returns**: `Crafty`, the newly created Crafty client instance with net features enabled

**Example**:
```js
var npm_crafty = require("npm_crafty");
var Crafty = npm_crafty.createClient("CLIENT");
```


### npm_crafty.setServer(Crafty, socket) 

Bind the server <code>socket</code> to the Crafty client instance.
The Crafty net features will use this <code>socket</code> to communicate with the server.

**Parameters**

**Crafty**: `Crafty`, the Crafty client instance to bind the socket to

**socket**: `Socket | Sockets`, the socket or socket namespace to use for communication with server

**Returns**: `Crafty`, the Crafty instance for method chaining

**Example**:
```js
var npm_crafty = require("npm_crafty");
var Crafty = npm_crafty.createClient("CLIENT");
npm_crafty.setServer(Crafty, socket);
```


### npm_crafty.setupDefault(immediateFN, connectFN, disconnectFN, serverAddress) 

Setup a default browser client, which will connect to the node server of the website automatically. <br />
Each callback will be called at the appropriate times.
Communication will be set to the default <code>'/'</code> namespace.

**Parameters**

**immediateFN**: `function`, will be called immediately once all libraries are loaded

**connectFN**: `function(Socket)`, will be called when the client connects to the server

**disconnectFN**: `function(Socket)`, will be called when the client disconnects from the server

**serverAddress**: `string`, the server address to connect to (auto-resolved usually and thus can be omitted usually) e.g. "http://localhost"


**Example**:
```js
var npm_crafty = require("npm_crafty");
var Crafty;
npm_crafty.setupDefault( function () { //immediate callback
    Crafty = npm_crafty.createClient("CLIENT");
}, function (socket) { //connect callback
    npm_crafty.setServer(Crafty, socket);
}, function (socket) { //disconnect callback
});
```



* * *










