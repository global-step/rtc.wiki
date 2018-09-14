### Web Workers

**Pros**

* Mimics multithreading, allowing intensive scripts to be run in the background 
* does not block other scripts from running. 
* Ideal for keeping your UI responsive while also performing processor-intensive functions. 

**Cons**

* Cannot directly interact with the DOM. 
* Communication must go through the Web Worker’s postMessage method.
* Cannot access geolocation on Chrome


***


### Web Sockets/Socket.io

**Pros**

* perfect for any web app that needs to communicate frequently with a server, and could benefit from the server being able to communicate directly with the client
* perfectly suited for a variety of applications, for example chat, teaching, games, trading, etc. Useful for making a product feel more responsive.
* Long established library
* good documentation
* plenty of examples/tutorials online
* works well with React & Rails

**Cons**

* Bloated feature set
* Possibly outdated
* Large library 
* There may be a lightweight alternative websockets library that meets our needs


***


### ActionCable

**Pros**
* Pub/Sub streams are powered by Redis’ Pub/Sub feature. This allows more than one Rails server to share state i.e. publishing to Redis will result in messages being delivered to all servers.
* Redis is a solid, high performance way to power Pub/Sub channels.
* Setting up connections and authentication is simple.
* Client-side connections to the server are made using WebSockets 

**Cons**
* If connection state is lost, then all messages published whilst the client is disconnected too are lost.
* High RAM usage  (3.5GB)


***


### Alternatives

**WS - https://github.com/websockets/ws**

With 9k stars WS is a popular WebSocket is a a client/server library for Node.js that helps to manage things under the WebSocket protocol. 
sockjs - https://github.com/sockjs/sockjs-client
At 6k stars sockjs is a browser JavaScript library that provides a WebSocket-like object with a cross-browser Javascript API which creates a low latency, full duplex, cross-domain communication between the browser and the web server.

**Feathers - https://github.com/feathersjs/feathers**

At nearly 10k stars Feathers is a real-time, micro-service web framework for NodeJS that gives you control over your data via RESTful resources, sockets (plugin) and flexible plug-ins. The feathersjs/socketio module allows to call service methods and receive real-time events via Socket.io when working with node.js. 

**socketcluster - https://github.com/SocketCluster/socketcluster**

SocketCluster is a scalable HTTP + realtime server engine which lets you build multi-process realtime servers that make use of all CPU cores on a machine/instance. Instead of having to run the Node.js server as a single thread it makes your backend more resilient by automatically recovering from worker crashes and aggregating errors into a central log on each host.

**faye - https://github.com/faye/faye-websocket-ruby**

A lightweight alternative to ActionCable. This is a general-purpose WebSocket implementation extracted from the Faye project. It provides classes for easily building WebSocket servers and clients in Ruby. It does not provide a server itself, but rather makes it easy to handle WebSocket connections within an existing Rack application.

**AnyCable - https://github.com/anycable/anycable-rails**

https://evilmartians.com/chronicles/anycable-actioncable-on-steroids
Aims to be a lightweight, performant alternative to Action Cable