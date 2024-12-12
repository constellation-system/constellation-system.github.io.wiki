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
* **Distributed Access Control**: In addition to the assent-based authorization of stateful operations, peers are also responsible for managing the distributed access control regime.  For more details, refer to the [Authentication/Authorization API Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Authentication-Authorization-Design) page.
    * **Custody Capabilities**: Peers are responsible for executing challenge protocols and other mechanisms for enforcing custody capabilities.  See [Authentication/Authorization API Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Authentication-Authorization-Design) for details.
    * **Consensus Seals**: Depending on the security configuration, peers are also responsible for maintaining the evidence that consensus rounds were properly authorized by the consensus pool (consensus seals).

# Communications

The peer component has four primary communications needs:

1. Communications between peers
    * Distribution of transaction requests, consensus results, and state objects.
        * This largely consists of [distribution of large objects](https://github.com/constellation-system/constellation-system.github.io/wiki/Large%E2%80%90Object-Channels) and state updates, though this can proceed slowly, and does not need to uphold any synchronization guarantees
1. Communications with consensus components
    * Dispatching consensus requests in the form of hashes.  This may also take the form of batches of hashes.  Hashes theoretically need only be sent to a single consensus party.
    * Receiving consensus batch notifications, consisting of sets of hashes.
    * Receiving consensus seals.  These notably do not fit into a single far channel packet.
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

## Communications with Consensus Components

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

## Communications with Clients and Services

Both clients and processors can communicate with peers using near-links.  Processors in particular are assumed to be local, and therefore should use near-links, likely over Unix sockets if possible.  Clients potentially have a rationale for using far-link communications, as they may be isolated from the network.  This presents a challenge, in that client-to-peer communications necessitate large object communications, but may also need to happen over a hostile network environment.  For this mode of operation, a resilient large-object communication mechanism will be necessary.

# Requests

The following is an analysis of requests as they progress through the system:
1. **Receipt/Generation**: Requests are either received from a client, or generated by a service
    * Requests generated by a processor will be duplicated by every other peer running that processor.  Therefore, it is necessary to ensure to have a reliable de-duplication mechanism.
        * This can be achieved through the notion of "derived requests" which have a "parent" hash.
        * This means that every service will generate the same hash, but the same request with a different parent will generate a different hash.
    * This functionality is also useful for clients.
1. **Pre-Commit Authorization**: Requests are authorized for submission to the consensus pool.  This will largely be a function of the logical policy engine.
    * Hyperledger fabric places this burden entirely on the client: requests must be "endorsed" by the requisite parties prior to submission.  This is not a terrible design choice in itself, but it is still desirable to allow peers to enforce additional policy requirements.
    * This is necessary to protect the consensus pool from being flooded with bogus requests; however, it is not sufficient in itself to ensure that the request is authorized, as transactions that happen between submission and commission can change the policy.
1. **Submission**: The request's hash is submitted (possibly along with evidence of authorization) to the consensus pool.
1. **Consensus Result**: A consensus round result comes back having the request's hash.  Depending on configuration, this may have additional complications.
    * Most obviously, the peer must look up the hashes to retrieve the requests.
        * If the peer does not possess the request, it must obtain its contents from another peer.
    * In general, consensus round results are batches of hashes, which don't imply any specific order on their own.
        * Some mechanism must exist for ordering the batches within a hash, in a way that is consistent across all peers.
1. **Post-Commit Authorization**: The request, having been assigned an order of operations, is subject to any additional authorization necessary.
1. **Execution**: The peer dispatches the request transaction to the appropriate service, where it is executed.
    * Transactions can potentially fail during execution, and for no fault of the submitter.  If they fail, they should have no visible effect on the system.
         * This is not an error condition; it is part of how transactions work.
    * Notably, it is not always possible to determine static read/write sets ahead of time.  This potentially introduces a need for dynamic authorization.
    * In general, transactions should be able to specify "hard" and "soft" read/write sets, which specify what elements of state the transaction is allowed to access.
        * A "hard" read/write set will fail the transaction if it attempts to access any element outside of the set.  This allows prior authorization and conflict detection, at the cost of inflexibility.
            * Any "query" type request (which does not require a consensus round) should have a hard write set that is empty.
        * A "soft" read/write set will not fail the transaction if it attempts to access any element outside the set; however, doing so may degrade performance or require additional authorization.
            * Soft read/write sets are an optimization
1. **Reporting**: The request notification and result are communicated to any waiting clients.

# State Management

Peers act as "brokers" for managing the state of a shared data/computational structure; however, they do not directly execute the transactions.  The services manage direct updates to the state, and ultimately determine the format of the transaction invocations.  However, the peers nonetheless need to know something about the nature of the state being maintained and the transactions being performed:

* **Access Control**: Perhaps most importantly, peers are responsible for managing access controls- including resource utilization (i.e. DoS prevention).  This means they need to be able to discern enough about a request to decide how to apply current access-control policies.
* **Consistency**: Even in the initial implementation, not every transaction request will require a consensus round.  In future versions, peers may have to decide what sort of consistency guarantees to uphold.
    * Even in the initial version, there are three different "modes" that can happen, depending on the read/write sets for the transactions
        * _Empty hard write-set_: This represents a guaranteed "read-only" request.  It can be dispatched directly from the current state, with no need to generate a consensus round.
        * _Empty soft write-set_: This represents a possible "read-only" request.  It can be dispatched from the current state in "read-only" mode, failing and falling back to generating a consensus round only if it does end up doing a write.
        * _Non-empty write set_: This directly generates a consensus round.
    * It may also be worth having a flag for the empty soft write-set that indicates whether or not to generate a consensus round eagerly.
    * In the future, we may support more relaxed consistency modes.
* **Validation**: Some degree of preemptive checking that the operation can be done at all (e.g. parameter types are correct, access type is correct, element exists)
* **Conflict Elision** (Future): In future development, peers may be able to elide conflicts utilizing greater knowledge of the data structure.
    * In future development, it may be possible to do speculative writes that attempt to avoid generating a consensus round altogether, only doing so as a fallback mechanism in the event of a conflict.
    * There is also a _considerable_ body of work on optimistic replication, operational transformation, etc that can be drawn upon for the purposes of conflict elision.
* **Retroactive Visibility**: It may make sense to support some degree of retroactivity, meaning that specific versions of state elements are accessible, as opposed to just the present version.  A naive implementation of this is prohibitively expensive, however, so it is necessary to specify the degree of retroactivity for data elements that desire it.

## Interfaces

For initial implementation, it will be sufficient to design a trait based on the specific tasks that the peer will need to perform for a request at different points:

* **Pre-Commit Authorization/Validation**: Check whether the requestor has the capability to do the request (authorization), and whether the request is valid at all (validation).  This should be based on the current policy and data schema (which are assumed to change infrequently).  If either check fails, the linearization point of the failure is considered to be when the request was received.
When this is called, it is not necessarily known for sure what exact state the transaction will be executed against.
    * If the request is sent to multiple peers, then it is possible that some peer may accept the request, but another may reject it in this manner.  In such a case, any single acceptance overrides all rejections.  This is because the request will continue on to execution and possible submission to the consensus pool.
    * These authorization/validation functions are meant to be "coarse-grained" approximations of real authorization/validation, to filter out transactions that will never make it.  Execution will also do exact authorization and validation.
* **Read-Only Execution**: Attempt to execute the transaction in "read-only" mode.
    * This can have the following outcomes:
         * _Success_: the transaction succeeded and possibly generated a result.
         * _Fail_: the transaction failed, and possibly generated an error value.  This can include both "system" failures, as well as user-defined error types.
         * _Needs Write_: the transaction tried to perform a write.
* **Hash**: Generate a cryptographic hash for the transaction.  This is more nuanced that it might initially seem.
    * Transactions should come in two flavors: original and derived
         * Original transactions having the exact same parameters should have some additional metadata necessary to cause them to generate unique hashes.
             * This is to ensure that two clients that want to do the same thing (e.g. "bump a counter and get a unique ID) both end up getting their transactions through.
         * Derived transactions having the exact same parameters, and which are derived from the same transaction should generate identical hashes.
             * This is to ensure that if processors connected to multiple peers generate the same transaction, that only one of them will get accepted by the consensus pool.
         * This can probably be implemented with a "derived" field, that gets filled in with something like the hash of a local random number stream together with a client unique identifier of some kind.
* **Post-Commit Authorization/Validation**: Check whether the requestor has the capability to do the request, and whether the request is valid when an exact state version is known.
    * This is done when it is known that a request is definitely going to be executed on a specific state version.
    * As with pre-commit, this is meant to be a coarse-grained approximation, and may give a green light to transactions that will in fact fail.
* **Execution**: Execute the transaction in full write mode.