# Overview

My personal game design sandbox that aims to provide casual/social game mechanics in a virtual world.

## Principles

* All technology used should either meets an open standard for be open source itself. This prevents vendor lock in and affords flexibility for adjusting and evolving.
* If/When this goes into any market, premium purchases will be (real world) advertisement free.
* Social enabled gaming is key to cafe. Any networked devices running cafe should allow users to easily connect to each other, regardless of an internet connection.

# Components

## Network Discovery

One of the key concepts with cafe is the ability for friends to be able to play multiplayer where ever they are. This means that cafe needs to employ a means to allow users to discover themselves. The way this is done can change from environment to environment.

### Internet Gaming

The only good way to control internet gaming is to have a AWS instance (or similar) that controls all of the traffic and game state.

### LAN Gaming

This is the environment that will initially be targeted. Assuming there is some kind of access point or LAN network available, players should be able to discover each other with UDP broadcast beacons.

### Tethered Gaming

This is the environment where players connect directly to each other without some central switch/router/AP to go through. Once tethered, this is very much like the LAN gaming.


