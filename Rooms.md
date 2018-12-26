You can think of a [`rooms.Room`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#Room) as a place on the server where a [`users.User`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#User) can enter to interact with other `User`s. `Room`s can be created by the server, or by a client if your custom server rules allow it. Before a `Room` can be made, the server needs to know what type of `Room`s can be made, and only those types of `Room` will be accepted for creation.

## Room Types
A [`RoomType`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType) defines a type of room that can be made on the server. `RoomType`s can only be created before starting the server. Here's an example of how to use the [`NewRoomType()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#NewRoomType) method to make a `RoomType`:

    package main
    
    import (
        "github.com/hewiefreeman/GopherGameServer"
        "github.com/hewiefreeman/GopherGameServer/rooms"
    )
    
    func main() {
        rt := rooms.NewRoomType("gameRoom", true)
        gopher.Start(nil)
    }

This creates a new `RoomType` named "gameRoom" before starting the server. The second boolean parameter makes the room a server-only room when true, which means clients cannot create, destroy, or manipulate `Room`s of that `RoomType` in any way.

## Room Broadcasts
`RoomType`s can have broadcasts set for when a `User` enters or leaves. A broadcast sends a message to all `Users` in the `Room` notifying them that another `User` has entered or left the room. You can set the broadcasts for a `RoomType` when creating one with the [`EnableBroadcastUserEnter()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.EnableBroadcastUserEnter) and [`EnableBroadcastUserLeave()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.EnableBroadcastUserLeave) methods:

    package main
    
    import (
        "github.com/hewiefreeman/GopherGameServer"
        "github.com/hewiefreeman/GopherGameServer/rooms"
    )
    
    func main() {
        rt := rooms.NewRoomType("gameRoom", true)
        rt.EnableBroadcastUserEnter()
        rt.EnableBroadcastUserLeave()
        // Can also be typed like:
        // rt.EnableBroadcastUserEnter().EnableBroadcastUserLeave()
        gopher.Start(nil)
    }

Now, when a `User` enters a `Room` of type "gameRoom", all other `User`s in the room will be sent a message notifying them of the entrance. Same goes for when a `User` leaves a `Room` of that type.

## Room Callbacks
`RoomType`s can have callbacks set for when you want to run your own code when a specific action is taken upon it. `RoomType`s have 4 callbacks: create, delete, user enter, and user leave. They can be set with the methods [`SetCreateCallback()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.SetCreateCallback), [`SetDeleteCallback()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.SetDeleteCallback), [`SetUserEnterCallback()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.SetUserEnterCallback), and [`SetUserLeaveCallback()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/rooms#RoomType.SetUserLeaveCallback):

    package main
    
    import (
        "github.com/hewiefreeman/GopherGameServer"
        "github.com/hewiefreeman/GopherGameServer/rooms"
    )
    
    func main() {
        rt := rooms.NewRoomType("gameRoom", true)
        rt.SetCreateCallback(onCreateGameRoom)
        rt.SetDeleteCallback(onDeleteGameRoom)
        rt.SetUserEnterCallback(onEnterGameRoom)
        rt.SetUserLeaveCallback(onLeaveGameRoom)
        gopher.Start(nil)
    }
    
    func onCreateGameRoom(room *rooms.Room) {
        // Code to run after a Room of type "gameRoom" is created
    }
    
    func onDeleteGameRoom(room *rooms.Room) {
        // Code to run after a Room of type "gameRoom" is deleted
    }
    
    func onEnterGameRoom(room *rooms.Room, userName string) {
        // Code to run after a User enters a Room of type "gameRoom"
    }
    
    func onLeaveGameRoom(room *rooms.Room, userName string) {
        // Code to run after a User leaves a Room of type "gameRoom"
    }

The create and delete callback functions need to accept a pointer to a `Room`, which you can use to manipulate the newly created room, or whatever else you may want to do with it. The enter and leave callbacks accept a `Room` pointer as well as a `string` which is the `User` name of the entering/leaving `User`. You can use the [`users.Get()`](https://godoc.org/github.com/hewiefreeman/GopherGameServer/users#Get) method to get a `User` object by name.