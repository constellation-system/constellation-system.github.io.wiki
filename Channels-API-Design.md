**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The channels API provides an abstraction for handling low-level communication details while hiding a decent amount of the difficulty of doing so.  Channels are meant to be configured to connect to a single "endpoint", though the details of how the channel is set up can be complex.  Aggregating multiple channels corresponding to a given counterparty is a task for the streams API.  There are two kinds of channels each of which has a separate section here:

* **Near Channels**: Reliable, connection-based channels intended for "local" communications only.
* **Far Channels**: Unreliable datagram-based channels intended for general communications.

# General Features

The following features apply to both channels types, and are implemented for both.  The exact method of implementation may differ, however.

## Configuration

Both types of channels are set up using configuration objects.  These are types that implement the Rust serde framework's Serialize and Deserialize traits, allowing them to be easily parsed from both text and binary data.  Additionally, they carry annotations designed to make the YAML format supported by the serde-yaml package's parser human-readable and directly usable as a configuration file format.  Thus, channel configurations can be represented as YAML and embedded in a larger configuration object.

## NSS/DNS Resolution

Name resolution in general does not guarantee a 1-to-1 mapping between names and resolved addresses.  Any name resolution request may return any number of addresses, with none being any more definitive than any other. This is especially true in mixed IPv6/IPv4 networks.  Many applications get this completely wrong, by simply taking the first resolved address and ignoring the others.  This can lead to failures, especially in the aforementioned mixed IPv6/IPv4 scenario.

The channels API is designed to handle this correctly, but doing so necessarily introduces additional complexity.  Additionally, the method of handling this is different for near and far channels, as will be described in their respective sections.

## Compound Channels

Both types of channels support a variety of types of realizations, including the following:
* Base-level TCP/UDP
* Unix sockets
* TLS/DTLS
* SOCKS5

This is done through an array of Rust traits and parameterized types that allows a complex channel configuration to be statically wired together.  However, this fixes a given scheme for all communications.  To allow a more flexible and configurable system, both channel types also support a "compound" channel type, which allows for arbitrarily-complex nested channels to be created.  This is managed through the channel configurations.  Compound channel configurations allow for a wide variety of possible configurations, including the following:

* Connecting through a local SOCKS5 proxy reached via a Unix socket
* TLS/DTLS over Unix sockets (useful for testing)
* Nested SOCKS5 proxies (useful for partitioned networks)
* Double-layer TLS/DTLS
* TLS/DTLS over a SOCKS5 connection
* Connecting to a SOCKS5 proxy over a TLS/DTLS connection, then using it to connect to another service over a separate TLS/DTLS session

The rustdoc documentation has specific examples.

# Near Channels

Near channels are TCP-style reliable connection-based stream channels intended for "local" communications, or as an optimization in high-reliability environments.  In general, they should be used to connect clusters of services in a single machine, or between very tightly-coupled nodes that are part of a localized system, such as a vehicle or a personal-area network.  Using near channels for communications over long distances, especially in a hostile environment runs the risk of compromising resilience of the network.

```mermaid
classDiagram

class NearChannel {
config
}
NearChannel: +take_connection()

class NearConnector {
endpoint
verify_endpoint
}
NearConnector: connection()
NearConnector: fail()
NearConnector: shutdown()

class Stream

class UnixAcceptor
class TCPAcceptor
class TLSAcceptor
class SOCKS5Acceptor
class CompoundAcceptor

NearConnector -- Stream
NearConnector --|> NearChannel

UnixAcceptor ..|> NearChannel
TCPAcceptor ..|> NearChannel
TLSAcceptor ..|> NearChannel
SOCKS5Acceptor ..|> NearChannel
CompoundAcceptor ..|> NearChannel
CompoundAcceptor --o UnixAcceptor
CompoundAcceptor --o TCPAcceptor
CompoundAcceptor --o TLSAcceptor
CompoundAcceptor --o SOCKS5Acceptor

UnixConnector ..|> NearConnector
TCPConnector ..|> NearConnector
TLSConnector ..|> NearConnector
SOCKS5Connector ..|> NearConnector
CompoundConnector ..|> NearConnector
CompoundConnector --o UnixConnector
CompoundConnector --o TCPConnector
CompoundConnector --o TLSConnector
CompoundConnector --o SOCKS5Connector
```

## Instances

Near channels are supported through the NearChannel trait. The following instances are provided:
* TCP
* Unix stream sockets (only usable for machine-local communications)
* TLS (TLS 1.3 only)
* SOCKS5
* Compound channels (see above)

