A [`users.User`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User) is a client who has logged into the service, and can now join/leave/create/etc `Room`s, and call any server actions and/or custom client actions you have created. A client who is not logged in as a `User` can still call your custom client actions, so keep that in mind! Also, if you do not plan on using the built-in SQL authentication features, it is highly recommended to make your own authentication mechanism unless the majority of your `Users` will be guests (and accounts do not matter so much).

> **Warning**: When you have a `*users.User` pointer in your code, **DO NOT** de-reference it. Instead, there are many methods for `*User` for retrieving any information about them you could possibly need. De-referencing them could cause data races (which will panic and stop the server) in the `User` fields that get locked for synchronizing access.

## Login and Logout
Logging in should be taken care of almost entirely by the client API. If you want to run your own code as a client is logging in, use the [`gopher.SetLoginCallback()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#SetLoginCallback) method to set a callback that runs when a client attempts to log in. You can even use the callback to check the client's input and decide if the client should be able to log in or not.

Logging out can be taken care of by either the server or client API. You can kick a `User` from the server with the [`*User.Kick()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.Kick) method, or the [`*User.Logout()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.Logout) method if you want to log out a specific connection when using the [`ServerSettings.MultiConnect`](https://godoc.org/github.com/hewiefreeman/GopherGameServer#ServerSettings) feature.

## Joining & Leaving Rooms
You can make a `User` join a `Room` with the [`*User.Join()`] method:

    // Get a User
    user, userErr := users.Get("billyBob")
    if userErr != nil {
        return userErr
    }
    
    // Get a Room
    room, roomErr := rooms.Get("someRoom")
    if roomErr != nil {
        return roomErr
    }
    
    // Make User join the Room
    joinErr := user.Join(room, "")
    if joinErr != nil {
        return joinErr
    }

The `*User.Join()` method takes in a `User` and a connection ID `string` as parameters. The connection ID is only used if you have `ServerSettings.MultiConnect` enabled, otherwise a blank string can be passed. You can get a connection ID for a client by making a custom client action, and having the client call that action. Your handler function for the custom client action will receive a [`actions.Client`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/actions#Client) object, which is where you can get the connection ID for that client.


## User Variables
a `User` variable is much like a `Room` variable, but instead the variable is attached to a `User`. The methods for getting and setting `User` variables are exactly the same as for `Room`s: [`*User.SetVariable()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.SetVariable), [`*User.SetVariables()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.SetVariables), [`*User.GetVariable()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.GetVariable), and [`*User.GetVariables()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User.GetVariables). If you haven't already, check out the usage section for [Room Variables](https://github.com/hewiefreeman/GopherGameServer/wiki/Rooms#room-variables) to get a better understanding of how to set `User` variables as well.