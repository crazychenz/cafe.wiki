# Use Cases

## Service Channel Registration

**Description:** When a service starts, it is responsible for registering itself with the MsgQ. The service registers with a given alias so that subsequent clients can discover it by name (or alias).

**Main Scenario:**

1. Service requests service registration from MsgQ
2. MsgQ creates channel and auto-subscribes Service.
3. MsgQ sends registration response to Service.
4. Service acknowledges the registration response.

**Alternate Scenarios:**

Channel Alias Requested (Step 2):

1. MsgQ adds a mapping between the channel object and the alias.

   *Return to Step 3*

## Client Lobby Broadcast Channel

**Description:** When clients first start, there is no private channel to communicate over. Instead, the client communicates directly with the MsgQ. Clients are assumed to already know what the name of the service is that they want to connect to. Requesting a subscription to a service (lobby) public channel should result in the MsgQ looking up a pre-registered serviced channel ID and returning that channel ID to the client.

**Preconditions:** Client provides a known service alias.

**Main Scenario:**

1. Client requests to connect to an existing serviced lobby channel.

2. MsgQ looks up the serviced lobby channel object with the alias.

3. MsgQ sends the serviced lobby channel ID to the Client.

   *End Of Use Case*

## Client Create Public Service Channel Request

**Description:** When a client of a service wants to create a new game instance, it must request that the service generate the game and associated public channel on its behalf. Note: Once the public service channel (for the game instance) is created, it is typical for the client to perform *Client Create Private Service Channel Request* to interact with the Service's new game instance.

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

**Description:** Once a client has subscribed to a public service channel, to interact with the service, it must have a private channel to talk to the service. The client will request the creation of a private channel that is serviced by the same service as the public service channel. 

**Preconditions:** Client must have a private service channel (aka lobby) connection to the the desired game type. (*Client Command Channel Request*)

**Main Scenario:**

1. Client requests creation of a game instance on a service (lobby) command channel.
2. *Service Channel Registration*
3. Service responds to client with new game instance channel ID on (lobby) command channel.
4. Client requests a command channel 

# MsgQ Interfaces

## msgq_bcast_creation_request

SERVICE ONLY. Used to create a channel in the MsgQ. Caller is automatically subscribed.

| Property   | Type   | Description                               |
| ---------- | ------ | ----------------------------------------- |
| type       | String | Always "msgq_registration_request"        |
| object_id  | int    | ID of object requesting the registration. |
| request_id | int    | ID of the request for object association. |



## msgq_bcast_creation_response

SERVICE ONLY. Response sent by MsgQ with the new channel ID.

| Property   | Type   | Description                                                  |
| ---------- | ------ | ------------------------------------------------------------ |
| type       | String | Always "msgq_registration_response"                          |
| channel_id | int    | Registered channel ID                                        |
| object_id  | int    | Object ID of object requesting the registration.             |
| request_id | int    | ID used to coordinate multiple req/resp interactions at once.<br />Also used to specify object IDs when the object_id is a proxy object. |



## msgq_ucast_creation_request

SERVICE ONLY. Used to create a channel in the MsgQ. Caller is automatically subscribed.

| Property   | Type   | Description                               |
| ---------- | ------ | ----------------------------------------- |
| type       | String | Always "msgq_registration_request"        |
| object_id  | int    | ID of object requesting the registration. |
| request_id | int    | ID of the request for object association. |



## msgq_ucast_creation_response

SERVICE ONLY. Response sent by MsgQ with the new channel ID.

| Property   | Type   | Description                                                  |
| ---------- | ------ | ------------------------------------------------------------ |
| type       | String | Always "msgq_registration_response"                          |
| channel_id | int    | Registered channel ID                                        |
| object_id  | int    | Object ID of object requesting the registration.             |
| request_id | int    | ID used to coordinate multiple req/resp interactions at once.<br />Also used to specify object IDs when the object_id is a proxy object. |



## msgq_channel_subscription_notify

SERVICE_ONLY. Notification send by MsgQ when a client subscribes to a group channel.

| Property   | Type   | Description                               |
| ---------- | ------ | ----------------------------------------- |
| type       | String | Always "msgq_channel_subscription_notify" |
| ucast_id   | int    | Subscribed private channel ID             |
| object_id  | int    |                                           |
| request_id | int    |                                           |



## msgq_channel_registration_request

SERVICE ONLY. **Used by a service** to map a channel ID to a alias.