Additionally, GSSAPI is supported (with the negotiation protocol being identical to that of SOCKS5) through a slightly different interface.  This will eventually be directly integrated into the authentication layer.

## Considerations

Overall, the implementation of near channels is simpler than that of far channels.  There are several reasons for this:

* Near channels are connection-based, and multiplexing of incoming packets into distinct flows happens below the application level.
* It can be conclusively known when connections are established and (to a lesser degree) broken.
* Roles for near channels are generally broken into a "connector" and "acceptor" role.

GSSAPI is supported through a pair of objects that implement all the functionality of the NearChannel trait.  However, at the present, these object do not directly implement the trait.  The reason for this is that it is anticipated that GSSAPI will be better configured and managed through the authentication layer.  Also, it generally does not make sense to allow for nesting of GSSAPI layers the way that other channel types can be nested through this API.

## Workflow

The workflow for a near channel is as follows:
1. The channel is created using a configuration object that specifies all aspects of the channel.
    * For "connector"-type channels, this will always include a target endpoint, and a retry configuration.
    * For "acceptor"-type channels, this will always include a listener address.
    * For Unix socket channels, the endpoint and/or listen address will be a filesystem path.
    * For TCP channels, the endpoint can be an IP address or a DNS name; a listen address must be an IP address.
    * For SOCKS5 channels, the endpoint can also be an IP address or a DNS name.  Additionally, an inner channel must be specified for connecting to the proxy (this is an entire separate channel configuration) along with proxy authentication information.
    * For TLS channels, the configuration will specify the certificates and other information, as well as an "inner" channel that will be used for actual communications (this is an entire separate channel configuration).
1. A stream is obtained from the channel.  In all cases, this does not require additional arguments (all information has been supplied by the configuration).
    1. For acceptor-type channels, the underlying implementation will listen for connections and then perform negotiations.  In all cases, it is safe for this call to block until succeeding.
    1. For connector-type channels the process involves attempting connections and negotiations, then returning a fully-constructed stream object.
        1. In all cases, retries will be handled with a backoff delay as per the retry configuration for the channel. 
        1. If a DNS name is specified, then the underlying implementation will transparently handle name resolution and caching.
        1. Additionally, if multiple possible IP addresses are obtained from a single DNS name, then the implementation will handle selecting from among them, and tracking the success and failure rates.
1. The stream object is utilized through the standard rust `Read` and `Write` interfaces.

The resulting stream objects will expose lost connections and other errors, and it will generally be necessary to reacquire a connection in these cases.  The reason for this is that in the event of an error, it is generally unknown what messages were received by the counterparty, and thus the higher-level protocols must be made aware of such a condition.

# Far Channels

Far channels are UDP-style unreliable datagram channels, intended for general communications in an environment where TCP-type protocols will not perform well, or where the realities of the underlying channel mandate it (e.g. steganographic channels).  Far-link channels should be used as the default for any communications between nodes separated by any appreciable distance.

```mermaid
classDiagram

class FarChannel
FarChannel: +acquire()
FarChannel: +socket(param)

class UnixFarChannel
class UDPFarChannel
class DTLSFarChannel
class SOCKS5FarChannel
class CompoundFarChannel

class FarChannelRegistry {
names
}
FarChannelRegistry: +acquire_all()
FarChannelRegistry: +addrs(...)
FarChannelRegistry: +id(name)
FarChannelRegistry: +flow(..., channel, param, addr, verify_endpoint)

class FarChannelBorrowedFlows
FarChannelBorrowedFlows: +borrowed_flows()

class BorrowedFlows
BorrowedFlows: +listen()
BorrowedFlows: +flow(party_addr, verify_endpoint)

class Flows {
local_addr
}

class SingleFlows
class MultiFlows

class FarChannelOwnedFlows
FarChannelOwnedFlows: +owned_flows()

class OwnedFlowsNegotiator

class ThreadedFlows
class Reporter
class OwnedFlowsListener

class Flow {
local_addr
peer_addr
}

FarChannelRegistry --o OwnedFlows
FarChannelRegistry --o FarChannel

UnixFarChannel ..|> FarChannel
UDPFarChannel ..|> FarChannel
DTLSFarChannel ..|> FarChannel
SOCKS5FarChannel ..|> FarChannel
CompoundFarChannel ..|> FarChannel
CompoundFarChannel --o UnixFarChannel
CompoundFarChannel --o UDPFarChannel
CompoundFarChannel --o DTLSFarChannel
CompoundFarChannel --o SOCKS5FarChannel

FarChannelBorrowedFlows --|> FarChannel
FarChannelOwnedFlows --|> FarChannel

OwnedFlowsNegotiator -- FarChannelOwnedFlows

BorrowedFlows -- FarChannelBorrowedFlows
BorrowedFlows --|> Flows

SingleFlows ..|> BorrowedFlows
MultiFlows ..|> BorrowedFlows

OwnedFlows --|> Flows
OwnedFlows -- OwnedFlowsNegotiator
OwnedFlows -- FarChannelOwnedFlows

ThreadedFlows ..|> OwnedFlows

Reporter --o OwnedFlows
Reporter --o FarChannelRegistry
Reporter -- OwnedFlowsListener

Flow --* Flows

```

