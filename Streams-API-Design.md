**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The streams API provides a higher-level interface inspired by the reactive streams programming model, but with the details necessary to achieve good performance.  For the most part, this means that the API is designed around batching as a first-class abstraction, and single messages as a derived form, rather than the other way around.

# Overview

The reactive streams paradigm is a concept that emerged from functional programming as a way of hiding the inherent statefulness of user interfaces (particularly in the MVC approach).  Conceptually, the paradigm revolves around building streams which represent flows of data from sources (such as input boxes, buttons, and other user input components) to sinks (such as display components, or computations resulting in I/O effects).  Early approaches presented sources producing some type `T` as a new type, `Stream<T>` and permitted streams to be composed with pure functions to produce new streams having a different type.

## Streams as a Communication Abstraction

Constellation uses streams to represent a higher-level communication abstraction than channels.  Where channels abstract away the low-level details of setting up communication of byte streams or packets to a specific endpoint, streams are capable of representing communications with a specific counterparty, or group of counterparties (in the case of multicasting).  The key to this lies in the fact that reactive streams are composable, thus it is possible to implement stream combinators that can intelligently select from among several different ways of reaching a given counterparty.

Moreover, for groups of counterparties, a stream combinator can be implemented that provides a synthetic multicasting capability.  With careful design, this can effectively make use of a mix of unicast and genuine multicast concrete channels to actually deliver the messages.  In summary, the reactive streams API provides a way to reunite several APIs emerging from the lower-level comms APIs.  The result is a steady-state object from which messages (parsed into complex types) can be read from and written to, at the level of counterparties or groups of counterparties, without the need to worry about the details of managing sessions, connections, endpoints, name resolution, or any of the issues that are dealt with by the lower-level APIs.

With this abstraction in hand, streams can then be used to implement protocol engines.  For "one-off" type protocols, a simple finite-state machine (FSM) API is sufficient to implement the protocol.  For continuously-running protocols, a more complicated, custom implementation is needed, but ultimately the sending and receipt of protocol messages can be handled by streams in a very clean and simple manner.

## Design and Performance Pathologies

Reactive stream implementations are a potentially very useful abstraction for network protocol engines, though it is vital to foresee and account for the practical and performance issues that tend to emerge in reactive stream APIs.  A number of these arise from a misguided emphasis on "simplicity", and can be avoided with some foresight, and willingness to tolerate inelegant, but performant APIs.

* **Push vs. Pull**: Reactive streams APIs must make a choice between a "push" model, where streams are driven by their source, or a "pull" model, where they are driven by the sink.  In truth, there is no clear winner, and regardless of the choice, a streams API will end up needing both.  This often leads to explicit timing-based polling loops (often called "ticks"), which are bad all-round.
* **Single vs. Batching**: Naive designers will almost always build an API where streams are designed to send a single message at a time, and will eventually run into the need for batching down the road.  However, the nature of batching is that to do it well requires integration of batching-related considerations at every level of the API.  What often happens is that modifications will be made assuming batches can be treated as similar to arrays, but this breaks down and often ends up making performance worse by introducing the need to construct and deconstruct arrays several times.  The takeaway is that batching needs to be built in from the beginning, otherwise it will take a considerable effort to get it right later down the road.
* **Zero-Copy**: The functional languages where reactive streams originate generally use garbage collection, or else hide the copying of objects.  This can lead to many implicit copies of message objects being made.  A high-performance stream API, on the other hand, needs to take care to avoid making copies of objects altogether, or to at least minimize that.  Fortunately, the Rust borrow system helps with this quite a bit.

## Relationship to Channels API

