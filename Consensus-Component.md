**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The consensus component is responsible for managing one or more consensus pools and executing the consensus protocols to maintain them.  It also must receive consensus requests, manage the consensus pool memberships, and communicate round results out to peers.  As with all components, it is designed as a self-contained subsystem that can be embedded within a larger program, with the consensus executable using the standalone API to embed it within an executable that does nothing else.

# Requirements

The following is a breakdown of the requirements by functional area:

* Consensus Pools: The consensus component manages one or more separate consensus pools, each of which will require a separate consensus protocol engine and state.
    * Configuration: Consensus pools must be configured, including among other things how the membership is to be maintained.  For dynamically-configurable consensus pools, this will require additional communications channels, as well as consensus rounds to agree upon configuration changes.
    * Authentication: Consensus protocols are not resilient against spoofing; it is therefore necessary to ensure the authenticity of all counterparties in the consensus pool, and all consensus messages.
    * Consensus Pool Membership: Consensus pools must maintain their membership in some way, whether as a static list of parties, or a dynamic membership pool.  The consensus component must manage this, and in the case of dynamic membership pools, must manage the additional communications and consensus rounds required.
    * Consensus Protocols: Executing the actual consensus protocol and managing the communications involved is a core responsibility of this functional requirement.
* Consensus Requests and Reporting: The consensus component receives requests from peers, which it then attempts to commit through the proper consensus pool.
    * Authorization: The consensus component must make sure any party submitting a request is actually authorized to do so, and that the request has any additional authorizations required by the policy for the consensus pool.
    * Policy Management: The consensus component must be aware of the authorization policies for each consensus pool.  In the case of dynamically-configurable policies, these will require additional communications channels, as well as consensus rounds to agree upon configuration changes.
    * Pending Request Maintenance: The consensus component must maintain a list of pending requests it is trying to commit.  Note that this is not necessarily durable state, and may be lost if a component goes down, which has implications for the request submission protocol.
    * Reporting: Results from consensus rounds need to be reported back to subscribers.
    * Consensus Seals: Depending on the authorization policies, it may be necessary to collect cryptographic signatures from each consensus party for a given consensus round.  This introduces certain challenges, as cryptographic signatures (particularly post-quantum signatures) can be large.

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
* Due to the assumed unreliability of network channels, the XCIAP subprotocol (see [Streams API Design]()) was designed to manage selection from among multiple possible ways of reaching a party.  This should generally be used.
* Due to the message size constraint, highly-dense encodings will be used, typically the ASN.1 Packed Encoding Rules (PER).  A usable Rust package does exist for generating encoding / decoding procedures.

### Future Considerations

The following are design and implementation goals slated for future development:

* Epidemic Multicast Channels: Epidemic protocols implement a reliable multicast protocol in the face of a very hostile network.  They can serve as an alternative to unicast channels for consensus protocols.
    * Multicast channels cannot establish session-level credentials; thus, anything using them for consensus protocols must make use of a subprotocol that establishes message-level authentication.
    * The streams API inherently supports multicast channels, and intelligent selection from among a mix of unicast and multicast channels.
* Near Channels: While near-link channels are generally considered not capable of operating in the conditions assumed for the consensus protocol, there are good reasons for supporting them in the longer term:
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