## Instances

Far channels are supported through the `FarChannel` trait, as well as an assortment of others.  The following instances are provided:
* UDP
* Unix datagram sockets (only usable for machine-local communications)
* DTLS (DTLS 1.3 only)
* SOCKS5 UDP association (note that this is generally unsupported by proxies)
* Compound channels (see above)

GSSAPI is _not_ supported, as it makes little sense to do so.  GSSAPI generally assumes the existence of an authentication server common to both parties, which will not generally exist in the environments for which far-link channels are designed.  Moreover, GSSAPI negotiations over an unreliable datagram channels are problematic.

## Considerations

Far channels are more complex, and involve a number of considerations that are not relevant to near channels:

* There is no analogue of the "connector" and "acceptor" roles, and no way to conclusively determine when a session has ended (i.e. no "connections").
* DTLS does, however, introduce a notion of sessions that must be negotiated, can be terminated, and must then be applied to incoming and outgoing traffic to shape it.
* The channel layer itself must separate incoming packets by counterparty address and then handle them according to each negotiated session, or else attempt to negotiate a new session.
* The channel layer generally cannot handle DNS lookups and scheduling of the multiple possible channels it produces in an acceptable manner.  It must, however, provide the interfaces to allow a higher-level protocol to do so.
* SOCKS5 introduces a layer where negotiations must take place in order to acquire a connection endpoint.  This may itself be a DNS name, which forces the far-channel layer to have an interface for the higher-level protocol to manage scheduling among multiple possible endpoints.

## Flows

Far channels have no notion of connections, and incoming packets on a given socket will potentially be received from a multitude of sender addresses.  However, since the far-channel implementation does handle protocols like DTLS that represent sessions, must be negotiated, and then may reshape traffic, it is necessary to separate incoming traffic into logical "flows".  This is done by two traits: `Flows`, which represents the multiplexing layer, and `Flow`, which represents a single logical flow.  Some instances of both are tied to a specific far-channel instance (such as SOCKS5 and DTLS), while others represent a particular usage pattern.

## Workflow

The workflow for a far channel is as follows:
1. The channel is created using a configuration object that specifies all aspects of the channel.
    * This will always include a binding address of some kind; however, it will not include a specific endpoint.
    * For Unix socket channels, the binding address will be a filesystem path.
    * For UDP socket channels, the binding address will be an IP address.
    * For SOCKS5 channels, a proxy connection channel, which must be a near channel is provided, along with authentication information.  Additionally, a far channel is provided for sending datagrams to the proxy once a session is negotiated.
    * For DTLS channels, the configuration will specify the certificates and other information, as well as an "inner" channel that will be used for actual communications (this is an entire separate channel configuration).
1. Any channel-level negotiations are carried out, ultimately generating an acquired value, which is returned to the higher-level protocol.  This is known as the acquire phase.
    1. For SOCKS5, the negotiations are carried out, returning a proxy forwarding address, which may be a DNS name or an IP address.
    1. For TCP and UDP, the binding address is returned here.
    1. DTLS defers to its inner channel.
1. The higher-level protocol must convert the acquired value into a parameter (which usually represents a concrete binding address), which is used to construct a Flows instance.
    1. In the case of SOCKS5, this is done through name resolution.
    1. Otherwise, the parameter is simply the acquired value.
1. The Flows instance is used to obtain an individual Flow.  This may involve session negotiations (as in the case of DTLS).
    1. An individual Flow instance for a target endpoint can be obtained by providing said endpoint.
    1. It is also possible to listen for incoming traffic, and generate a Flow for each new sender.
