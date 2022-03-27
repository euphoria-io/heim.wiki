| Table Of Contents |
| :---- | 
| [Packets](#packets)  |
| [Common Components](#common-packet-components) |
| [Client Commands](#client-commands) |
| [Asynchronous Packets](#asynchronous-packets) |


Packets
=======

The heim API is transmitted via websocket in units called *packets*. Each packet is serialized to JSON with UTF-8 encoding for transmission.

Packets originating from the client will always receive a packet from the server in response. If a client sends packets A and B, then the server will always send the response to A before it sends the response to B.

The server may also send packets to the client asynchronously. For example, when a user says something in a room, a packet is broadcast to each other session connected to that room. An asynchronous packet could be transmitted before the response to a client packet is transmitted.

Every packet shares a common top-level structure. Here is a sample ping, sent from the the server to the client on connect.
```js
{
  type: "ping-event",
  data: {
    time: 1428979816,
    next: 1428979846
  }
}
```
The `type`, and `data` fields are common to all packets. The `type` field specifies the command or event being communicated, and this determines the expected structure of the `data` field. This packet is an example of an asynchronous packet.

Non-asynchronous packets use an `id` field:
```js
{
  id: "1",
  type: "send",
  data: {
    content: "hello ezzie!"
  }
}
```

The `id` *should* be given in any packet sent by the client, and its value *should* be unique in the lifetime of the connection. The server *must* include the same `id` when it sends the corresponding response packet, if an `id` was given.

Common Packet Components
========================

Some common definitions used across many packets.

<h4>timestamps</h4>

The heim API uses timestamps to synchronize clients and server. These timestamps are long integers containing the number of seconds since the [Unix Epoch](https://en.wikipedia.org/wiki/Unix_time) in the GMT time zone. When sending the server timestamps, the same format is expected. 

<h4>user</h4>

| Field | Type | Description |
| ----: | :------- |:--------|
| id  | string | Global id of the user. Will be the same across rooms regardless of display name. Always begins with the string 'agent:'. |
| name  | string | Name that should be displayed in the user interface. |
| server_id  | string | Identity of the heim server this user is connected to. |
| server_era  | string | Internal heim API data. |
| session_id  | string | Unique id of the users session. Combination of the users id and a per-session-nonce |

Sample:
```js
{
  id: "agent:8ed8e41c4771ca4f", 
  name: "Max", 
  server_id: "heim.4", 
  server_era: "00g5fg7f12ww0", 
  session_id: "8ed8e41c4771ca4f-00000210"
}
```

<h4>message</h4>

| Field | Type | Description |
| ----: | :------- |:--------|
| time | [timestamp](#timestamps) | Time when server received the clients' send packet. |
| id  | string | Id unique to the room that identifies this message. |
| parent | string | Id of message this send is a reply to. |
| sender | [user](#user)  | User that sent this send. |
| content | string | Content of send to display in room. |
| edited  | boolean | If true, this message has been edited (not implemented). |
| deleted  | boolean | If true, this message has been deleted (not implemented). |

Sample:
```js
{
  time: 1418585715,
  id: "00gd7wc0qgjcw",
  parent: ""
  sender: {
    id: "agent:8ed8e41c4771ca4f", 
    name: "Max", 
    server_id: "heim.4", 
    server_era: "00g5fg7f12ww0", 
    session_id: "8ed8e41c4771ca4f-00000210"
  }, 
  content: "hi!", 
  edited: null, 
  deleted: null
}
```

Client Commands
===============

The following commands are available to the client:

| Type | Purpose |
| ----: | :------- |
| [ping-reply](#ping-reply) | Respond to a ping from the server. |
| [nick](#nick) | Modify the user's display name for this session. | 
| [who](#who) | Receive a listing of live users in the room. |
| [log](#log) | Receive the most recent chat history. |
| [send](#send) | Send a message to the room's chat. |
| [register-account](#register-account) | **coming soon** *Create a new account.* |
| [login](#login) | **coming soon** *Log into an account.* |

<h4>ping-reply</h4>
Euphoria implements a second layer of pings & ping-replies on top of the system built into websockets. Clients will occasionally receive a [ping-event](#ping-event) and *must* reply with a `ping-reply` or the server will close the connection.


| data field | Type | Description |
| ----: | :------- |:--------|
| time | [timestamp](#timestamps) | Current time for the client. |

Request: 
```js
{id: "1", type: "ping-reply", data: {time: 1431519995}}
```

<h4>nick</h4>

Use the nick command to change the user's display name, for subsequent messages sent from the user and for subsequent listings of the room. The user will not be allowed to send messages to a room before sending a nick packet.

Request: 
```js
{id: "1", type: "nick", data: {name: "Ezzie"}}
```

Response: 
```js
{
  id: "1", 
  type: "nick-reply", 
  data: {
    id: "agent:61ea7b275e1248f5", 
    name: "Ezzie", 
    server_id:"heim.3", 
    server_era:"00g5femcgk0lc", 
    session_id:"373f7e9af9f00b71-00000236"
  }
}
```

Other users in the room will be notified of your name change. For a detailed description, see [nick-event](#nick-event).

<h4>who</h4>

Use the who command to fetch the current list of live users in the room.

Request: 
```js
{id: "2", type: "who"}
```

Response: 
```js
{
  id: "2", 
  type: "who-reply", 
  data: [
    {
      id: "agent:61ea7b275e1248f5",
      name: "Logan", 
      server_id: "heim.3", 
      server_era: "00g5femcgk0lc", 
      session_id: "61ea7b275e1248f5-00000236"
    },
    {
      id: "agent:8ed8e41c4771ca4f", 
      name: "Max", 
      server_id: "heim.4", 
      server_era: "00g5fg7f12ww0", 
      session_id: "8ed8e41c4771ca4f-00000210"
    }
  ]
}
```

<h4>log</h4>

Use the log command to fetch the latest *n* messages from the room's chat. 

Request: 
```js
{id: "1", type: "log", data: {n: 50, before:"00c97lmxzgq9s"}}
```

Response:

```js
{
  id: "1",
  type: "log-reply",
  data: [
    {
      time: 1418585715,
      id: "00gd7wc0qgjcw",
      parent: "",
      sender: {
        id: "agent:8ed8e41c4771ca4f", 
        name: "Max", 
        server_id: "heim.4", 
        server_era: "00g5fg7f12ww0", 
        session_id: "8ed8e41c4771ca4f-00000210"
      }, 
      content: "hi!", 
      edited: null, 
      deleted: null
    },
    {
      time: 1418585515,
      id: "00gd7wc7m7z7k",
      parent: "00gd7wc0qgjcw",
      sender: {
        id: "agent:8a55576975ce6e47", 
        name: "Logan", 
        server_id: "heim.3", 
        server_era: "00g5femcgk0lc", 
        session_id: "61ea7b275e1248f5-00000236"
      }, 
      content: "j0!", 
      edited: null, 
      deleted: null
    }]
}
```

<h4>send</h4>

Use the send command to send a message to the room's chat.

Request: 

| Data Field | Type | Description |
| ----: | :------- |:--------|
| content | string |  Content of the send. |
| parent | string | If blank, this send will appear at the bottom of the chat. Otherwise, is the id of the send you are replying to. |

```js
{id: "1", type: "send", data: {content: "hello ezzie", parent:""}}
```

Response:
See [message](#message) for field descriptions.
```js
{
  id: "1",
  type: "send-reply",
  data: {
    time: 1418585715,
    id: "00gd6yy9hvksg",
    parent: ""
    sender: {
      id: "agent:4da8fa7375215589",
      name: "Ezzie",
      server_id: "heim.1", 
      server_era: "00g5fdwjzl91c", 
      session_id: "4da8fa7375215589-00000246"},
    content: "hello ezzie",
    edited: null,
    deleted: null
  }
}
```

The response will also be broadcast to all other users in the room. For details, see [send-event](#send-event)

<h4>register-account</h4>

*Coming soon! This section describes a command that isn't available yet.*

The `register-account` command creates a new account. This command can only be used in a session that is not logged in.

To register an account, you must provide a contact address and a password. The contact address is a combination of **namespace** and **id**, which taken together provide a unique, verified, secret identity for the account.

<h5>Request</h5>

| Data Field | Type | Description |
| ----: | :------- |:--------|
| `namespace` | string | The type of the new account's primary contact address. See the table of supported namespaces below. |
| `id` | string | The new account's primary contact address. |
| `password` | string | A password for the account. |

<h5>Supported Namespaces</h5>

| Namespace | ID |
| ---------: | :-- |
| `email` | An email address. We may contact this address to verify it, send notifications, etc. |


```js
{
  id: "1",
  type: "register-account",
  data: {
    namespace: "email",
    id: "logan@euphoria.io",
    password: "hunter2"
  }
}
```

<h5>Failure Response (already logged in)</h5>

```js
{
  id: "1",
  type: "register-account-reply",
  data: {
    success: false,
    failure_reason: "already logged in"
  }
}
```

<h5>Success Response</h5>

```js
{
  id: "1",
  type: "register-account-reply",
  data: {
    success: true,
    account_id: "00khznsawxo1s"
  }
}
{
  type: "bounce-event",
  data: {
    reason: "authentication changed"
  }
}
```

Notice that you will receive a `bounce-event` upon successful login. This means that you must reconnect. If you reconnect with the same cookie, your new session will be logged in.

<h4>login</h4>

*Coming soon! This section describes a command that isn't available yet.*

The `login` command logs into an account. This command can only be used in a session that is not logged in.

<h5>Request</h5>

The request data is the same as for the `register-account` command (see above).

| Data Field | Type | Description |
| ----: | :------- |:--------|
| `namespace` | string | The type of the new account's primary contact address. See the table of supported namespaces below. |
| `id` | string | The new account's primary contact address. |
| `password` | string | A password for the account. |

```js
{
  id: "1",
  type: "login",
  data: {
    namespace: "email",
    id: "logan@euphoria.io",
    password: "123456"
  }
}
```

<h5>Failure response (invalid password)</h5>

```js
{
  id: "1",
  type: "login-reply",
  data: {
    success: false,
    reason: "access denied"
  }
}
```

<h5>Success response</h5>

```js
{
  id: "1",
  type: "login-reply",
  data: {
    success: true,
    account_id: "00khznsawxo1s"
  }
}
{
  type: "bounce-event",
  data: {
    reason: "authentication changed"
  }
}
```

Notice that you will receive a `bounce-event` upon successful registration. This means that you must reconnect. If you reconnect with the same cookie, your new session will be logged into the account just created.


Asynchronous Packets
====================

| Type | Purpose |
| ----: | :------- |
| [ping-event](#ping-event) | Ping from the server. |
| [snapshot-event](#snapshot-event) | History of current room and list of current users. | 
| [send-event](#send-event) | Message from another user in the room. |
| [nick-event](#nick-event) | Name change for another user in the room. |
| [join-event](#join-event) | A new user joins the room. |
| [part-event](#part-event) | A user leaves the room. |

These packets are sent by the server, sometimes in response to packets from other clients or packets from your client.

<h4>ping-event</h4>
Ping events are used by the server to detect clients that have frozen or timed out. They can also be used by clients to detect connection or server failures.

| Data Field | Type | Description |
| ----: | :------- |:--------|
| time | [timestamp](#timestamps) | Time when this ping was generated. |
| next | [timestamp](#timestamps) | Scheduled time for next ping-event. |

Sample:
```js
{
  type: "ping-event",
  data: {
    time: 1428979816,
    next: 1428979846
  }
}
```
<h4>snapshot-event</h4>

A snapshot event is sent when a client first connects and acts as a combination [log-reply](#log) and [who-reply](#who) packet. 

| Data Field | Type | Description |
| ----: | :------- |:--------|
| identity | string | Your clients unique id. This is the same value as id in [user](#user). |
| session_id| string | Same data as session_id in [user](#user). |
| version | string | Git hash of the current server build. |
| listing | list of [user](#user)| Current users in this room. |
| log | list of [message](#message) | Up to 50 messages of backlog. Equivalent to calling [log](#log). |

Sample:
```js
{
  type: "snapshot-event",
  data: {
    identity: "agent:4da8fa7375215589",
    session_id: "4da8fa7375215589-00000246",
    version: "801ea89a4e410b11410eb61c91971439904e66c0",
    listing: [
      {
        id: "agent:61ea7b275e1248f5",
        name: "Logan", 
        server_id: "heim.3", 
        server_era: "00g5femcgk0lc", 
        session_id: "61ea7b275e1248f5-00000236"
      },
      {
        id: "agent:8ed8e41c4771ca4f", 
        name: "Max", 
        server_id: "heim.4", 
        server_era: "00g5fg7f12ww0", 
        session_id: "8ed8e41c4771ca4f-00000210"
      }],
    log:[
      {
        time: 1418585715,
        id: "00gd7wc0qgjcw",
        parent: "",
        sender: {
          id: "agent:8ed8e41c4771ca4f", 
          name: "Max", 
          server_id: "heim.4", 
          server_era: "00g5fg7f12ww0", 
          session_id: "8ed8e41c4771ca4f-00000210"
        }, 
        content: "hi!", 
        edited: null, 
        deleted: null
      },
      {
        time: 1418585515,
        id: "00gd7wc7m7z7k",
        parent: "00gd7wc0qgjcw",
        sender: {
          id: "agent:8a55576975ce6e47", 
          name: "Logan", 
          server_id: "heim.3", 
          server_era: "00g5femcgk0lc", 
          session_id: "61ea7b275e1248f5-00000236"
        }, 
        content: "j0!", 
        edited: null, 
        deleted: null
      }]
  }
}
```
<h4>send-event</h4>

For each message sent by a client, Heim will send a send-event packet to the other clients. The sending client will receive a [send-reply](#send), which has an identical format. Both these events are a single [message](#message) with a type field to indicate its context. 

```js
{
  type: "send-event",
  data: {
    time: 1418585715,
    id: "00gd6yy9hvksg",
    parent: ""
    sender: {
      id: "agent:4da8fa7375215589",
      name: "Ezzie",
      server_id: "heim.1", 
      server_era: "00g5fdwjzl91c", 
      session_id: "4da8fa7375215589-00000246"},
    content: "hello ezzie",
    edited: null,
    deleted: null
  }
}
```

<h4>nick-event</h4>

The server sends a nick-event to all clients in the same room as a user who changes their name. The sending client will receive a [nick-reply](#nick). 

| Data Field | Type | Description |
| ----: | :------- |:--------|
| to | string | New display name for user.  |
| from | string | Previous display name for user.  |
| id | string | See [user](#user). |
| server_id | string | See [user](#user). |
| server_era | string | See [user](#user). |
| session_id | string | See [user](#user). |
```js
{
  type: "nick-event",
  data: {
    id: "agent:61ea7b275e1248f5", 
    to: "Ezzie", 
    from: "Logan", 
    server_id: "heim.3", 
    server_era: "00g5femcgk0lc", 
    session_id: "373f7e9af9f00b71-00000236"
  }
}
```

<h4>join-event</h4>

A `join-event` is sent when a client joins a room. The data field contains the [user](#user) who has entered the room.

The client does not have to choose a name before joining a room, so the name field may be empty.

Sample:
```js
{
  type: "join-event",
  data: {
    id: "agent:61ea7b275e1248f5", 
    name: "Logan", 
    server_id: "heim.3", 
    server_era: "00g5femcgk0lc", 
    session_id: "373f7e9af9f00b71-00000236"
  }
}
```
<h4>part-event</h4>

A `part-event` is sent when a client leaves a room or times out. The data field contains the [user](#user) who has left the room.

Sample:
```js
{
  type: "part-event",
  data: {
    id: "agent:61ea7b275e1248f5", 
    name: "Logan", 
    server_id: "heim.3", 
    server_era: "00g5femcgk0lc", 
    session_id: "373f7e9af9f00b71-00000236"
  }
}
```