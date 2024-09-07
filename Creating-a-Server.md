## Assumptions:

- LACC interacts via WebSockets, all communication with the api is done through them. HTTP communication will not be added because it lacks a full-duplex connection.
- The first frame sent by the sockets will be the authorization "handshake" where the client (Mod, Discord Bot, etc...) authorizes with the api by declaring a name, payload version, token and cluster key.
- The api will respond to the authorization `Handshake` with a `HandshakeResult`.
- If successfully connected, all following message frames should be a `ChatMessage`.
- Chat messages should be relayed by the api to all other connections upon successful receipt.

## Message Structures:

### Handshake (JSON String)
| PropertyName | Type      | Description                                              |
|--------------|-----------|----------------------------------------------------------|
| `name`       | `String`  | Declares the connecting client's "name" as an identifier |
| `token`      | `String`  | Declares the auth token                                  |
| `version`    | `Integer` | Declares the payload version                             |
| `clusterKey` | `String`  | Declares the cluster id of the connecting client.        |

### HandshakeResult (Plaintext String)
| Response       | Description                     |
|----------------|---------------------------------|
| "success"      | Connection OK                   |
| "fail_server"  | API outdated                    |
| "fail_client"  | Mod/Client outdated             |
| "bad_auth"     | Client supplied bad token       |

### ChatMessage (Json String)
| Property         | Type     | Description |
|------------------|----------|-------------------------------------------------|
| `sendMode`       | `Int`    | The mode in which the chat message was sent.    |
| `mapName`        | `String` | The name of the map where the message was sent. |
| `senderName`     | `String` | The name of the message sender.                 |
| `senderTribeId`  | `Int`    | The id of the sender's tribe.                   |
| `senderTribeName`| `String` | The name of the sender's tribe.                 |
| `senderId`       | `String` | The unique id of the sender.                    |
| `message`        | `String` | The content of the message.                     |
| `timeReceived`   | `Float`  | The time when the message was received.         |
| `isAdmin`        | `Boolean`| Indicates if the sender is an admin.            |
| `clusterKey`     | `String` | The key identifying the cluster.                |
| `platformPlayerName`     | `String` | The name provided by the platform       |
| `mapColour`      | `String` | The r,g,b,a value for map colour                |