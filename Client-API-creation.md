## 📘 Getting started
Creating a client from scratch for Gopher Game Server requires close attention to what the server and client expect from each other. This guide will describe in detail the process of making a client for any language of your choice. Though, for simplicity's sake, we will use JavaScript and references to the [JavaScript API](https://github.com/hewiefreeman/GopherClientJS) as a means of describing how to accomplish all client-side tasks.

First off, we need to be able to connect to a WebSocket as a client. Download and install any libraries for your language that you would need for WebSocket clients. Now we can run an instance of Gopher Gamer Server locally and try to connect:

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

As shown above, the server will open a websocket at it's configured IP address and port number: `"ws://"+ip+":"+port+"/ws"` or `"wss://"+ip+":"+port+"/wss"`