| Property      | Type   | Description                                                  |
| ------------- | ------ | ------------------------------------------------------------ |
| type          | String | Always "msgq_registration_response"                          |
| channel_id    | int    | Registered channel ID                                        |
| channel_alias | String | Alias to map channel_id too.                                 |
| object_id     | int    | Object ID of object requesting the registration.             |
| request_id    | int    | ID used to coordinate multiple req/resp interactions at once.<br />Also used to specify object IDs when the object_id is a proxy object. |



## msgq_channel_registration_response

SERVICE_ONLY. (Echo) Response from MsgQ that channel is registered.

| Property      | Type   | Description                                                  |
| ------------- | ------ | ------------------------------------------------------------ |
| type          | String | Always "msgq_registration_response"                          |
| channel_id    | int    | Registered channel ID                                        |
| channel_alias | String | Alias to map channel_id too.                                 |
| object_id     | int    | Object ID of object requesting the registration.             |
| request_id    | int    | ID used to coordinate multiple req/resp interactions at once.<br />Also used to specify object IDs when the object_id is a proxy object. |



## msgq_channel_alias_subscription_request

CLIENT ONLY. **Used by clients** to request a subscription to an existing group channel **by alias**. 

| Property      | Type   | Description                                   |
| ------------- | ------ | --------------------------------------------- |
| type          | String | Always "msgq_registration_request"            |
| channel_alias | int    | Group channel ID of channel to subscribe too. |
| object_id     | int    | ID of object requesting the registration.     |
| request_id    | int    | ID of the request for object association.     |



## msgq_channel_alias_subscription_response

CLIENT ONLY. Response from MsgQ that client is subscribed. Client is expected to acknowledge receipt.

| Property   | Type   | Description                                       |
| ---------- | ------ | ------------------------------------------------- |
| type       | String | Always "msgq_registration_request"                |
| bcast_id   | int    | Group channel ID of channel to subscribe too.     |
| ucast_id   | int    | New private channel for interacting with service. |
| object_id  | int    | ID of object requesting the registration.         |
| request_id | int    | ID of the request for object association.         |



## msgq_channel_id_subscription_request

CLIENT ONLY. Used by clients to request a subscription to an existing group channel **by group channel ID**. 

| Property   | Type   | Description                                   |
| ---------- | ------ | --------------------------------------------- |
| type       | String | Always "msgq_registration_request"            |
| bcast_id   | int    | Group channel ID of channel to subscribe too. |
| object_id  | int    | ID of object requesting the registration.     |
| request_id | int    | ID of the request for object association.     |



## msgq_channel_id_subscription_response

CLIENT ONLY. (Echo) Response from MsgQ that client is subscribed. Client is expected to acknowledge receipt.

| Property   | Type   | Description                                       |
| ---------- | ------ | ------------------------------------------------- |
| type       | String | Always "msgq_registration_request"                |
| bcast_id   | int    | Group channel ID of channel subscribed too.       |
| ucast_id   | int    | New private channel for interacting with service. |
| object_id  | int    | ID of object requesting the registration.         |
| request_id | int    | ID of the request for object association.         |



## msgq_subscription_acknowledgement

Used by services and clients to acknowledge their receipt of the subscription from the MsgQ

| Property   | Type   | Description                                    |
| ---------- | ------ | ---------------------------------------------- |
| type       | String | Always "msgq_registration_acknowledgement"     |
| channel_id | int    | ID of channel being acknowledged               |
| object_id  | int    | ID of object that has performed acknowledgment |
| request_id | int    |                                                |



# Service Interfaces

## session_create_request

Used by clients to create a new game session. The provided group channel ID is used to infer the Service end point and associate the same service with the new group channel ID and private channel ID. The service associated with bcast_id and the caller is automatically subscribed to new channels. 

Note: The caller must already be subscribed to bcast_id. Caller contact information is infered from the incoming private channel client list (index 0).

| Property | Type   | Description                                                  |
| -------- | ------ | ------------------------------------------------------------ |
| type     | String | Always "channel_subscription_request"                        |
| bcast_id | int    | Group (lobby) channel ID used to generate a new bcast_id and ucast_id. |

## session_create_response

Response from service. Includes a new group channel ID and private channel ID for interacting with the Service.

| Property | Type   | Description                                                  |
| -------- | ------ | ------------------------------------------------------------ |
| type     | String | Always "channel_subscription_response"                       |
| bcast_id | int    | The new group channel ID associated with new private channel. |
| ucast_id | int    | The new private channel ID associated with the group channel ID. |



## 