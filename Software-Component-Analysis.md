**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

This page documents the decomposition of the entire Constellation architecture into its software components, and documents each major component and its implementation status. Note that the structure of the component decomposition does not necessarily reflect the structure of the deployment architecture; many components are likely to be shared amongst deployable artifacts, and the dependency structure among software components may give rise to a module structure very different from that of the deployment architecture.

# Logical Layers

The following diagram shows a decomposition into logical layer at the level of the APIs defined by each package.  Note that this does not necessarily follow the package dependency relationships.  In particular, streams is logically "above" comms, though the package dependency relationship is deliberately opposite of that, so as to force streams to not incorporate low-level details from comms.

```mermaid
block-beta
columns 8

space:5 pex["Peer Executable"]:2 space
cex["Consensus Executable"]:3 space service["Service Component"] peer["Peer Component"]:2 client["Client Component"]
pbft["PBFT"] consensus["Consensus Component"]:2 space sc["Service Common"]:2 clc["Client Common"]:2
cc["Consensus Common"]:2 auth["Auth"]:6
streams["Streams"]:8
channels["Channels"]:8
common["Common"]:8
```

# Packages

This section is subdivided into sections for each software package, with the interdependencies clearly documented.  The following diagram shows the package dependencies. Note that _dependency relationships do not necessarily match logical-layer relationships_.

```mermaid
flowchart TD

common["Common"]
standalone["Standalone"]
auth["Auth"]
streams["Streams"]
socks5["SOCKS5"]
channels["Channels"]
consensus-common["Consensus Common"]
pbft["PBFT"]
consensus["Consensus"]
consensus-ex{{"Consensus Executable"}}

auth --> common
streams --> common
streams --> auth
socks5 --> common
socks5 --> streams
channels --> common
channels --> streams
channels --> socks5
channels --> auth
consensus-common --> auth
consensus-common --> common
pbft --> consensus-common
consensus --> channels
consensus --> streams
consensus --> consensus-common
consensus --> auth
consensus --> pbft
consensus --> common
consensus-ex --> standalone
consensus-ex --> consensus
```

## Common

The `common` package exists to provide common functional components which have no dependencies themselves, but which are dependencies for many other packages with no clear primary user.  This serves to avoid introducing artificial dependencies over simple components, and to avoid cyclic dependencies.

* **Repository**: [constellation-common](https://github.com/constellation-system/constellation-common)
* **Status**: Steady
* **Dependencies**: None

## Standalone

The `standalone` package provides standard utilities for implementing Constellation components as standalone executables.  Most of the functionality revolves around configuration, setting up logging, and launching the component.  The primary purpose of this package is to ensure that Constellation OS services have a uniform standard for configuration and other interfaces to the host OS.

* **Repository**: [constellation-standalone](https://github.com/constellation-system/constellation-standalone)
* **Status**: In development
* **Dependencies**: None

## Auth

The `auth` package provides the core functionality for determining whether specific actions are allowed by the security policy. This will likely be a central component of the peer and consensus components. Its goal is to provide a highly general framework for defining and enforcing policies. The current design paradigm is based around logical sequent calculus and proof monads.

* **Repository**: [constellation-auth](https://github.com/constellation-system/constellation-auth)
* **Status**: In design
* **Dependencies**: `common`
* **Design Document**: [Authentication/Authorization Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Authentication-Authorization-Design)

## Streams

The `streams` package provides an API inspired by the reactive streams concept for building applications that ultimately communicate via sockets. The streams API offers "push" and "pull" stream types, with push-streams supporting batching as a first-order design principle.  Streams present a steady communication abstraction at the level of "parties" or "groups", with the details of session establishment and maintenance, multiplexing, and selecting from multiple possible paths being hidden below the surface.

* **Repository**: [constellation-streams](https://github.com/constellation-system/constellation-streams)
* **Status**: Steady
* **Dependencies**: `common`, `auth`
* **Design Document**: [Streams API Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Streams-API-Design)

## Channels

The `channels` package provides the low-level sockets interface used for communications in all components.  Its primary abstraction is a "channel" which will attempt to manage a single socket and its associated sessions.  Two families are provided: "near channels" and "far channels".  Near channels represent TCP-style reliable streams.  Far channels represent UDP-style unreliable datagram protocols that nonetheless may have a notion of sessions.

* **Repository**: [constellation-channels](https://github.com/constellation-system/constellation-channels)
* **Status**: Steady
* **Dependencies**: `base`, `socks5`, `streams`, `auth`
* **Design Document**: [Channels API Design](https://github.com/constellation-system/constellation-system.github.io/wiki/Channels-API-Design)

## Consensus-Common

The `consensus-common` package provides a standard API for implementing new consensus protocols.  This is used by the consensus package to allow new protocols to easily be written and used in the larger system.

* **Repository**: [constellation-consensus-common](https://github.com/constellation-system/constellation-consensus-common)
* **Status**: Prototype
* **Dependencies**: `common`, `streams`

## PBFT

The PBFT package is an implementation of the Castro-Liskov PBFT protocol, within the framework of `consensus-common`.

* **Repository**: [constellation-pbft](https://github.com/constellation-system/constellation-pbft)
* **Status**: Steady
* **Dependencies**: `consensus-common`

## Consensus

The `consensus` package provides the consensus component as an embeddable component, as well as an optional standalone executable that can be used as a system service.

* **Repository**: [constellation-consensus](https://github.com/constellation-system/constellation-consensus)
* **Status**: Prototype
* **Dependencies**: `common`, `streams`, `auth`, `channels`, `consensus-common`, `standalone`
* **Design Document**: [Consensus Component](https://github.com/constellation-system/constellation-system.github.io/wiki/Consensus-Component)