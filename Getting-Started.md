## Set-Up

### Installing
If you have not done so already, you should first download the dependencies:

    go get github.com/gorilla/websocket
    go get github.com/go-sql-driver/mysql
    go get golang.org/x/crypto/bcrypt

Then (of course) download the server:

    go get github.com/hewiefreeman/GopherGameServer

Now you can start using Gopher Game Server!

### Running The Server
The root package `gopher` has 4 main methods: [`Start()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#Start), [`Pause()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#Pause), [`Resume()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#Resume), and [`ShutDown()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#ShutDown).

The `Start()` method starts the server:

    package main
    
    import (
        "github.com/hewiefreeman/GopherGameServer"
    )
    
    func main() {
        gopher.Start(nil)
    }

The method `gopher.Start()` blocks the thread that it is called on until the server shuts down, so any server initialization must be done before calling `Start()` on the main thread. Most server initialization methods will return an error if called after starting the server anyway. In the above example, we've passed nil to `Start()` to run the server with all the [default core server settings](https://github.com/hewiefreeman/GopherGameServer/blob/f4c0f30db00c34e0698f41c08360055f95e376a0/server.go#L152). The next section will tell you more about the core server settings and their functionalities.

The methods `Pause()`, `Resume()`, and `ShutDown()` can be called just like `Start()` in the above example. Their functionalities are pretty self-explanatory, and you can read more about them in the documentation by clicking the links above.

## Core Server Settings
When starting the Gopher Game Server, you can pass a properly filled [`ServerSettings`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#ServerSettings) struct:

    package main
    
    import (
        "github.com/hewiefreeman/GopherGameServer"
    )
    
    func main() {
        settings := gopher.ServerSettings{
            ServerName: "!s!",
            MaxConnections: 10000,
            
            HostName: "http://example.com",
            HostAlias: "http://www.example.com",
            IP: "192.168.1.1",
            Port: 8080,
            
            OriginOnly: true,
        }
        gopher.Start(&settings)
    }

There are too many `ServerSettings` to go through in this section, but here are some explanations for the required (and recommended) settings to start the server:

  - `ServerName`: The literal name of the server. This is used when making a room that does not have an explicit owner.
  - `MaxConnections`: The number of concurrent client connections the server will accept. If set to 0, the server will accept as many as the system can handle.
  - `HostName`: The host name of your server. This could be localhost, or a domain name for web apps.
  - `HostAlias`: The host name alias of your server. For web apps, this is typically the domain name with the www prefix.
  - `IP`: The IP address of your server.
  - `Port`: The port number you want to run the server on.
  - `OriginOnly`: When set to true, incoming client connections will be tested to see whether the connection is coming from the `HostName` or `HostAlias`. If the client connection is not coming from the `HostName` or `HostAlias`, the connection will be refused. This is mostly used for web apps.

More `ServerSettings` will be explained in other sections when they are necessary for certain features. In the mean time, you can take a look at the [documentation](https://godoc.org/github.com/hewiefreeman/GopherGameServer#ServerSettings) on `ServerSettings`.