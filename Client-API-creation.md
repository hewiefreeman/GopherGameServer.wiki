  ⚠️ **WORK IN PROGRESS** ⚠️

# Table of Contents

 - [Getting Started](https://github.com/hewiefreeman/GopherGameServer/wiki/Client-API-creation#-getting-started)
 - [WebSocket Callbacks](https://github.com/hewiefreeman/GopherGameServer/wiki/Client-API-creation#-websocket-callbacks)
   - Open Callback
   - Close Callback
   - Message Callback

## 📘 Getting started
Creating a client from scratch for Gopher Game Server requires close attention to what the server and client expect from each other. This guide will describe in detail the process of making a client for any language of your choice. Though, for simplicity's sake, we will use JavaScript and references to the [JavaScript API](https://github.com/hewiefreeman/GopherClientJS) as a means of describing how to accomplish all client-side tasks.

First off, we need to be able to connect to a WebSocket as a client. Download and install any libraries for your language that you would need for WebSocket clients. Now we can run an instance of Gopher Gamer Server locally and try to connect with a function similar to:

([gopher-client.js:177](https://github.com/hewiefreeman/GopherClientJS/blob/master/src/gopher-client.js#L177))
``` javascript
GopherServerClient.prototype.connect = function(ip, port, ssl){
	// ...
	this.ip = ip;
	this.port = port;
	this.ssl = ssl;
	if(ssl){
		this.socketURL = "wss://"+ip+":"+port+"/wss";
	}else{
		this.socketURL = "ws://"+ip+":"+port+"/ws";
	}

	//START WEBSOCKET
	this.socket = new WebSocket(this.socketURL);
	this.socket.addEventListener("open", this.sO);
	this.socket.addEventListener("close", this.sD);
	this.socket.addEventListener("message", this.sR);
}
```

> **NOTE**: If you are writing a client API that you would like to submit as an official client, please make sure that there is an option for connecting via SSL/TLS encrypted sockets as shown above. A WebSocket library that does not support SSL/TLS will not be accepted for an official client!

As shown above, the server will start a WebSocket server on it's configured IP address and port number: `"ws://"+ip+":"+port+"/ws"` or `"wss://"+ip+":"+port+"/wss"` for SSL/TLS connections. Taking that into account, I build the `socketURL` either way, depending on the `ssl` Boolean parameter option. Then you need to listen for the three WebSocket client operations `open`, `close`, and `message`:

``` javascript
this.socket.addEventListener("open", this.sO);
this.socket.addEventListener("close", this.sD);
this.socket.addEventListener("message", this.sR);
```

With the code above, the `open` listener calls `sO()` when the socket successfully connects to the server, the `close` listener calls `sD()` when the socket disconnects, and the `message` listener calls `sR` when the client receives a message from the server. Test out your library's `open` listener and if it gets called, you've successfully connected to the server and completed the first step to making a client! Congrats!

> **NOTE**: Some WebSocket client libraries will have an option between `binary` and `text` for the `message` type recieved from the server. Gopher Game Server uses JSON, which is a `text` type.

## 📘 WebSocket Callbacks
