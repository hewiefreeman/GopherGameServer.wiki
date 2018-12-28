Gopher's SQL features will enable you to use all the `database` package's functionalities:

  - Account creation
  - Logging users in with their account name, password, and any custom checks
  - Auto-login with generated secure keys
  - Custom account information
  - Friending

If you do not wish to use the SQL features, you will need to implement your own mechanisms for the features listed above.

## Set-Up
Before you can use the SQL features, you will need a MySQL or similar database installed and running on your system. You can acquire the latest version of MySQL at: [www.mysql.com](https://www.mysql.com/)

Once you've installed and ran SQL database, you will need to make a new user that Gopher will use to log into the database with. Make sure the user has the following privileges granted: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `EXECUTE`, `CREATE`, `ALTER`, `REFERENCES`, and `DROP`. You also will need to know the following information about your database for later: IP address, port number, and network protocol. If you haven't done so already, make a database where Gopher can create it's tables.

Now, with all this information you can set the required entries in `gopher.ServerSettings` to enable the SQL features:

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

            // Using a TLS/SSL connection is highly recommended when using SQL features!
            TLS: true,
            CertFile: "C:/path/to/certificate.pem",
            PrivKeyFile: "C:/path/to/privkey.pem",
            
            // Enable SQL features
            SqlIP: "localhost",
            SqlPort: 3306,
            SqlProtocol: "tcp",
            SqlUser: "userName",
            SqlPassword: "password",
            SqlDatabase: "databaseName",
        }
        gopher.Start(&settings)
    }

> **Warning**: As stated in the above comment, it is highly recommended to use an encrypted TLS/SSL connection when using the SQL features, or sensitive account information can be compromised with network "snooping" (AKA "sniffing").

With these entries in `ServerSettings` set, Gopher will now use the database to log clients in, enable clients to sign-up, and enable friending. A client will be required to sign-up before logging in unless they log in as a guest.