The streams API _logically speaking_ is a higher-level abstraction than the [channels API](https://github.com/constellation-system/constellation-system.github.io/wiki/Channels-API-Design).  However, the channels package depends on the streams package, not the other way around.  One significant consequence of this is that the streams API cannot use anything defined in the channels API.  This is a deliberate design choice, and is intended to prevent the streams API from incorporating any low-level details about communications or channels.

# Push Streams

The push stream API is the more complicated of the two APIs, as it must directly incorporate batching into its design.  The API is separated into a trait hierarchy providing the basic operations, and a set of types that implement some or all of the traits, depending on their function.

```mermaid
classDiagram

class Addrs
Addrs: +refresh()

class Channels
Channels: +params(...)
Channels: +stream(channel, param, party_addr, endpoint)

class StreamSelector
class StreamMulticaster
class SharedPrivateChannelStream
class CodecStream

class SharedPrivateChannels

class PushStream
PushStream: +finish_batch(..., batch)
PushStream: +cancel_batch(..., batch)
PushStream: +cancel_batches()

class PushStreamAdd
PushStreamAdd: +add(..., msg, batch)

class PushStreamPrivate
PushStreamPrivate: +start_batch(...)

class PushStreamShared
PushStreamShared: +start_batch(parties, ...)

class PushStreamPrivateSingle
PushStreamPrivateSingle: +push(..., msg, batch)

class PushStreamSharedSingle
PushStreamSharedSingle: +push(..., msg, parties, batch)

SharedPrivateChannels ..|> Channels

PushStreamPrivate --|> PushStream
PushStreamShared --|> PushStream
PushStreamAdd --|> PushStream

PushStreamPrivateSingle --|> PushStreamAdd
PushStreamPrivateSingle --|> PushStreamPrivate

PushStreamSharedSingle --|> PushStreamAdd
PushStreamSharedSingle --|> PushStreamShared

Addrs --o StreamSelector
Channels --o StreamSelector
SharedPrivateChannelStream -- SharedPrivateChannels

CodecStream ..|> PushStream
CodecStream ..|> PushStreamAdd
CodecStream ..|> PushStreamPrivate
CodecStream ..|> PushStreamPrivateSingle

SharedPrivateChannelStream ..|> PushStream
SharedPrivateChannelStream ..|> PushStreamAdd
SharedPrivateChannelStream ..|> PushStreamPrivate
SharedPrivateChannelStream ..|> PushStreamPrivateSingle

StreamMulticaster ..|> PushStream
StreamMulticaster ..|> PushStreamAdd
StreamMulticaster ..|> PushStreamShared
StreamMulticaster ..|> PushStreamSharedSingle

StreamSelector ..|> PushStream
StreamSelector ..|> PushStreamAdd
StreamSelector ..|> PushStreamPrivate
StreamSelector ..|> PushStreamShared
StreamSelector ..|> PushStreamSharedSingle
StreamSelector ..|> PushStreamPrivateSingle
```

Note: This trait hierarchy is slated to be revised, eliminating `PushStreamAddParties`, and moving the `create` functionality into the leaf traits.  This will simplify things a good bit.


## Trait Hierarchy

The trait hierarchy for the push stream API is designed around batching as the foundational abstraction, with sending of single messages as a derived form.  The base of the hierarchy provides the means to create, finish, and cancel batches.  The hierarchy has a logical split between shared and private streams following that, largely over the issue of whether receiving counterparties need to be specified for single messages.  The following as a summary of each trait in the hierarchy:
* `PushStream`: The root trait in the hierarchy.  This trait provides functionality for creating, finishing, and canceling batches.  Adding of messages to batches is supported by the PushStreamAdd trait, which is separate only because of the additional type parameter for the message type.  Notably, batches are not atomic, and canceling an unfinished batch does not guarantee that none of the messages added to it will not be, or have not been sent.
* `PushStreamAdd`: Provides functionality for adding messages to a batch.  Note that batching is not atomic, and it is an entirely valid implementation of batching semantics to simply send messages as soon as they are "added" to a batch (CodecStream does exactly this).  This trait is logically part of PushStream, and is only separate because of ambiguity issues arising from the fact that only add takes an argument of type T (the type of messages).
* `PushStreamAddParties`: Provides functionality for adding recipient parties to a batch.  This should only be implemented by streams that represent shared multicast streams.  The semantics of batching is such that all parties should generally be added to a batch before any messages are added.  This trait does not extend `PushStreamAdd`, because doing so would introduce type ambiguities arising from the fact that none of its functions use the type T of messages.
* `PushStreamSingle`: Provides functionality for sending a single message to a single counterparty.  This should only be implemented by private unicast streams, and should be implemented by all such streams.
* `PushStreamSharedSingle`: Provides functionality for sending a single message to multiple counterparties.  This should only be implemented by shared multicast streams, and should be implemented by all such streams.

Additionally, there are several "helper" traits that are used to abstract functionality of associated types in the main trait hierarchy:
* `Channels`: Provides the means for obtaining streams from a collection of channels.  This is the main interface between the streams and channels API, and is implemented by FarChannelRegistry.
* `Addrs`: Provides an abstraction for resolving names into concrete addresses.  This is another interface between the streams and channels APIs, and is implemented by the resolver types.
* `StreamBatches`: Provides a way to deal with the case where multiple parties in a StreamMulticaster are part of the same shared multicast channel.  This trait is essentially a means to ensure that only one batch gets created per specific shared stream in such a case.
* `StreamFlags`: Provides functionality for the same case as StreamBatches, but for adding messages to a batch, as opposed to creating batches.

## Implementations

Several key combinators are provided for the trait hierarchy.  Overall, these combinators revolve around implementing an abstract multicasting channel consisting of multiple counterparties, where each counterparty has its own collection of possible streams, which may consist of a mix of private unicast channels and shared true multicasting channels.  The following sections document each implementation.

### Codec Stream

The `CodecStream` type is a simple wrapper around a `Write` instance, using a `DatagramCodec` to encode and decode messages.  It does not actually do any batching, and sends messages as soon as they are added to any batch.  The batch ID type is just unit.

### Shared/Private Stream

The `SharedPrivateChannelStream` type is essentially a variant type, created by `SharedPrivateChannels`.  Its primary purpose is to allow both shared multicast and private unicast channels to be used by a parent stream combinator, most often `StreamSelector`.

### Stream Selector

The `StreamSelector` type provides the ability to maintain a set of streams that are taken from an underlying `Channels` implementation, with names resolved by an `Addrs` implementation, and then select from among them using a Scheduler implementation.  The exact scheduler scheme is specifically designed for an unreliable datagram protocol, and is designed to operate in conjunction with a wrapper protocol that will provide cross-channel identification and acknowledgements (see XCIAP section).

Scheduling is done at the level of batches, and each batch will be sent in whole along one channel.

`StreamSelector` is also responsible for refreshing the set of streams periodically, both from the `Channels` implementation, as well as from name resolution, and for assigning numerical IDs to each stream whenever there is a change.  Any change in the set of streams will produce a new epoch, which will be given its own numerical ID.  This in turn plays a role in how XCIAP functions.

#### Scoring for Scheduling

The scoring method for scheduling works as follows:
* Each stream has three scores: "goodness", "badness", and "retry factor"
* The "goodness" value starts at 1.0 , and exponentially decays towards 1.0 over any length of time.
* At each success, the success score is multiplied by a success weight divided by the number of retries prior to the success.
* The "badness" value starts at 0.0, and exponentially decays towards 0.0 over any length of time.
* At each failure, 1.0 is added to the "badness" value, and then it is multiplied by a failure weight.
* The "retry factor" is computed as a logistic function based on the number of retries
* The total score depends on whether the most recent result was a success or a failure.
* If the last result was a failure, then the badness is multiplied by the retry factor, then subtracted from the goodness.
* If the last result was a success, then the goodness is multiplied by the retry factor, then the badness is subtracted from this value.

### Stream Multicaster

The `StreamMulticaster` type provides the ability to "mirror" traffic on one of many parallel streams, each representing different counterparties.  It is designed specifically to handle the case where each counterparty has a separate StreamSelector, and uses a mix of shared multicast and private unicast channels, with some of the multicast channels shared amongst parties.  There are several key concerns that emerge from this use-case:

* Scheduling decisions for each party are made independently of each other.  This is a deliberate, security-motivated decision.  The reason for this is that if any party is allowed to influence scheduling decisions for any other party, this introduces a potential denial-of-service attack vector.  Thus, while making independent scheduling decisions is sub-optimal with regard to performance, it is necessary for security's sake.
* The implementation will ensure that for any given shared multicast stream reachable through a `StreamMulticaster`, only one batch will be created for any call to start_batch, and a given message will be added to every stream only once for a call to add.  This is done through the use of `StreamBatches` and `StreamFlags`.  This also achieves the aim of adding all parties to a given batch before any messages are added.
* Aborting and retrying operations with this particular type leads to a nontrivial API, which has to preserve information about errors and retry results in order to do so.  The complication comes from the fact that there are multiple streams, some of which may fail or require a retry; thus, errors must preserve enough information to properly retry, or abort and clean up all batches.

# Pull Streams

The pull streams API is considerably simpler than the push streams API.  Its functionality consists mainly of listening for new streams and connecting them into a single incoming stream.  The only stream combinators it can be thought of as "owning" deal with the conversion between push and pull streams.

In general, the pull stream interface should resemble `Read`.

## Design Considerations

The primary design consideration of the pull streams API deals with how incoming streams should be combined into incoming flows.  The naive approach is to simply merge all incoming streams into a single inbound message stream.  This happens to be one of the few instances where the naive approach is in fact the correct one (mostly), as this ends up throwing away information that should not actually be used.
An attempt at a more sophisticated approach might try to keep incoming streams separate by party, or to preserve sender addresses.  There are a few reasons why this is wrong:
* In general no recipient should ever trust a sender address by itself, as they can be spoofed.  The sole exception to this rule is Unix socket credentials, which are guaranteed by the host OS.  The only secure way to establish any kind of identity from a network protocols is with secure sessions, such as TLS/DTLS or GSSAPI, which also include integrity guarantees.
* Some protocols may involve forwarding messages for other parties, which will break any system that associates a message with a particular party.
    * Such an association also does not work at all with multicast channels, where incoming messages may be from any party in the group.

However, some degree of bookkeeping is necessary for the purposes of scheduling, as with StreamSelector.  While an incoming message on a stream does not indicate any particular identity by itself, it does indicate that the underlying channel is functioning, and this should trigger a success to be logged for that stream.  More broadly, providing the ability to process envelope protocols such as XCIAP and report successes on channels represents the second most significant design consideration of this API.

# XCIAP

Cross-channel identification and acknowledgement protocol (XCIAP) is a wrapper protocol that is designed to handle the issue of acknowledging receipt of messages by a counterparty inline with other protocol activity, meaning that it will be added on as a header to other messages, in order to provide acknowledgements of past receipt of messages.  It can be used in a standalone fashion to send acknowledgements; however, such a use is less than ideal, as it will increase total message volume.

## Design Considerations

The design of XCIAP must consider the following :
* Each party may have several different logical streams by which it can reach a given counterparty.
    * These streams may change over time.
* A counterparty may acknowledge messages over a different stream than the one on which they were received.
* Acknowledgements themselves may be lost.
* Some channels may implement batching by sending messages one-by-one.  This should be handle so as to avoid giving unfair weight to such channels over truly batching channels.
