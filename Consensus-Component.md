**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The consensus component is responsible for managing one or more consensus pools and executing the consensus protocols to maintain them.  It also must receive consensus requests, manage the consensus pool memberships, and communicate round results out to peers.  As with all components, it is designed as a self-contained subsystem that can be embedded within a larger program, with the consensus executable using the standalone API to embed it within an executable that does nothing else.

# Requirements

The following is a breakdown of the requirements by functional area:

* **Consensus Pools**: The consensus component manages one or more separate consensus pools, each of which will require a separate consensus protocol engine and state.
    * **Configuration**: Consensus pools must be configured, including among other things how the membership is to be maintained.  For dynamically-configurable consensus pools, this will require additional communications channels, as well as consensus rounds to agree upon configuration changes.
    * **Authentication**: Consensus protocols are not resilient against spoofing; it is therefore necessary to ensure the authenticity of all counterparties in the consensus pool, and all consensus messages.
    * **Consensus Pool Membership**: Consensus pools must maintain their membership in some way, whether as a static list of parties, or a dynamic membership pool.  The consensus component must manage this, and in the case of dynamic membership pools, must manage the additional communications and consensus rounds required.
    * **Consensus Protocols**: Executing the actual consensus protocol and managing the communications involved is a core responsibility of this functional requirement.
* **Consensus Requests and Reporting**: The consensus component receives requests from peers, which it then attempts to commit through the proper consensus pool.
    * **Authorization**: The consensus component must make sure any party submitting a request is actually authorized to do so, and that the request has any additional authorizations required by the policy for the consensus pool.
    * **Policy Management**: The consensus component must be aware of the authorization policies for each consensus pool.  In the case of dynamically-configurable policies, these will require additional communications channels, as well as consensus rounds to agree upon configuration changes.
    * **Pending Request Maintenance**: The consensus component must maintain a list of pending requests it is trying to commit.  Note that this is not necessarily durable state, and may be lost if a component goes down, which has implications for the request submission protocol.
    * **Reporting**: Results from consensus rounds need to be reported back to subscribers.
    * **Consensus Seals**: Depending on the authorization policies, it may be necessary to collect cryptographic signatures from each consensus party for a given consensus round.  This introduces certain challenges, as cryptographic signatures (particularly post-quantum signatures) can be large.

## Deployment Scenarios

The consensus component is intended to operate in one of three types of deployments, each described in a separate subsection.

### Peer-Adjacent

In a peer-adjacent deployment, the consensus component operates in communication with one or more peer components.  If dynamic configuration is used, at least one peer will be designated as the point of contact for obtaining all configuration updates.  Network communication with peers in this way is assumed to be stable enough to use near-link channels.  The consensus component maintains its own communications with other consensus components, however.

This mode is intended to be the typical deployment scenario.

### Isolated

In an isolated deployment, the consensus component does not maintain any proximity to peer components, and generally will not communicate with any peers.  All communications will be with other consensus components using far-link channels only.

This mode is intended for standalone consensus nodes deployed for the sole intent of helping to harden the network.

# Communications

The consensus component has three primary communication needs:

1. Communications required to run the consensus protocols
1. Communications with peers and other parties submitting requests and receiving consensus results
1. Communications required to receive and possibly distribute larger objects (dynamic configuration changes, and consensus seals), including
    * Changes to the pool membership, or to configurations for reaching pool members
    * Changes to the authorization policy for pool requests
    * Changes to the general pool configuration
    * Cryptographic signatures and related structures (CMS message envelopes) for consensus round outcomes

The needs and implementation strategy for each of these is described in a separate subsection.

## Consensus Protocol

Communications for the consensus protocols themselves must function under the worst possible network conditions, and with severely constrained bandwidth.  Therefore, the following design decisions are considered essential:

