# api layout

This document describes the layout and data types of the api. It uses a `TypeScript` notation to describe the data types. 

------------------------------

### /register
**request**
```ts
type Register{
    username: string,
    email: string,
    password: string,
    image: string
}
```
**response**
It'll respond with a `message: string` if successful, and a `error: string` if not.

### /login
**request**
```ts
type LoginRequest{
    email: string,
    password: string
}
```

**response**
all user data

if fail: response with `error: string`


### /conversationrequestresponse

Accept a conversation if one is requested.
**request**
```ts
type RequestResponse{
    sessionKey: string, //the user that sends the request
    requestId: number, //the id of the request
    response: boolean, //accept or decline
}
```

**response**
if accepted
```ts
type Group{
    groupId: number,
    roomCode: string,
    memberIds: number[],
    typeConversation: string
}
```
if declined
```ts
type Message{
    message: string
}
```

**sockets**
if accepted: `emit('requestaccepted')`
```ts
type Group{
    groupId: number,
    roomCode: string,
    memberIds: number[],
    typeConversation: string
}
```

if declined: `emit('requestdeclined')`
```ts
type Message{
    message: string
}
```

### /joinconversation
Joins a converation. If it's open you'll join and the response will be group id, room code, member ids and conversation type. If it's a closed conversation, a conversation request will be created with an corresponding response of 'request sent to ...'.

**request**
```ts
type JoinConversation{
    sessionKey: string,
    groupId: number
}
```

**response**
if success (open conversation)
```ts
type Response{
    groupId: number,
    roomCode: string,
    memberIds: number[],
    typeConversation: string
}
```
if success (closed conversation)
```ts
type Response{
    message: string
}
```
if declined
```ts
type ErrorMessage{
    message: string
}
```

**sockets**
if success (open conversation): `emit('roomupdate')`
```ts
type RoomData{
    roomId: string,
    users: {
        username: string,
        id: number,
        image: string,
        email: string
    }[],
    groups: {
        memberIds: number[],
        groupId: number,
        typeConversation: string,
    }[]
}
```
if success (closed conversation): `emit('joinrequest')`
```ts
type RequestData{
    id: number,
    groupId: number,
    senderId: number
}
```

### /leaveconversation

**request**
```ts
type LeaveConversation{
    sessionKey: string,
    groupId: number
}
```
**response**
if success
```ts
type Response{
    message: string
}
```

### /requestconversation

**request**
```ts
type ConversationRequest{
    sessionKey: string,
    userId: number,
    conversationType: string
}
```


**response**
if success
```ts
type Response{
    message: string
}
```

**sockets**
`emit('directrequest')`
```ts
type DirectRequest{
    id: number,
    type: string,
    senderId: number,
    sentToId: number
}
```

### /joinRoom
Join a room of the conference. (This is not a jitsi room, but a physical room)
**request**
```ts
type JoinRoom{
    sessionKey: string,
    roomId: string
}
```

**response**
```ts
type Room{
    roomId: string,
    users: {
        username: string,
        id: number,
        image: string,
        email: string
    }[],
    groups: {
        memberIds: number[],
        groupId: number,
        typeConversation: string
    }[]
}
```
or an error
```ts
type Error{
    error: string
}
```
**sockets**
`emit('roomupdate')` with the new user
