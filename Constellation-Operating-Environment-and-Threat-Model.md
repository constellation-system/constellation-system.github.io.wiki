**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

In this model, "threat classes" describe the _methods_ or _actions_ by which the system is disrupted or compromised, separately from the character of how they are utilized. Separately from the threat classes, "Adversary profiles" describe how these threats are employed by an Adversary to achieve compromise. This division allows the threat model to analyze an environment where pervasive or random threats, as well as more strategic, targeted, intentional threats are present.

# Threat Classes

Threat classes describe the ways in which the system can be disrupted, compromised, or destroyed. These threat classes are then employed by the different Adversary profiles in different ways.

* **Disrupted/Denied Communications**: Generally speaking, “noise” or “erasure” channels, and all potential impacts thereof on conventional link-, network-, or transport-layer communications (dropped packets from corruption, duplication from rebroadcasts, reordering from dropped packets, delays from dropped packets, etc). This can arise from adverse environmental factors, such as atmospheric disruption, radiation or background noise in a space environment, noise and/or line-of-sight requirements for 5G-type communications, or from more active intervention, such as electronic warfare (EW).
* **Intermittent Connectivity**: Connectivity between any two nodes can be disrupted or degraded so that connectivity and/or quality-of-service (QoS) can rapidly fluctuate over a period of time. Any connection-type protocol will be assumed to lose connections frequently.
* **Mobile Nodes/Fluid Topology**: Nodes and actors are assumed to be mobile, and cannot be organized into a fixed network topology that will endure for any length of time. Movement of nodes and actors away from any topology are assumed to be abrupt, and not reported in advance in the default case.
* **Variable/High Latency**: Effective latency of any physical-layer channel is assumed to be varying in time, with potentially wide statistical variance. Any link- or network-layer channel is assumed to be similarly affected as a result of necessities arising from the physical layer. Generally speaking, latency is assumed to be relatively high, due to bad environmental factors. In the extreme limit, latencies are assumed to reflect interplanetary communications in space (order of minutes).
* **Variable/Austere Bandwidth**: Effective bandwidth of any physical-layer channel is assumed to be varying in time, with potentially wide statistical variance. Any link- or network-layer channel is assumed to be similarly affected as a result of necessities arising from the physical layer. Generally speaking, low is assumed to be relatively austere, due to bad environmental factors. In the extreme cases, bandwidth is assumed to be on the order of LF/VLF communications.
* **Physical Hazards**: Nodes/actors face the threat of physical damage or destruction by environmental threats (fires, weather events, space hazards, etc.) or adversary action (direct attack, kinetic threats, etc). This is assumed to be pervasive in the environment to at least some degree, with some areas facing more severe threats than others. It is assumed that the overall threat level cannot be conclusively established for any area.
* **Collection**: Adversaries can be assumed to be recording all traffic in its wire format. They will actively use any knowledge of cryptographic keys they manage to acquire at any point to undermine all cryptographic protocols to the fullest degree possible, but are _not_ assumed to be able to break encryption without knowledge of the key.
* **Pervasive Cyber/Insider Threats**: Up to some percentage of the nodes in the network can be under the control of the Adversary, either through insider threats or direct compromise. _No node or set of nodes can be deemed "safe" from compromise in this way_.

# Adversary Profiles

These profiles describe different characteristics of how the threat classes are encountered or employed by an Adversary.

## Pervasive Adversary

The pervasive Adversary represents threats arising in a random, ad-hoc, uncoordinated manner.  This can include general environmental hazards, residual effects of hostilities, and sporadic, unplanned encounters with a more intensional Adversary.  The pervasive Adversary is assumed not to act in any sort of planned, coordinated, or strategic fashion, and indeed may not be a conscious entity at all.  The pervasive Adversary is assumed to be everywhere, but is only capable of random, uncoordinated actions.

## Intentional Adversary

The intentional Adversary represents a conscious, coordinated, hostile agent or force capable of strategic planning, intelligence gathering and analysis, and complex coordinated attacks on the system.  This can represent a committed criminal organization, a hostile combatant force, or a pervasive surveillance and censorship network such as those that exist in an authoritarian society.  The intentional Adversary is assumed to be capable of complex actions and coordination, but is not assumed to be able to be everywhere at once like the pervasive Adversary.

This Adversary is assumed to possess the following general capabilities:

1. **Non-Cryptographic Spoofing**: Adversaries can be assumed to be able to perfectly mimic the physical characteristics of any signal (defeat any authentication/protection mechanism based _solely_ on waveforms, spectrums, etc).  Thus, they can transmit messages that will be received and processed by any physical receiver.  They are assumed to be able to do this, even if they are not able to conclusively detect the presence of traffic (such as with a steganographic channel).  Adversaries are _not_ assumed to be able to break cryptographic authentication mechanisms (MACs, public-key signatures, AEAD) without knowledge of the corresponding keys.
1. **Targeted Threats**: The Adversary will proactively work to identify any node/actor that is important or critical to the functioning or performance of the network, and will then actively target those nodes with various forms of attack with the intent of compromising the network as a whole.  This can include even nodes/actors who only temporarily meet this description (choke-points in network flow, temporary leaders in consensus protocols, etc).

# Platform Constraints

Additionally, the operating environment imposes several constraints on platforms that must be considered:

1. **Limited Power**: Available power is assumed to be limited, due to a variety of factors (poor weather conditions affecting solar collectors, damaged/destroyed infrastructure, limited availability of batteries, etc.)
1. **Size/Weight Constraints**: Size/weight of equipment may be constrained due to transportation constraints, vehicle constraints, operating in space, or other factors.
1. **Computational Power/Storage Constraints**: Available computational power is assumed to be bounded, and typically austere to the point where programs will need to consider configurable static limits in their design.  Program memory and durable storage use cannot generally be allowed to grow without bounds, and generally cannot be expanded on demand.
1. **Discontinuous Operation**: It may be necessary cease operations (power-off), or even wipe all local state, save a minimal amount periodically due to a variety of factors, such as running out of power, need to evade detection, and others.