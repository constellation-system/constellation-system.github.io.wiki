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