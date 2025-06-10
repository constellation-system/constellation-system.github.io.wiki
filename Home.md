**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

Constellation is intended to be a distributed consensus platform suitable for real-world applications and field deployment. It is designed from the beginning to be deployable into hostile environments, with pervasive adversaries, physical hazards, and very austere network and computing resources.

Constellation's overall system model is influenced by [Hyperledger Fabric](https://www.lfdecentralizedtrust.org/projects/fabric) and is intended to provide a similar platform for distributed applications in the long run. Constellation is not a blockchain, however, and is instead designed around a distributed database paradigm. It is also designed with a different operating environment in mind.

# Quick Links

* [Constellation Operating Environment and Threat Model](https://github.com/constellation-system/constellation-system.github.io/wiki/Constellation-Operating-Environment-and-Threat-Model)
* [Software Component Analysis](https://github.com/constellation-system/constellation-system.github.io/wiki/Software-Component-Analysis)
* [Software Development Practices](https://github.com/constellation-system/constellation-system.github.io/wiki/Software-Development-Practices)

# Design Principles

Constellation is intended to be a robust platform intended for deployment and use in a wide variety of real-world scenarios and operating environments. Its design philosophy is to build for survivability in the most hostile and austere conditions, and to treat any friendlier conditions as an optimization.

The operating environment and threat model are described in the [Constellation Operating Environment and Threat Model](https://github.com/constellation-system/constellation-system.github.io/wiki/Constellation-Operating-Environment-and-Threat-Model). This document should be considered as setting the "ground rules" that all system and component designs should assume.
The following points further describe system design principles (in no particular order):

* **Build Security In**: Constellation must be built with the assumption that it is operating in a hostile environment. Component design should consider that any other part of the system may be compromised. Where possible, "secure by default" configuration options should be provided (e.g. use of Unix sockets for machine-local communications, as opposed to loopback sockets). System design should proactively seek to minimize attack vectors, even at the expense of usability and extra features.
* **Low-Overhead Deployment**: Installation and deployment options using standard OS packages should be supported as the primary option. Docker and other such large-scale infrastructure _cannot_ be assumed.
* **Well-Defined Configurations**: Configuration information should be described as a data structure, which can be serialized and deserialized to various formats. The preferred format will be YAML, or some other _non-executable_ text language.
* **Compact, Canonical, Binary, Datagram Message Formats**: Message formats should be designed or selected with the assumption that communications will happen over an unreliable datagram protocol, with constrained bandwidth, and that messages will need to be cryptographically authenticated. Message formats should be binary, have canonical forms, and be as compact as possible. Protocols should assume unreliable datagrams to be the norm.
* **Use of Mature Protocols and Standards**: Constellation should generally default to using mature protocols, such as TLS, DTLS, and others. Message formats should similarly use such standards where possible.
* **Interfacing with Common Network Components**: Constellation should be able to interface with components commonly found in secure networks, where it makes sense to do so. Examples include GSSAPI, LDAP, and others.  The goal of this is to allow Constellation to be used to build highly secure compromise-resistant infrastructure.

As Constellation is anticipated to be "in development" software for some time, these principles are meant to be goals and guidelines for its evolution, but may not be perfectly realized for some time.

# Application and System Model

Constellation supports distributed applications and systems that exist as a logical, holistic entity spread across a distributed network of nodes fulfilling different roles. The application or system cannot be said to exist at any one node, and there is no single "master" node that if taken offline or compromised will bring down the system. Rather, an Adversary will need to compromise a certain percentage of the nodes in order for the network to lose integrity.
Conceptually, a Constellation application can be thought of as some shared state or _worldview_ that is maintained by _peers_ and accessed through an API. State components belong to a _consensus domain_, each of which is managed by a pool of _consensus nodes_. Clients access a Constellation application through an API consisting of various _queries_ and _transactions_. The difference between the two is as follows:

* **Queries**: Queries are "read-only" requests, that take a "snapshot" of certain aspects of the distributed application's state at a given time. They can be serviced without having to resolve a consensus round.
* **Transactions**: Transactions are atomic actions that modify the distributed application's state in some way. They may involve reading some portion of state, and then generating a write, and they may fail depending on the current state. They may or may not generate a result value. Transactions require a consensus round before they can be executed.

Constellation applications generally may have some notion of execution that can occur independent of any client in response to successful execution of a transactions, which may in turn generate and dispatch additional transactions. This asynchronous execution is managed by peer nodes, and may make use of the distributed network to coordinate and parallelize work.

Clients interact with a Constellation application by sending requests (queries or transactions) through a peer. Clients can also subscribe to event notifications, which can be generated as a result of consensus rounds, state updates, or other sources.

# Deployment Architecture

Constellation's deployment architecture consists of a number of _components_ connected by various types of channels.  The following diagram shows a high-level view of the different components and channels, and how they connect with one another.

```mermaid
architecture-beta
    group consensus(server)[Consensus]

    service client1(server)[Clients]
    service peer1(server)[Peer]
    service peer2(server)[Peer]
    service processor1(server)[Processors]
    service processor2(server)[Processors]
    service consensus1(server)[Consensus] in consensus
    service consensus2(server)[Consensus] in consensus
    service consensus3(server)[Consensus] in consensus
    service consensus4(server)[Consensus] in consensus

    client1:R -- L:peer1
    client1:R -- L:peer2
    peer1:T -- B:processor1
    peer1:R -- L:consensus1{group}
    peer2:B -- T:processor2
    peer2:R -- L:consensus3{group}
    consensus1:R -- L:consensus2
    consensus3:R -- L:consensus4
    consensus1:B -- T:consensus3
    consensus2:B -- T:consensus4
    consensus1:R -- L:consensus4
    consensus3:R -- L:consensus2
```

![Component Diagram](https://github.com/user-attachments/assets/af4c7770-6cae-43a1-ba49-e5d0cf9a0c73)

Each component here is a software component, which may be embedded into a larger application, or may be run as a standalone executable.  Constellation's architecture resists associating components with individual machines or "nodes", as multiple components may be deployed to the same machine, or spread amongst several (among other things, this makes hardware-level isolation transparent).

In general, communications between peer and consensus components are expected to happen over a hostile network environment, and must exclusively utilize far channels.  Communications between peers and services and clients, however, may be assumed to be local and over a fairly reliable network, thus near channels may be used.

## Channels

As Constellation is a distributed systems platform, communication channels occupy a central role.  There are two kinds of channel abstractions:

* **Far Channels**: Far channels are connectionless unreliable datagram channels, with a fixed (often small) packet size.  The far channel abstraction is intended to be compatible with very hostile or austere communications, such as 1) space communications, including interplanetary latencies, 2) covert communications, which may involve highly constrained steganographic channels and very long latencies, 3) highly-degraded, physically-hazardous environments, such as disaster or combat zones.  UDP is a workable mental model for far channels, though packet radio or steganographic channels are more representative of the environmental constraints.
* **Near Channels**: Near channels are connected stream protocols, operating in fairly normal, friendly conditions.  Near channels can be treated as standard TCP channels.  They are intended primarily for local command channels, and are not designed to be resilient against Constellation's operating environment assumptions.

Far channels are the default communication abstraction, and should be the only one used for communications between distributed agents.  Near channels should be used only for "local" communications between components on a single node, or from clients near a node.

Unix datagram and stream sockets are supported for far and near channels respectively, and can be used for machine-local communications between components.  Additionally, the internal reactive streams API allows for channels to be omitted altogether, and for components to be directly integrated with one another.

## Components

Constellation components are individual software services or APIs that can be embedded into a larger application or run as a standalone executable.  In general, it is possible to deploy different combinations of these to a given node.  The following is a summary of each component, which will be described in its own subsection:

* **Peer**: The peer component acts as an access point into the distributed system, providing a connection point to clients, collecting and validating requests, dispatching them to the right consensus pool, and dispatching transactions to the right services when a consensus pool produces a batch, and sending notifications to clients when appropriate.
* **Consensus**: The consensus component is responsible for carrying out the consensus protocol that maintains a consistent world-view across all peers having access to a given consensus pool.
* **Service**: Service components are individual transaction processors that know how to execute a family of requests and maintain a local copy of a database or other distributed program state.
* **Client**: The client API is used to interact with a particular service through the peer component.  It is assumed this will be integrated into a larger application.
* **Comm**: Comms are an optional kind of component that allow other components to easily talk through a far channel with a complex protocol.  Examples include: steganographic channels (which may involve posting to/scanning many sources, and may involve a complex scheduling system to avoid detection), epidemic multicast protocols, packet radio interfaces.  Comms allow the management of these protocols to take place in a separate application that acts similar to a proxy.

### Peer

The peer component acts as the primary access point into the distributed system, and can be viewed as a kind of "broker".  Peers manage all of the following:

* Receiving, validating, and servicing requests from clients, including both queries and transactions.
* Managing and servicing notification subscriptions for clients, and sending notifications when needed.
* Forming batches and dispatching them to the appropriate consensus pools.
* Receiving and recording committed batches from consensus pools.
* Dispatching requests to services to execute committed transactions, and receiving and recording results.
* Transmitting information about transactions to other peers, so they may execute transactions as well.

The primary task of the peer component is access control.  It is responsible for enforcing access control policies for all requests, and for verifying all communications from other peers.  Aside from this task, a peer is little more than a bookkeeper and dispatcher.  It communicates with other peers, but only to transfer the contents of transactions, not to synchronize data or manage requests.  It relies on the consensus and service components to manage the functionality of the distributed system:

* The consensus component manages the strong ordering of operations in the system.  Peers submit batched transaction requests to one or more consensus nodes, while also listening for committed batch notifications.  This guarantees that all peers will see a consistent ordering of transactions for each consensus pool.
* The service component(s) manage the execution of transactions, and update local copies of the associated databases or durable state.

#### Communications

Peers communicate to each other component in the system, meaning that they act as a "hub" of sorts:

* **Peer**: Peers communicate to other peers using far channels.
* **Service**: Peers communicate requests to services using near channels.
* **Consensus**: Peers communicate requests to consensus nodes using far channels.
* **Client**: Peers can communicate to clients using either near or far channels.

### Consensus

The purpose of the consensus component is to execute the consensus protocol for one or more consensus pools.  Individual instances of the consensus component are called "consensus parties".  A consensus party maintains a separate state machine and consensus engine for each consensus pool.  Consensus parties generally do *not* have visibility into the contents of the transactions they handle through the consensus protocol.  In order to keep message sizes small and to facilitate batching, most transactions are represented as cryptographic hashes, and the full contents of the transaction are never needed by the consensus protocol.

The exception to this are protocol control transactions, which affect the nature of the consensus protocol itself.  These include the following:

* Admitting new parties to the consensus pool, or removing existing parties.
* Changing authorization rules for who is permitted to submit transactions.
* Per-protocol control messages, such as a view change in PBFT.

Consensus components can be configured in one of two modes, depending on the configuration of the larger system:

* **Independent** (default): In independent mode, the consensus party will form its own connections with other consensus parties, and will transmit consensus messages itself.  This is the typical mode of operation for most cases.
* **Subordinate**: In subordinate mode, the consensus party will expect to receive all consensus messages through a designated peer, and will forward all outgoing messages to the same peer.  It will not communicate on its own.  This mode places a higher burden on the peer, and is intended only for situations where communications must be carefully controlled for security reasons.

#### Communications

A consensus party only communicates to other consensus parties and peers:

* **Consensus**: In independent mode, a consensus party communicates to other consensus parties using far channels.  In subordinate mode, a consensus party does not communicate directly to other consensus parties.
* **Peer**: In both modes, a consensus party communicates with any peer using a far channel, through which it receives transaction batches, and sends notifications.  In subordinate mode, the consensus party also maintains a near-link control channel with a specific peer, through which all consensus protocol traffic is forwarded.

### Service

The service component represents the execution portion of a distributed application.  It is responsible for implementing the transactions and queries that make up the API, and for carrying on any asynchronous execution that needs to happen in response to events.

The service component will consist of a standard harness that runs as a standalone deamon and connects to a peer, together with an interface for implementing the specific transaction processing functionality.  Each individual application will then need to implement their own transaction processors and request message formats.  This resulting program will then run as a service, and will establish a connection to a peer, which will use the service to execute transactions and maintain its local state.

An important difference between Constellation and other distributed platforms such as Hyperledger is that services in Constellation _can_ generate new transaction requests in response to completion of an existing one.  In this sense, a service can be thought of as a special kind of client, and may be implemented as such.

#### Communications

A service instance is wholly subordinate to a single peer, and only communicates to it:

* **Peer**: A service communicates to a peer through a near-channel control channel, through which it receives requests and sends results.

### Client

Constellation clients are other applications that make use of the client API to communicate with peers in order to send requests and receive results and notifications.  The nature of these requests and notifications will depend entirely on the distributed application itself; the client API simply provides a generic framework for communicating with a distributed application running within a Constellation network.

#### Communications

Constellation clients communicate exclusively with peers:

* **Peer**: The client API facilitates communications with peers in order to send requests and receive both results and notifications.  This can always occur over near channels.  Depending on the nature of the application protocol, far channels may be supported as well.  Communication through a channel controlled by a comm service is also an option.

### Comm

The comm component is optional, and not necessary for basic system configurations.  Comms are standalone system services that implement more complex communications protocols, which are then transformed into basic near- or far channel style traffic.  As an example, a comm might exist which implements far channel style traffic over steganographic channels using internet media sites as a cover.  Such a channel is a highly complex protocol in its own right, and the process of sending and receiving messages using it is highly nontrivial.  Rather than integrate the logic and configuration for maintaining such channels directly into Constellation components (which might well dwarf the Constellation logic itself), it is desirable to run this channel as a separate service.  The steganographic channel comm would then be a standalone service that manages the details of the steganographic channel, and which presents a socket interface through which Constellation components can send and receive traffic "normally" (though likely with very high latencies).

The following are other examples of complex channels that will likely exist as separate comm services:

* **Epidemic Multicast Protocols**: Epidemic protocols maintain a confluent, content-addressed distributed database, and will likely require a substantial amount of configuration.  They can be used to implement the kind of multicast protocols that consensus protocols want, as well as other useful functionality for distributed systems; thus the comm service may also have a control channel, allowing Constellation components to make use of it in other ways.
* **Packet Radio**: Far channels are compatible with the basic operating assumptions of packet radio interfaces; however, such interfaces in practice involve a substantial amount of configuration and management of their own.  Packet radio interfaces can thus be implemented as comm services.
* Steganographic Channels: Far channels are also compatible with the operating assumptions of keyed steganographic channels.  Actually implementing practical steganographic channels is a significant effort in its own right; however, requiring an entire apparatus for managing covertext channels, scheduling and disseminating steganographic messages, and scanning various hidden channel locations for incoming messages.  This can be implemented as a comm service.

#### Communications

Comm services communicate in a different fashion than other Constellation components.  Conceptually, comm services are interposed as "bridges" between other components, and serve to translate far channel traffic into some other protocol, which is then translated back into far channel traffic on the other side.  Thus, they will tend to present a far channel to which any Constellation component can connect.  For some comm services, it is highly advantageous for this channel to be a Unix datagram socket, as such sockets have no limit to packet size, and some comm services may have a preference for very large packets (for example, a packet radio interface that performs error-correction using polar codes will tend to prefer large messages).