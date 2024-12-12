**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The peer component is responsible for maintaining the state of one or more shared databases, whose consistency is in turn guaranteed by one or more consensus pools.  Whereas the consensus component is primarily concerned with establishing a consistent ordering of batches of requests, the peers interpret these requests and dispatch them to one or more services that are in turn responsible for executing the transactions.  As with all components, the peer component is designed to be embeddable into a larger application, and uses the standalone API to be able to operate as an independent executable.

# Requirements

This section analyzes the requirements of the peer component.

## Functional Requirements

The following is a breakdown of the requirements by functional area:

* **State/Computation Management**: Peers are responsible for maintaining the shared state and/or computation that is consistent across all peers.  Note that the definition of "consistent" will likely broaden over time to include the possibility of more relaxed consistency models.  Peers act as a point of contact for clients to query the shared state and to dispatch operations that change it.