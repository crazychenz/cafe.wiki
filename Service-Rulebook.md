Things to consider when developing a new service:

## Randomness
Any randomness needs to be able to be rendered deterministic for testing, debugging, and customer trouble reporting.

* All services must manage their own PRNG. This can be done with the RandomNumberGenerator object in Godot (which uses PCG32 for non-godot services). 
* All services must be able to report their initial seed. This is used for repeat-ability with trouble reporting.

## Protocols

* All services must provide a unique object_id used by the local-msgq for routing.

* All services must honor msgq_unicast_registration_notification and msgq_registration_response messages and behaviors.

* All services must provide the standard echo_request, echo_response message types and behavior.

* All services must provide a 'service_ready' signal at its top level node. This allows test clients to immediately determine when the service has completed its initial negotiation with the msgq registration process.