# Network Design

[[diagrams/cafe-netdesign.png]]

The above diagram is a high level overview of the networked architecture. Below is a brief break down each of the components along with their responsibilities, roles, and communication paths.

## Message Queue
The message queue is essentially where all communications occur between all servers and clients. Although the message queue will always be "closer" to the server, by design it remains an independent entity that both servers and clients connect to. In other words, all server instances and client instances will "connect" to the message queue's "listening" port for all further communications.

Another optional API that all cafe clients must observe from the message queue is the API that controls the transition from one message queue to another. This requirement ensures that the system can scale in the future. The way this works is that users will connect to a gateway message queue and then a server may instruct that client to reconnect to another message queue service somewhere else.

Since both cafe clients and cafe servers connect to the message queue as clients of the message queue, it is paramount that cafe client users do not connect to a message queue as a server. To prevent this behavior, authentication will be implemented between servers and message queues. Server's that can not authenticate themselves will be denied access to the message queue. Once a server is authentication and authorized to participate in the message queue, it may perform all the duties of a service and broadcast state updates to all joined users. In contrast, connecting as a client can be performed by anyone, but the only messages a client is allowed to produce will be direct communication to the message queue for a service to pickup (i.e. a client can only talk to a server instance, not other clients).

## Server Controller
The primary purpose of the server controller is to facilitate the serialization of responses and parsing of client requests. In general, all client requests are parsed and sent to the Server Model for handling. The server will also broadcast critical state information to all relevant users based on signals thrown or a periodic updater.

In addition to the processing of requests, responses, and broadcasts, the server controller is also responsible for arbitrating administrator controls. **Administration controls** allow an administrator to query or inject arbitrary updates to the Server Model.

## Server Model
The Server Model holds the critical state of all objects in the scene graph as well as the recent history of all relevant state changes. The server model also serves as the authoritative physics engine of the game state. Generally, the design is that when a client action requests comes in, the server performs the request and eventually responds with the update. While the server model was processing the request, the client has gone on to make other requests asynchronously. Several considerations are made to synchronize all of the interactions between the clients:

* When clients perform actions on other clients, the action is performed based on the state of the scene graph at the time of the incoming action minus the client's latency.
* When clients stop moving, within a given threshold, their position is updated to the server position. Note: This assumes that the client collisions are a close match to the server collisions.

## Admin Viewer / Client Viewer
All viewers in Godot are the result of the state of viewports and camera settings from the scene graph. Although more advanced setups can be designed in at a later date, it is assumed that there is only one viewport per cafe process.

# Network Protocols

## Network Discovery

One of the key concepts with cafe is the ability for friends to be able to play multiplayer where ever they are. This means that cafe needs to employ a means to allow users to discover themselves. The way this is done can change from environment to environment.

### Internet Gaming

The only good way to control internet gaming is to have a centralized service (like an AWS service) that controls all of the traffic and game state. Discovery will be made by using a well known ReST endpoint. 

### Local Service Discovery

This is the environment that will initially be targeted. The basic premise is to start a server and beacon an advertisement out to any connected networks on a known UDP port. Each beacon will be signed with a sort of HMAC-SHA256. The user can optionally set a white list to only accept authenticated client messages. 

### Tethered Gaming

Without a local network to connect to, some users may be required to setup their own ad-hoc networks. Once an adhoc network has been setup, all of the same behaviors found in "Local Service Discovery" should apply. A future version of this should assist the user with setting up the tethering as much as policy will allow.

### Discovery packet

```
string - [length (u32)][data]

entry_count (u32) - Number of service entries
  
entry-N - [string] - URI that indicates a service to connect to
* udp://<ip>:<port>
* tcp://<ip>:<port>
* https://<ip>[:<port>]

payload - <entry_count>[entry-N]

packet - <payload><HMAC(key, payload)>
```

## Network (internal) RPC
  
TODO: Design a solid RPC protocol.

## Network (Godot-ish) RPC

TODO: Document the Godot RPC mechanism here.