1. For session-based flows (such as DTLS) it is possible for the session to be terminated, resulting in a detectable error.  However, in general, there will not be any indication if traffic on a flow is no longer able to reach the endpoint.

## Registry

Note: the name "registry" will likely be changed at some point in the future.  The FarChannelRegistry type will also likely be converted to a trait and generalized, so as to support non-threaded implementations.

The workflow for far channels involves obtaining an "acquired" value, obtaining one or more parameters from that, and then using each parameter to create a `Flows` instance.  Both the acquired value and the `Flows` instance can represent either an open connection (in the case of SOCKS5), or a socket created in the underlying system.  While `Flows` instances generally manage the individual flows they create, the acquired values and `Flows` instances themselves also generally need to be managed.  This is typically not a problem for `BorrowedFlows` instances, as they support only simple usage patterns.  `OwnedFlows` instances, however, are designed for complex server programs and need to be managed.

Additionally, the streams API requires some object from which it can obtain low-level streams directly from channels.

The `FarChannelRegistry` type is designed to support this usage pattern.  A `FarChannelRegistry` is used as follows:
1. The registry is initialized with a number of channel configurations, and a way to resolve acquired values into parameters (represented by the `AcquiredResolve` trait).
1. The channel can be "refreshed", which will cause the channels to attempt the acquire operation (unless this has already succeeded for a given channel and is currently still valid).  Refreshing will happen automatically when other functions are called.
1. Acquired values for each parameter will be periodically resolved, and refreshed.  (This will handle the case where DNS mappings change.)
    1. If a parameter is retained across a refresh, any existing `Flows` instances will be preserved (meaning sessions will not be reset).
    1. If a parameter is not retained across a refresh, any existing `Flows` instances will be shut down.
    1. New parameters will be stored, but a `Flows` instance will not immediately be created (meaning a socket will not be created).
1. A snapshot of all current local socket addresses (which roughly correspond to parameters) can be obtained.
1. The `Flows` instance for a given channel, parameter, and counterparty address can be obtained.  If the corresponding Flows instance did not already exist, it will be created.

Thus, `FarChannelRegistry` provides a way to obtain flows for a given address, and manages all the channels, including refreshing and updating sets of `Flows` instances.

## Listening

The API for listening is currently split, with `OwnedFlows` and `BorrowedFlows` having very different needs and thus different APIs.  The `BorrowedFlows` listening API is straightforward, with instances being able to essentially use listen as an alternative to flow, to obtain a single Flow instance to use for communication.

The `OwnedFlows` version of the API has a far more complex use-case, and generally must handle the case where many different `OwnedFlows` instances report incoming flows to a single manager thread.

### `OwnedFlowsListener` API

The listener API for `OwnedFlows` revolves around a separate listener object, which implements `OwnedFlowsListener`, which can be associated with multiple `OwnedFlows` instances, allowing reporting of incoming streams to a single object.  This avoids a proliferation of threads, requiring only a per-socket listener thread, and then a single "collector" which receives incoming sessions and processes them.  Additionally, the API must be able to decouple session negotiations from the listeners in order to avoid a DoS attack based on deliberately hanging up negotiations.  The process for incoming flows works as follows:

1. An `OwnedFlows` instance is has an associated `Reporter` and `Negotiator` type.  Both are provided at creation time for the `OwnedFlows` instance.
    1. The `Reporter` type is typically associated with an `OwnedFlowsListener` instance, and both are created as a pair.
1. An incoming packet from a new source triggers the creation of a new Flow.  This is then handed off to the `Negotiator`.
    1. A `Negotiator` has a "non-blocking" and a "full" version of its negotiate function.  The non-blocking version will conclude immediately, whereas the full version may take an arbitrary amount of time.
    1. For `ThreadedFlows` and its associated types, the non-blocking version will immediately conclude and report the `Flow`.  The full version will result in the creation of a separate negotiator thread which will take over the negotiations.  This is to prevent an Adversary from being able to block new sessions by starting negotiations and never concluding them.
1. When the new flow is negotiated, it is sent via the `Reporter` to the associated `OwnedFlowsListener` object.
1. A downstream handler will then receive all new `Flow` objects through the `OwnedFlowsListener` object's listen function.

The `FarChannelRegistry` maintains a `Reporter`, which it uses for the creation of all of its `OwnedFlows` objects.  This means that all channels in the registry will report their incoming flows to a single `OwnedFlowsListener` instance.