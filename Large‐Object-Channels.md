**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

Dissemination channels are a planned abstraction intended for the delivery of large objects over far-link channels.  They may have several different methods of implementation, depending on the underlying network and demands of the channel:

* **Near Channels**: Near-link channels are directly usable as large-object channels, as they support byte stream semantics.  These are usable if the underlying network is friendly enough.
* **Large-Object Far-Links**: Unicast channels that utilize a fragmentation scheme to send large objects over one or more far-link channels.  This can be implemented directly atop the current stream abstractions.
* **Dissemination Channels**: Multicast channels that send large objects to a group.  The eventual implementation plan for these is to use an epidemic protocol scheme.

# Implementation Plan

The following is an outline of a staged plan to implement large-object channels:

* **Large object stream trait**: Large-object streams are in some sense a dual to batching.  Where batching combines multiple small messages into a larger one, the interface for large objects makes a set of fragments available to possibly several underlying streams, which attempt to break it up and send as much of it as they can.
* This will involve sending down some kind of fragmenting mechanism to the underlying streams, which they will then use to obtain and send fragments.
* In some cases, the underlying stream will know immediately that it succeeded (e.g. near-links); in other cases, it will not (e.g. far links)
* The fragmenter will need to separately receive acknowledgements for fragments.
* **Fragment pull streams**: This is the flip-side of the large object stream trait.  It receives and reassembles fragments.
* This will need the ability to generate output to a push stream back to the same counterparty, in order to send acknowledgements as well as requests.
* **Expose near channels as streams**: The right place to do this is at the stream level.  This will require a new codec type (something like `BytestreamCodec`), and there may be some details to be managed around the fact that you don't have implicit boundaries like with datagrams.
* Notably, if done right this will avoid the need to do anything special to support near-links in places where far-links would ordinarily be used.
* **Implement large object trait on key stream combinators**: Implement on `StreamSelector`, `MulticastStream`, `SharedPrivateStream`, `DatagramCodecStream`, and any others.
* At this point, the existing framework will repeatedly attempt to select good streams and use them to send fragments.
* If the API is designed right and `StreamSelector` picks a stream representing a near channel, then it will attempt to deliver the entire large object all at once.  Otherwise, each stream will attempt to deliver as many fragments as it can.