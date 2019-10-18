Things to consider when developing a new service:

* Any randomness needs to be able to be rendered deterministic. Therefore, all services must manage their own PRNG. This can be done with the RandomNumberGenerator object in Godot (which uses PCG32 for non-godot services).

* All services must provide the standard echo_request, echo_response message types and behavior.