* Far channels are the default mode of communication for the consensus protocol
* Protocol messages must be kept small, the default being under the MTU for a typical ethernet packet (1500 bytes).  Note that specific protocols impose an additional overhead: IPv6 has a 36-byte header, UDP adds an additional 4-byte header, and DTLSv1.3 can add on the order of 100 bytes.  Therefore, protocol message should generally be soft-limited to 1024 bytes, with a hard limit of 1024 + 256 = 1380 bytes.
* Due to the assumed unreliability of network channels, the XCIAP subprotocol (see [Streams API Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Streams-API-Design)) was designed to manage selection from among multiple possible ways of reaching a party.  This should generally be used.
* Due to the message size constraint, highly-dense encodings will be used, typically the ASN.1 Packed Encoding Rules (PER).  A usable Rust package does exist for generating encoding / decoding procedures.

### Future Considerations

The following are design and implementation goals slated for future development:

* **Epidemic Multicast Channels**: Epidemic protocols implement a reliable multicast protocol in the face of a very hostile network.  They can serve as an alternative to unicast channels for consensus protocols.
    * Multicast channels cannot establish session-level credentials; thus, anything using them for consensus protocols must make use of a subprotocol that establishes message-level authentication.
    * The streams API inherently supports multicast channels, and intelligent selection from among a mix of unicast and multicast channels.
* **Near Channels**: While near-link channels are generally considered not capable of operating in the conditions assumed for the consensus protocol, there are good reasons for supporting them in the longer term:
    * The Tor network is only capable of supporting TCP communications over SOCKS5; UDP is not supported.  Therefore, in order to run a consensus network within Tor, it is necessary to support near-link channels in this way.
    * In less-hostile networks, TCP-type channels may achieve better stability.  If near-link channels can be exposed through the far channel `Flows` interface, then the capabilities of the StreamSelector combinator together with XCIAP can automatically manage selection between a near-link and far-link channel depending on conditions.

## Peer Communications

Communications with peers are generally assumed to be localized, and over relatively stable network conditions.  This leads to a very different set of operating constraints and design considerations from those of communications with other consensus components:

* Peer communications may involve larger messages, which cannot be assumed to fit into the message size constraints imposed by the consensus protocol communications.  In the general case, these may include anything covered by large-object communications.
* Peer communications are assumed to operate under relatively stable network environments in fairly close proximity to the peers, so near-link channels are feasible.
* Near channels will be the default mode for peer communications initially.
* In the future, peer communications can also make use of an epidemic multicast channel, when those are implemented and supported.

## Large Objects

Several functional requirements imply the need to communicate large objects between consensus components:
Dynamic configuration modes, which may require sending arbitrary-sized configuration updates.

* Consensus seals will require at a minimum sending CMS or PCKS7 message envelopes bearing signatures for consensus round outcomes.  Even in detached signature form, with no attached certificates, these will press against or exceed the message size limits on individual far-link channel packets with post-quantum ciphers:
* Falcon-1024 has a signature size of 1280 bytes.
* CRYSTALS-Dilithium has a signature size of 4595 bytes.
* SPHINCS+ has a signature size of 41KiB.
* The stateful signature scheme XMSS would in theory be safe to use, and has signature sizes typically on the order of kilobytes for reasonable parameter sets.

This presents a design challenge, as communications between consensus components are assumed to take place in conditions too hostile for near-link channels, and far-link channels impose a tight message size limit.  If all nodes are operating in a peer-adjacent deployment, then large objects can be relayed by peers, as those are assumed to have a near-link communication with the consensus component.  However, if one or more consensus components is operating in an isolated deployment, then this case forces this difficulty to be addressed.

The following is the roadmap for supporting large object communications:
* In the near term, and for the initial release, large object communications will happen through adjacent peers.  Features requiring large object communications will be mutually-exclusive with an isolated deployment.
* The long-term solution will be to use an epidemic multicast protocol between consensus components to implement large object communications.
* The interim solution will be to simply use point-to-point near-link channels for large-object communications.  This will become an option for friendly network conditions once the epidemic multicast channels are implemented.

