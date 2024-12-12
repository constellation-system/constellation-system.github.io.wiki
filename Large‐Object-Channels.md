**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

**_This page describes design goals, concepts, and considerations for a component that does not yet exist._**

Dissemination channels are a planned abstraction intended for the delivery of large objects over far-link channels.  They may have several different methods of implementation, depending on the underlying network and demands of the channel:

* **Near Channels**: Near-link channels are directly usable as large-object channels, as they support byte stream semantics.  These are usable if the underlying network is friendly enough.
* **Large-Object Far-Links**: Unicast channels that utilize a fragmentation scheme to send large objects over one or more far-link channels.  This can be implemented directly atop the current stream abstractions.
* **Dissemination Channels**: Multicast channels that send large objects to a group.  The eventual implementation plan for these is to use an epidemic protocol scheme.

# Implementation Plan

The following is an outline of a staged plan to implement large-object channels:

1. **Large object stream trait**: Large-object streams are in some sense a dual to batching.  Where batching combines multiple small messages into a larger one, the interface for large objects makes a set of fragments available to possibly several underlying streams, which attempt to break it up and send as much of it as they can.
    * This will involve sending down some kind of fragmenting mechanism to the underlying streams, which they will then use to obtain and send fragments.
    * In some cases, the underlying stream will know immediately that it succeeded (e.g. near-links); in other cases, it will not (e.g. far links)
    * The fragmenter will need to separately receive acknowledgements for fragments.
1. **Fragment pull streams**: This is the flip-side of the large object stream trait.  It receives and reassembles fragments.
    * This will need the ability to generate output to a push stream back to the same counterparty, in order to send acknowledgements as well as requests.
1. **Expose near channels as streams**: The right place to do this is at the stream level.  This will require a new codec type (something like `BytestreamCodec`), and there may be some details to be managed around the fact that you don't have implicit boundaries like with datagrams.
    * Notably, if done right this will avoid the need to do anything special to support near-links in places where far-links would ordinarily be used.
1. **Implement large object trait on key stream combinators**: Implement on `StreamSelector`, `MulticastStream`, `SharedPrivateStream`, `DatagramCodecStream`, and any others.
    * At this point, the existing framework will repeatedly attempt to select good streams and use them to send fragments.
    * If the API is designed right and `StreamSelector` picks a stream representing a near channel, then it will attempt to deliver the entire large object all at once.  Otherwise, each stream will attempt to deliver as many fragments as it can.

This roadmap also sets the stage perfectly for an epidemic multicast implementation, as structures like this one are needed as the foundation for that as well.

# Dissemination Channels

"Dissemination channels" refer to resilient multicast channels that are inherently capable of sending large objects, though they can also send individual messages.  Probably the best interface for these is to maintain a separate service, connected via a near-link (a comm, in other words).  The implementation plan for these is to use epidemic protocols enhanced with techniques intended to exploit emergent properties and network effects.

The specific implementation strategy (assuming a comm-type service) looks like this:
* The above implementation plan for large object channels is assumed to be completed.
* Some number of "neighbors" are maintained, each of which has a `StreamSelector` associate with them.  Unlike with consensus, these are not then grouped up into a `MulticastStream`, as the traffic they send will be manifestly different.
* A set of pending "push" messages is maintained, and sent to each neighbor according to the logic governing the epidemic protocol.
The protocol also reports out complete objects that are reassembled back to the local message processor.

## Epidemic Protocol Design Concepts

Epidemic protocol design is an active research area, and it is expected that work on constellation will take the form of an experimental prototype for some time.  The following are design concepts of interest:

* As a baseline, the usual research papers
    * "Epidemic Broadcast Trees"
    * TODO: Add short (4-5 papers) bibliography
* Dynamically testing and restructuring the network to keep links that have the lowest latency/highest throughput
    * Challenge here is not partitioning the network
* There are a number of potentially useful concepts in Barabasi's "Network Science"
    * Deliberate shaping of the macroscopic properties of the network to achieve certain mathematical properties
    * A framework based on harvesting information from relatively local nodes (neighbors, 2-hop neighbors, 3-hop neighbors) to attempt to calculate or approximate network-theoretic quantities
    * Cluster coefficients are likely a very useful quantity
* A tiered system of network self-visibility and shaping strategies scaling out in terms of "closeness" and "speed"
    * "Close and fast" would be things we can do in the immediate term, but without much awareness of the network, such as typical epidemic protocol strategies
    * "Mid and mid" would be things we can do fairly frequently, but not for every message propagation, and which may involve some information that's gone stale, such as approximating network-theoretic quantities and "local" behaviors based on such quantities
    * "Far and slow" would be things involving information harvested about the entire network, such as broadcast tree formation, or something involving consensus rounds
    * The idea is that the network tries to optimize itself, but can always fall back to the extreme "close and fast" tier

## Adversary-Resilient Large-Object Dissemination

Epidemic protocols can potentially be "poisoned" by an Adversary when sending very large objects, as the usual cryptographic hash mechanisms require the entirety of a very large object to detect any forgery.  Thus, an Adversary can inject one bad fragment, and poison the entire object.  This can be averted through a hierarchical hash index scheme, but this requires more than a naive level of thought to design properly:

* Objects above a certain size are broken up into "regions", each of which is hashed independently.  This allows for early detection of corruption.
* "Hash indexes" are collections of the hashes for each fragment, and are sent independently.  These have the hashes for each fragment, as well as the hash for the entire data set.
* Hash indexes themselves may become large enough that they need to have this procedure applied to them.  In the general case, this results in an entire tree structure of hash indexes, ultimately bottoming out in the actual data.
    * In the case where a hash index describes another hash index, it will have hashes for each level of the hash index tree, with the bottom level representing the actual data.
* Large objects in a content-addressable store are actually then referred to by the hash of their top-level hash index.
