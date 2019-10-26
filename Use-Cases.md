# Use Cases

## Service Channel Registration

**Main Scenario:**

1. Service requests service registration from MsgQ
2. MsgQ creates channel and auto-subscribes Service.
3. MsgQ sends registration response to Service.
4. Service acknowledges the registration response.

**Alternate Scenarios:**

Channel Alias Requested (Step 2):

1. MsgQ adds a mapping between the channel object and the alias.

   *Return to Step 3*

## Client Lobby Broadcast Channel Request

**Preconditions:** Client provides a known service alias.

**Main Scenario:**

1. Client requests to connect to an existing serviced lobby channel.

2. MsgQ looks up the serviced lobby channel object with the alias.

3. MsgQ sends the serviced lobby channel ID to the Client.

   *End Of Use Case*

## Client Create Public Service Channel Request

**Preconditions:** Client must have a known lobby/instance channel ID. (*Client Channel Request*)

**Main Scenario:**

1. Client requests to connect to an service with a private command channel.

2. MsgQ looks up Service endpoint with provided lobby channel ID.

3. MsgQ creates channel and auto-subscribes Service endpoint from associated lobby channel.

4. MsgQ notifies service of the new channel subscription and associated lobby channel.

5. Service acknowledges the new channel subscription.

6. MsgQ sends the new command channel ID and associated lobby channel ID to Client.

   *End Of Use Case*

## Client Create Private Service Channel Request

**Preconditions:** Client must have a private service channel (aka lobby) connection to the the desired game type. (*Client Command Channel Request*)

**Main Scenario:**

1. Client requests creation of a game instance on a service (lobby) command channel.
2. *Service Channel Registration*
3. Service responds to client with new game instance channel ID on (lobby) command channel.
4. Client requests a command channel 

