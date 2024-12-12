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

##Compound Channels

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
CompoundAcceptor ..o UnixAcceptor
CompoundAcceptor ..o TCPAcceptor
CompoundAcceptor ..o TLSAcceptor
CompoundAcceptor ..o SOCKS5Acceptor

UnixConnector ..|> NearConnector
TCPConnector ..|> NearConnector
TLSConnector ..|> NearConnector
SOCKS5Connector ..|> NearConnector
CompoundConnector ..|> NearConnector
CompoundConnector ..o UnixConnector
CompoundConnector ..o TCPConnector
CompoundConnector ..o TLSConnector
CompoundConnector ..o SOCKS5Connector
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