**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

Constellation is intended to be a distributed consensus platform suitable for real-world applications and field deployment. It is designed from the beginning to be deployable into hostile environments, with pervasive adversaries, physical hazards, and very austere network and computing resources.

Constellation's overall system model is influenced by [Hyperledger Fabric](https://www.lfdecentralizedtrust.org/projects/fabric) and is intended to provide a similar platform for distributed applications in the long run. Constellation is not a blockchain, however, and is instead designed around a distributed database paradigm. It is also designed with a different operating environment in mind.

# Design Principles

Constellation is intended to be a robust platform intended for deployment and use in a wide variety of real-world scenarios and operating environments. Its design philosophy is to build for survivability in the most hostile and austere conditions, and to treat any friendlier conditions as an optimization.

The operating environment and threat model are described in the Constellation Operating Environment and Threat Model. This document should be considered as setting the "ground rules" that all system and component designs should assume.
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
* **Comm**: Comms are an optional kind of component that allow other components to easily talk through a far-link channel with a complex protocol.  Examples include: steganographic channels (which may involve posting to/scanning many sources, and may involve a complex scheduling system to avoid detection), epidemic multicast protocols, packet radio interfaces.  Comms allow the management of these protocols to take place in a separate application that acts similar to a proxy.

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