# Network Design

![](https://github.com/crazychenz/cafe.wiki/diagrams/cafe-netdesign.png)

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