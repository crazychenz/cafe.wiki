# Network Protocols

## Network Discovery

One of the key concepts with cafe is the ability for friends to be able to play multiplayer where ever they are. This means that cafe needs to employ a means to allow users to discover themselves. The way this is done can change from environment to environment.

### Internet Gaming

The only good way to control internet gaming is to have a AWS instance (or similar) that controls all of the traffic and game state. Relative to the other mechanisms, the security of this should be more straight forward. We're hosting from a modestly secure service that is centralized and therefore protect-able by TLS and certificate authentication if required.

The general protocol here is that when users want to join a session, they'll simply connect to a central (AWS) instance and request available sessions. They can then join and interact with that service.

### LAN Gaming

This is the environment that will initially be targeted. Assuming there is some kind of access point or LAN network available, players should be able to discover each other with UDP broadcast beacons.

Because there won't be a known centralized service in a LAN, we'll have to develop our own discovery service. Discovery will basically be:

1. The server is created and beacons its availability on a regular basis from a known port.
2. A client will bind to the known port and listen for packets that contain a known 'cafe' signature/uuid and some other relevant service metadata.
3. Once the client sees the cafe signature, they can connect to the service with the provided meta data.

Network discovery without a centralized authentication service may put your device/application at risk if you don't use appropriate authentication. For those who know what they are doing, no authentication should be allowed (with lots of warnings.) Otherwise, pre-shared keys are really the only way forward. Something like certificates could be used, but passwords protected by TLS should suffice.

### Tethered Gaming

This is the environment where players connect directly to each other without some central switch/router/AP to go through. Once tethered, this is very much like the LAN gaming.

Because there is no centralized network to broadcast on in this situation, the users will have to setup their own tethered network first, and then they may follow the same procedure as before. A more polished version of this should assist the user with setting up the tethering as much as policy will allow.

## Network (internal) RPC

TODO: Design a solid RPC protocol.

## Network (Godot-ish) RPC

TODO: Document the Godot RPC mechanism here.