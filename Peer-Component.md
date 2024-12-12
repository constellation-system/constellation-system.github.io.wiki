**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

**_This page describes design goals, concepts, and considerations for a component that does not yet exist._**

The peer component is responsible for maintaining the state of one or more shared databases, whose consistency is in turn guaranteed by one or more consensus pools.  Whereas the consensus component is primarily concerned with establishing a consistent ordering of batches of requests, the peers interpret these requests and dispatch them to one or more services that are in turn responsible for executing the transactions.  As with all components, the peer component is designed to be embeddable into a larger application, and uses the standalone API to be able to operate as an independent executable.

# Requirements

This section analyzes the requirements of the peer component.

## Functional Requirements

The following is a breakdown of the requirements by functional area:

* **State/Computation Management**: Peers are responsible for maintaining the shared state and/or computation that is consistent across all peers.  Note that the definition of "consistent" will likely broaden over time to include the possibility of more relaxed consistency models.  Peers act as a point of contact for clients to query the shared state and to dispatch operations that change it.
    * **Authorization**: Peers are responsible for enforcing authorization policies on all pending requests.
    * **Consensus Requests and Results**: Peers are responsible for dispatching requests to the consensus pool whenever necessary, and translating the results into transaction processing requests to the appropriate processors.
    * **Consensus Round Processing**: Consensus rounds are in general batches of hashes.  Peers are responsible for translating that into an order of operations for individual requests.
    * **Transaction Processing**: Once the order of pending operations has been decided, peers are responsible for dispatching transaction processing requests to the appropriate processor, and for responding to the results.  In particular, results must be reported back to clients.  Additionally, processors themselves may dispatch derived requests that generate additional consensus rounds.
* **Distributed Access Control**: In addition to the assent-based authorization of stateful operations, peers are also responsible for managing the distributed access control regime.  For more details, refer to the [Authentication/Authorization API Design](https://aplwiki.jhuapl.edu/confluence/pages/viewpage.action?pageId=842678189) page.
    * **Custody Capabilities**: Peers are responsible for executing challenge protocols and other mechanisms for enforcing custody capabilities.  See [Authentication/Authorization API Design](https://aplwiki.jhuapl.edu/confluence/pages/viewpage.action?pageId=842678189) for details.
    * **Consensus Seals**: Depending on the security configuration, peers are also responsible for maintaining the evidence that consensus rounds were properly authorized by the consensus pool (consensus seals).

# Communications

The peer component has four primary communications needs:

1. Communications between peers
    * Distribution of transaction requests, consensus results, and state objects.
        * This largely consists of distribution of large objects and state updates, though this can proceed slowly, and does not need to uphold any synchronization guarantees
1. Communications with consensus components
    * Dispatching consensus requests in the form of hashes.  This may also take the form of batches of hashes.  Hashes theoretically need only be sent to a single consensus party.
    * Receiving consensus batch notifications, consisting of sets of hashes.
    * Receiving consensus seals.  These notably do not fit into a single far-link channel packet.
    * In dynamic consensus pools, providing large objects (consensus pool configuration changes) to consensus parties.
1. Communications with clients
    * Receiving transaction requests.  These will be potentially arbitrary-sized requests.
    * Reporting request notifications and full results.
1. Communications with services
    * Sending transaction requests.
    * Receiving notifications and results.

## Peer-to-Peer Communications

Peers in general maintain the entirety or some subset of a globally-consistent shared data and/or computational structure.  Peers themselves are not responsible for the consistency of these structures; that is the responsibility of the consensus pool(s).  Peers are, however, responsible for making the content of these resources available.  Whereas the communications of consensus components are designed to focus entirely on ordering operations and therefore are carefully crafted so that messages fit into a single UDP MTU, peer communications are focused on moving around large bodies of data.

### Convergent Datastore

In general, any shared data structure can be converted into a read-only convergent data structure by attaching versioning tags to each element.  This significantly increases the total size of the shared structure if done naively; however, with care it is possible to only change version tags when necessary.  This mirrors an implementation method used by databases (as is common with distributed data structures).  Additionally, the data store can periodically be compacted to avoid unbounded growth of the total data volume (another method used by databases).

Convergent datastore are notably easier to manage in a distributed setting:
* They do not suffer from cache coherence issues, staleness, and a host of other problems
* Epidemic protocols are able to effectively synchronize them among agents in a manner that is both time- and traffic-efficient

## Consensus Components

Communications with consensus components subdivide into five categories:
* Sending consensus requests
* Receiving consensus results
* Providing proof of authorization for a transaction request
* Obtaining proof of consensus
* Providing configuration updates

### Consensus Seals

A consensus seal is a structure consisting of a round ID, a hash of the batch that won the round, and a collection of detached signatures from enough consensus parties sufficient to form a quorum (exact number depends on the consensus protocol and pool configuration).  Each consensus party in a pool should generate a signature for each round, if consensus seals are needed.  Given the constraints on consensus parties' communications, it is necessary to send only the signature, as the smallest post-quantum signature scheme offering 256-bit equivalent security is 1280 bytes in size.  As this barely fits in a UDP MTU, it will be necessary to send them one-at-a-time.

This method can be achieved over far channels, though it introduces greater overhead and potentially slows the rate of consensus round completion:
* In most protocols, this can be implemented as an additional "phase" beyond the complete phase, which will have the effect of distributing signatures to each other consensus party, meaning that a quorum's worth of signatures can be retrieved from any consensus party.
* In some protocols, it may be possible to weave this directly into the protocol without adding another phase.
Communication of signatures back to peers can be implemented as a set of independent message with a group acknowledgement.
* If large object communications are available, that mechanism also provides an implementation option for consensus seals.

### Request Authorization

Request authorization is essentially a dual to the consensus seal feature, where some number of signatures by peers are required for some or all consensus requests prior to permitting them to be submitted to the pool.  This is somewhat simpler to implement, since a signature can be communicated inline with a particular request hash.  However, if multiple signatures are required to authorize the transaction, the mechanism is more complicated.  Still, this can be implemented over far channels:

* At the low level, a method of sending independent signatures, each in their own packet, together with a request mechanism should be sufficient.
* Some variation on this protocol will be necessary to implement CHAP-type protocols in the logical policy language framework anyway.
* For any scheme involving a quorum of peers, this will potentially require a very large number of signatures.
Large object communications can be used to implement this requirement, if available.

### Configuration Updates

Configuration updates are an example of a kind of transaction where the consensus parties cannot decide solely on hashes, as the configuration changes go into effect for the next round after the pool ratifies the changes.  Thus, the no party must vote to commit a configuration change unless they possess the entire change, and have determined that it is valid and authorized.  As configuration changes are potentially large, they will almost certainly not fit into a UDP MTU.  This category of communications requires a large object communication mechanism to be implemented.  However, it is also not required for static pools.

## Clients and Services

Both clients and processors can communicate with peers using near-links.  Processors in particular are assumed to be local, and therefore should use near-links, likely over Unix sockets if possible.  Clients potentially have a rationale for using far-link communications, as they may be isolated from the network.  This presents a challenge, in that client-to-peer communications necessitate large object communications, but may also need to happen over a hostile network environment.  For this mode of operation, a resilient large-object communication mechanism will be necessary.