This implementation strategy is discussed more on the [Large Object Channels](https://github.com/constellation-system/constellation-system.github.io/wiki/Large%E2%80%90Object-Channels) page.

# Design

The design of the consensus component is shaped by the following goals:

* Satisfy all functional requirements and deployment scenarios
* Permit the consensus component to be customized to the greatest degree and embedded in another application
* Permit new consensus protocols to be implemented as easily as possible

## Packages

In order to achieve the goal of easy embedding into another application and implementation of new consensus protocols, the consensus component is split up into several packages:

* `consensus-common`: The traits and abstraction layer for implementing a consensus protocol.  It is intended to serve as the implementation target for new protocol engines.  This abstraction layer completely hides all details of communications; protocol implementations only need to worry about abstract "parties", implementing the state machine, and providing a codec for the protocol messages.
* `consensus`: The implementation of an embeddable consensus component.  This package also supports the "standalone" option, which will cause it to build a standalone executable.
* `pbft`: An implementation of the Castro-Liskov protocol, as a first consensus protocol and an example.

## Component

The `ConsensusComponent` type is the core object, which represents an embeddable consensus component.  Its external API is incredibly simple:

* It is created from a configuration object, which describes all aspects of the resulting consensus pools and desired operation.
* It is then started with the start function, which consumes it, producing a `ConsensusCleanup` object.  This will result is multiple threads being spawned.
* Calling the cleanup function on the `ConsensusCleanup` object will then block execution on the calling thread until the component has shut down, and all threads have been joined.

`ConsensusComponent` has a large number of type parameters, and a complex set of type constraints, with the goal of allowing maximum flexibility in exactly how it is instantiated.  In the standalone implementation, `CompoundFarChannel` and `ThreadedFlows`, together with their auxiliary types are used.

### Context

`ConsensusComponent` takes a "context" reference, which allows it to use some common data structures with a broader application.  The two shared data structures are an `NSNameCaches` instance, and a `FarChannelRegistry` instance.  In the standalone executable, these objects are created as part of the startup procedure, and then used exclusively by `ConsensusComponent`.  The following is the rationale for these two objects being in the context:

* `NSNameCaches` is specifically designed to allow a single set of name resolution caches to be shared across the entire program, avoiding redundant resolutions.
* `FarChannelRegistry` is designed to avoid redundant binding of sockets to the same addresses.  Unlike NSNameCaches, this would cause an unrecoverable error.

### Consensus Pools

`ConsensusComponent` is ultimately a collection of consensus pools that operate independent of one another, save use of the same context object.

_Open design issue_: The "ownership" of `FarChannelRegistry`, and its channels is still unresolved.  This leads to some important issues:

* If any channel is shared between consensus pools, or between one consensus pool and some external service, then there will need to be some sort of protocol-level multiplexing to figure out where to send incoming messages, and to wrap outgoing messages appropriately
    * This is an issue that will probably emerge to a greater degree when epidemic multicast channels are a thing
* One option would be to have each consensus pool have its own `FarChannelRegistry`
    * This defeats the whole purpose of `FarChannelRegistry`
* Probably the best option is to enforce a one-channel-one-use policy for now, and later add a multiplex/demultiplex configuration option

#### Configuration

Each consensus pool has a separate configuration specifying the following:

* Operating parameters for a `MulticastStream`
* How the set of parties is to be managed.
    * At present, the only option is to specify a static set of parties, with the following configurations for each party:
        * One or more channels, each of which specifies one or more endpoints at which the party may be reached
        * (Optional) retry configuration for sending messages to this party
    * A dynamic party configuration will ultimately specify how to obtain the following:
        * How to obtain the configuration information for parties:
            * Directly from one or more peers
            * Through a large object communication mechanism
    * The authorization policy for when the party configuration is allowed to change
    * Rules for automatically kicking / reinstating parties
* Authentication policies for consensus parties
* Authorization policies for submitting requests
* One or more near-link channels through which peers can connect

#### Runtime Components

Each consensus pool consists of the following:

* A protocol implementation providing the following
    * A core protocol state machine
    * A "message outbox" for managing message retransmissions
    * A `DatagramCodec` instance for encoding protocol messages
    * A inter-round state object
* A "sender" thread, which maintains the following:
    * A reference to the message outbox
    * A `MulticastStream`, having one `StreamSelector` for each party, which in turn chooses from among all the possible endpoints and channels for reaching each party
    * A `Condvar` for waiting for updates to the message outbox
* A "poll" thread- which does not busy-poll -for receiving incoming protocol messages, which maintains the following:
    * Possession of the protocol state-machine
    * Possession of the inter-round state object
    * A reference to the message outbox
    * The same `Condvar` used by the "sender" thread, used here to signal the sender thread for changes to the message outbox
    * A `PullStream`, representing the aggregated incoming streams from all parties.

#### Runtime Operation

The consensus pool operates as follows:
* The "sender" thread continuously loops, samples its message outbox, and uses its `MulticastStream` to send any messages
    * The message outbox is expected to maintain retransmission data, including `Retry` objects for all parties.  It is also expected to harvest information about incoming messages to determine which pending outgoing messages have been received or superseded.  Thus, it should know at all times what needs to be sent, and how frequently.
    * The sender thread samples this, collects all messages that need to be sent, and then generates an outgoing message using the `MulticastStream`'s `PushStreamSharedSingle` interface.
    * Batching isn't needed for ordinary terrestrial operations.  However, in very high latency operations, it might make sense to combine multiple consensus pools' requests into a batch.
    * The sender thread will learn from the message outbox the next time that a message will need to be sent.  It will wait on its Condvar until this time arrives.
* The "poll" thread continuously waits on incoming messages, doing the following when one arrives:
    * Pass the message to the message outbox, to figure out if any of its pending messages have been acknowledged or superseded.
    * Pass the message into the protocol state machine to update its state
    * Take the outgoing messages generated by the protocol state machine, and pass them into the message outbox to be added to the outgoing messages.
    * Signal the `CondVar` to wake up the sender thread.

Future enhancement: this could in theory be done by a single thread, provided the `PullStream` interface allowed for timeouts on the pull function, and also provided an upcall to signal the `CondVar` when new messages are available.

## Consensus Protocols

The `ConsensusComponent` API should utilize traits to allow for new consensus protocols to be implemented and easily installed in place of the initial PBFT implementation.  In general this needs to do four core things:

* **Protocol Messages**: The actual description of wire formats of the protocol messages (in something like ASN.1, with Packed Encoding Rules being the preferred format), Rust datatypes for them, and a `DatagramCodec` implementation.
* **Protocol State Machine**: The core protocol state machine implementation, which should operate on the Rust datatypes for the protocol messages.  The core functionality is to take a message as input, update internal state, and then return any new protocol messages that need to be sent out to other parties.
* **Message Outbox**: A structure capable of reasoning about the protocol, which will be used to reason about what messages need to be sent to what parties.  It needs to maintain Retry structures for each party, as well as a message state, capable of the following:
    * Identifying when an outgoing message requests supersedes an existing one.
    * Identifying when an incoming message from a party indicates that an outgoing message was received, or is superseded.
* **Inter-Round State**: This will track a number of things:
    * Current consensus pool members
    * Current leader, if applicable
    * Current pending requests, to be submitted for new rounds
    * Other protocol-specific state

Significant parts of the message outbox and inter-round state can be implemented in a generic fashion, leaving only the following needed for a protocol:

* Reasoning about the semantics of messages, for the message outbox
* A datatype for protocol-specific inter-round state
* A datatype for consensus round results, capable of the following:
* When the consensus pool members changed
* How to update protocol-specific inter-round state