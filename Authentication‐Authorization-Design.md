**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

**_This page describes design goals, concepts, and considerations for a component that does not yet exist._**

**_The security model, authentication/authorization concepts, and logical policy language presented here are slated for development of a formal semantic model._**

An authentication/authorization API can be viewed as an execution environment for some sort of policy language (or definition) that serves as a mechanism for determining identity and accessibility.  Simplistic authentication/authorization frameworks end up defining uninteresting "languages", but in a more sophisticated regime, the policy language ends up approaching or being equivalent to general computation.  Constellation's architecture is based on the view that formal logic serves as a good structure for a policy language, particularly if a decidable logic is chosen.  Therefore, the authentication / authorization language is implemented using the same methods used to implement logical provers.

Additionally, Constellation's logical policy language structure supports a completely decentralized cryptographic access control scheme, allowing access controls to be implemented without recourse to a trusted arbiter.

# Preliminaries

The authentication / authorization API is ultimately concerned with identity/access management, and particularly with decentralized identity/access management without recourse to trusted arbiters (somewhat ironically, this means most so-called "zero-trust" concepts cannot apply, as they strongly incorporate trusted arbiters).  This section gives an overview of central concepts to the design.  Some of these come from existing identity/access management, while others are novel.

## Identity/Access Preliminaries

The language used in this design is adapted from the terminology used by the Kerberos protocol, together with the concept of capability-based access control:
* **Subject**: An agent (either a person or automated process) capable of independent action.  A core assumption is that a subject cannot be conclusively identified by the system.  Rather, subjects undergo authentication to gain access to principals and capabilities enabling them to perform certain actions.
* **Capability**: The representation of the ability to access some part of the system or perform some action.  In a decentralized access control setting, capabilities generally must be represented by cryptographic materials, often either a decryption key or a signature.  In some very specialized contexts, they may be represented by internal state of some third-party.
* **Principal**: Representation of an access domain within the system.  Principals in this context can be thought of as a special kind of capability, and represent a more fundamental primitive than typical access-control concepts such as roles, entities, accounts, or attributes.  In general, there can be a many-to-many relationship between principals and subjects- a subject may authenticate as multiple principals, and multiple subjects may authenticate as a given principal.
* **Authentication**: A method by which a subject gains the ability to act as one or more principals.  Authentication can also be thought of as an authorization process, where the capabilities that are granted allow access to certain resources such as bandwidth, encrypted data objects, and communication with counterparties.
* **Authorization**: A method by which a subject obtains specific capabilities to access one or more objects, or perform certain actions.
* **Policy**: A formal description of the conditions under which a capability may or may not be obtained.

This scheme somewhat blurs the distinction between authentication and authorization, treating them both as processes for granting different capabilities.  Additionally, principals can be seen as a special kind of capability.  In a completely decentralized access-control scheme, this distinction disappears entirely: the only mechanism for enforcing access controls in such an environment is cryptography, and therefore authentication/authorization decisions reduce to the question of whether or not a subject can obtain certain keys.

## Authentication Methods

Traditional notions of authentication split methods into distinctions such as "something you know/have/are".  These distinctions carry the implicit assumption of a trusted arbiter, and the "something you are" category is particularly problematic.  This makes them largely useless in a decentralized access control scheme, where authentication/authorization decisions must come down to the question of whether a subject can obtain a given cryptographic key.  Instead, we divide methods into two categories, based on the involvement or non-involvement of a third party:
* **Key-Origination Methods**: Key origination methods are those that reliably and securely derive cryptographic keys as part of their operation without the involvement of any additional party.  A direct consequence of this is that key-origination methods must be able to operate in a completely offline context.  Key origination methods have the limitation that they cannot produce a negative authentication result- there is no reliable way to translate knowledge of some key into denial of access, as a party can simply omit that key from the procedure.
    * Examples of key origination methods include Key-Derivation Functions (KDFs) on passwords, Password-Authenticated Key Agreement (PAKE) protocols against fixed public-keys, and portable hardware security modules (HSMs).
    * Biometrics _cannot_ function as key-origination methods, as they cannot be implemented securely without a third party.  (It is relatively straightforward to derive an impossibility result, showing that any key-derivation mechanism using biometrics either fails the cryptographic criteria of confusion/diffusion, or relies on an unphysical notion of biometric measurement)
* **Assent Methods**: Assent methods are those that require the involvement of a third party, who grants or denies access based on materials presented to them.  Grant of access takes the form of an assent value, which will generally consist of a cryptographic signature, secret-share, or other piece of cryptographic information.  Assent methods cannot operate in an offline context (as they require a third-party), but they can generate a negative authentication result.
    * In general, any key-origination method can be converted into an assent method by using a Challenge-Handshake Authentication Protocol (CHAP)-style mechanism.
    * Biometrics can _only_ function as an assent-based method.

# Policy Engine Design

The policy engine component is responsible for making assent-based authentication / authorization decisions with the possible support of supplementary protocols.  Decentralized access control makes use of similar policies to what is described here, but the methods are substantially different.  The policy engine is designed specifically for the cases where some party seeks the assent of another, who must make a go/no-go decision based on a policy.  The most common use of this in Constellation is for authentication as part of establishing a session.

The policy engine ultimately serves as a kind of execution engine for a policy language.  This language takes a form similar to a formal logic, but with parts of the language representing authentication protocols, access-control lists, and other access-control concepts.  As example, the policy language may specify under certain conditions that additional sub-protocols (such as a CHAP-type protocol) be executed.  In general, the policy language will take the form of logical inferences.  For example, rules might have the form

```
(session.ssl.cert.DN.CN = 'Widget' AND session.ssl.DN.O = 'Services') OR session.gssapi.principal.service = 'widget' => principal('service/widget')
 
FORALL $1: USER; session.ssl.cert.DN.CN = $1 OR (session.seclvl >= 196 AND protocol(CHAP) = $1) => principal('user/$1')
 
FORALL $1: USER, $2: GROUP; access('top-secret') AND group($2).kind == 'compartment' AND $1 IN group($2) => access('TS/$2')
 
FORALL $1: USER, $2: GROUP; LDAP('ldaps://ldap.example.com:636', '<search string>') => $1 IN group($2)
```

In the first rule (which identifies a single principal), we can authenticate as the "service/widget" principal based on the contents of an SSL session's counterparty certificate's distinguished name, or a GSSAPI session's service principal.  The second rule demonstrates a quantifier, and identifies any user based on either an SSL session's counterparty certificate, or by executing a CHAP protocol on a sufficiently secure session.  The third rule shows an access rule, which depends on a user having another kind of access, as well as some other facts.  The fourth rule shows the use of an LDAP lookup as a logical premise.

The second and fourth rules use a CHAP protocol and an LDAP lookup respectively as something akin to a logical inference.  This will be referred to as a "pseudo-inference".  In the case of the CHAP protocol, the policy engine will hand off the session to an instance of the CHAP protocol engine, which will attempt the protocol.  In the case of LDAP, the engine will use its own facilities to do the search.

## Policy Language Considerations

Formal logic is a deep field of study, and there are many possible logics, each with strengths and disadvantages.  In general, for an authentication / authorization policy language, there are several key design considerations:

* **Decidability**: The ability to answer a logical query about a policy and particularly changes to a policy is a very desirable feature of a policy language, as it allows possible changes to be audited.  Many logics, however, are undecidable, key among them being first-order logic.  It is desirable to limit the policy language to decidable logics.
* **Monomorphism Restriction**: The example above contains a "forall"-quantified rule, which is a useful feature.  However, in this rule, the quantifiers are confined to the prefix, and all quantified terms appear in the conclusion.  The fully general form would allow for rules that assert facts about entire sets, as a premise of some conclusion.  As an example, we could write a rule expressing "if all users are in the group 'imaginary', then authenticate as the principal 'bogus'".  In practice, this would require a huge effort to do authentication.
* **Monotonicity**: Similar to the monomorphism restriction, monotonicity is also likely a reasonable restriction in many places.  Monotone logic refers to a logic that has no equivalent of a "not" operator.  Some statements, such as bare facts, can be negated easily, while others, such as an inference cannot.  For example, consider the consequences of allowing an inference like "access('top-secret')", which may represent a complex policy with many possible inferences to be negated.  Additionally, the cryptographic access-control scheme discussed later on imposes monotonicity limits as a consequence of its implementation.

The logic corresponding to the Hindley-Milner type system (without continuations) satisfies all of these desiderata, and is successfully used in a number of programming languages (such as StandardML).  As such, it likely represents a "sweet-spot" for policy language design.

## Proof Monads

The policy engine is ultimately a kind of proof-checker.  In the case of a decidable policy language, the engine will also serve as an automated prover (this is one of the major driving forces behind the desire for a decidable logic).  The [proof monad](https://www.sciencedirect.com/science/article/pii/S1567832610000068) is a general software architecture for a proof-checker.  Its structure resembles an interactive theorem prover.  A proof monad consists of the following components:

* A set of _facts_ or _axioms_ that are directly provable.  In the context of the policy engine, these will represent data such as users, groups, and other account information.
* A set of _assumptions_, which are logical inferences that are either proven or assumed based on the current proof state.
* A set of _goals_, which represent logical inferences remaining to be proven.
* A set of _rules_ that can be applied to prove a particular goal.  In the context of the proof engine, this will represent the policy rules.

Execution in the proof monad is branching: applying a rule to the current goal produces multiple new branching executions, both of which must be successfully completed in order to complete the proof.  Applying a fact to discharge a goal immediately causes the current branch to succeed.  Rules may also introduce facts and assumptions into the new proof monad states for the branches they create.  Proof monad execution is started with a single goal, after which execution begins.

If inferences themselves are restricted to monotone logical operators and the logic is kept decidable (as suggested above), then an automated search procedure is relatively easy to implement.  The search procedure simply checks all available rules against the current goal, finding the only ones that can be applied, and then selects based on an order of preference.  This order can be supplied by a user, or it could be determined automatically.  For a decidable logic, it could be an arbitrary order (though in practice we would generally like to avoid things like CHAP protocols, database searches, and the like unless necessary).

# Decentralized Access Control

Decentralized access control must make use of cryptographic means to enforce access control decisions.  It depends strongly on the key-origination/assent taxonomy.  Access-control policies in this regime also depend on the logical policy languages described in the policy engine section, but they translate into encrypted data structures.  Generally speaking, possession of a capability in decentralized access control is equivalent to the ability to obtain a specific cryptographic key, or other material.  This imposes certain limitations on the security model, as well as additional security concerns.

## Design Considerations

Because decentralized access control cannot rely on trusted arbiters to mediate access and must instead rely on cryptography, several key constraints and design considerations emerge:

* **Eidetic Access**: The principle of eidetic access means that any party is assumed to have perfect memory of all data to which they ever have access.  Put another way, no party can be forced to "forget" anything.  This includes decrypted data, encrypted data objects, keys, and other cryptographic material.  This in turn forces additional design considerations.
* **Privileged Custody**: One consequence of the principle of eidetic access is that custody of encrypted data objects itself becomes a privilege that must be controlled through access control.  If a malicious party is allowed to accumulate a large store of encrypted data objects, they may be able to acquire keys and use them to gain access to sensitive information they would not otherwise be able to compromise.  Such an attack will be called a hoarding attack.
* **Access Versioning**: Access versioning is an important method for preventing hoarding attacks.  While no party can be forced to forget data, if protocols cause access keys to be versioned and honest parties to discard stale versions, it becomes much harder for an Adversary to conduct a hoarding attack.

### Capability Classes

A decentralized distributed system involves a slightly different set of basic capability classes, beyond the basic "read/write" model.  It also introduces critical differences between read and write access.

* Read Access: Read access in a decentralized distributed system can reduce to the question of "can a party decrypt this?"  In the completely offline case, this is the only means of enforcing access control.  However, with the eidetic access principle in play, it is also desirable to be able to verify that a party can decrypt an object prior to actually providing it to them, in order to prevent hoarding attacks.  This is done by way of decryption challenges.
* Write Access: Write access in a decentralized distributed system inherently involves another party, as purely local modification of data has no meaning in such a system.  The only meaningful notion of a "write" involve eliciting some modification of data by at least one other party.  Thus, write access inherently involves assent-based authorization.
* Custody: A consequence of the eidetic access assumption is that maintaining custody of a data object- even one that is encrypted -is an action that needs to be mediated by capabilities.  This cannot be perfectly enforced, as under the eidetic access assumption, there is no way to force a party to forget any piece of data.  However, the initial access to encrypted data objects can be controlled.  Furthermore, with careful design of cryptographic protocols, custody of an object need not imply the ability to decrypt it, and neither does ability to issue decryption challenges imply possession of the encrypted objects.

## Access-Control Primitives

Access control primitives in the decentralized access-control model utilize cryptography to mediate access to both data objects as well as additional keys.  These keys can either represent access capabilities themselves, or can serve as intermediate keys in a larger access-control structure.  The following subsections describe the basic cryptographic primitives in the decentralized access control scheme.

### Fine-Grain Encrypted Data Structures

Read access requiring a single capability can be implemented using standard AEAD (Authenticated Encryption with Additional Data), where the decryption/authentication key serves as the capability.  Going beyond this, it is possible to implement complex policies using layered encryption, encryption of intermediate keys, and secret-sharing:

* A layered encryption scheme, where $k$ rounds of encryption with distinct keys provides a simple way to implement the equivalent of an "and" policy, where all of the $k$ capabilities are needed for read access.
    * Generally speaking, the innermost layer must be AEAD, but the rest of the layers do not need to be.
* There is no method for effectively implementing a "not" expression; thus, logical read access policies for objects protected by this mechanism cannot include "not" expressions (this is also an example of why key-origination methods cannot produce negative results)
* A structure consisting $k$ copies of a data object (or intermediate key) each encrypted with a different key provides a simple way to implement the equivalent of an "or" policy, where any of the $k$ capabilities are needed for read access.
* Complex logical statements can be implemented using the above techniques to encrypt intermediate keys, which are then used to decrypt subsequent encrypted objects, until the goal is reached.
* Secret-sharing schemes provide an alternate way to implement the above policies.
* There is no method for effectively implementing a "not" expression; thus, logical read access policies for objects protected by this mechanism cannot include "not" expressions (this is also an example of why key-origination methods cannot produce negative results)

Version management can be implemented using the above mechanisms to require an additional version capability (key) which can be rotated.  Honest parties should not retain version keys and should not distribute them.  Thus, when the version is rotated, any existing encrypted data structures for which an Adversary does not already possess all the keys to access will become inaccessible.

### Seals

Seals are a collection of one or more public-key signatures for some data object.  This can be attached, or not.  Seals provide both an attestation, and a means to implement write access in a decentralized distributed system.  A write-access policy can specify a complex logical expression that will be used to ascertain whether a set of signatures is sufficient for access.  However, it is not effective to include "not" statements in this policy, as an Adversary can simply leave out any signatures that would result in access being denied.  Thus, as with read access, write access policies for seals should never include "not"-statements.

### Challenges

In a decentralized access control system, it is necessary to prevent an Adversary from obtaining a large collection of encrypted data objects they cannot currently access, in the hopes of later gaining keys and accessing the objects (a hoarding attack).  Furthermore, in the versioning system described above, it is necessary to ensure that a given agent can actually decrypt an object before granting them the versioning key.  The method for achieving this is to issue challenges that can only be effectively answered by parties capable of decrypting an object.

Challenges are implemented using fixed a fixed key-agreement protocol- that is, a key agreement that can only ever be completed by a single party.  This is done by generating an ephemeral public-private keypair, using the private key together with the desired accessor's public key to generate a shared secret, discarding the ephemeral private key, then affixing the public key to the encrypted data object.  Beyond this, the public key can also be used to generate a separate challenge object, which can then be used to issue challenges.

**_The following protocols are meant as a proof-of-concept ONLY.  They have NOT been vetted by qualified cryptographers and should NOT be used for any implementation!!_**

Two concrete protocols are provided here for doing this, both of which assume the use of an elliptic curve system.  In both versions, there are three roles:
* **Accessor**: Party to which access is granted for an encrypted data object, who has a public-private key pair (Ppub, Ppriv) that will be used to access it.
* **Originator**: Creator of the encrypted data object protecting some plaintext T, who knows the public key Ppub to which they want to grant access.
* **Challenger**: Party responsible for mediating access to the encrypted data object, who may or may not actually possess said object themselves.  They also may or may not learn the identity of the accessor.

#### Non-Covert Elliptic Curve Challenge

**_The following protocol is meant as a proof-of-concept ONLY.  It has NOT been vetted by qualified cryptographers and should NOT be used for any implementation!!_**

The following challenge protocol uses an elliptic curve system, and does not conceal the identity of the accessor from the challenger:

1. Origination:
    1. Originator learns $P_{pub}$
    1. Originator generates a new public-private keypair $(Q_{priv} = m, Q_{pub} = mG)$
    1. Encrypts plaintext $T$ as $AEAD(ECDH(Q_{priv}, P_{pub}), T)$
    1. Publishes encrypted data object $Q, AEAD(ECDH(m, P_{pub}), T)$
    1. Publishes challenge object $P_{pub}$
1. Challenge:
    1. Obtains challenge object $P_{pub}$
    1. For each challenge, challenger generates new public-private keypair $(S_{priv} = s, S_{pub} = sG)$, and random value $r$
    1. Send challenge $S_pub, AEAD(ECDH(S_{priv}, P_{pub}), r)$
    1. Accessor must respond with $r$ to answer challenge
1. Accessor:
    1. Accessor knows $(P_{priv} = n, P_{pub} = nG)$ prior to start of protocol
    1. Receives $S_{pub}, AEAD(ECDH(S_{priv}, P_{pub}), r)$
    1. Obtains $ECDH(S_{priv}, P_{pub}) = ECDH(P_{priv}, S_{pub})$, decrypts $AEAD(ECDH(S_{priv}, P_{pub}), r)$
    1. Sends $r$ to answer challenge

**_This protocol is meant as a proof-of-concept ONLY.  It has NOT been vetted by qualified cryptographers and should NOT be used for any implementation!!_**

#### Covert Elliptic Curve Challenge

**_The following protocol is meant as a proof-of-concept ONLY.  It has NOT been vetted by qualified cryptographers and should NOT be used for any implementation!!_**

The following modified protocol prevents the challenger from learning the exact public-private keypair used to answer the challenge:

1. Origination:
    1. Originator learns $P_{pub}$
    1. Originator generates new public-private keypairs $(Q_{priv} = m, Q_{pub} = mG), (A_{priv} = a, A_{pub} = aG)$
    1. Encrypts plaintext $T$ as $AEAD(ECDH(Q_{priv}, P_{pub}), T)$
    1. Publishes encrypted data object $Q, AEAD(ECDH(Q_{priv}, P_{pub}), T)$
    1. Publishes challenge object $(aP_{pub}, A_{pub})$
1. Challenge:
    1. Obtains challenge object $(aP_{pub}, A_{pub})$
    1. For each challenge, challenger generates new public-private keypair $(S_{priv} = s, S_{pub} = sG)$, and random value $r$
    1. Computes $sA_{pub}$
    1. Send challenge $sA_{pub}, AEAD(ECDH(S_{priv}, aP_{pub}), r)$
    1. Accessor must respond with $r$ to answer challenge
1. Accessor:
    1. Accessor knows $(P_{priv} = n, P_{pub} = nG)$ prior to start of protocol
    1. Receives $sA_{pub}, AEAD(ECDH(S_{priv}, aP_{pub}), r)$
    1. Computes $ECDH(S_{priv} = s, aP_{pub}) = saP_{pub} = sanG = nsaG = nsA_{pub} = ECDH(P_{priv}, sA_{pub})$
    1. Decrypts $AEAD(ECDH(S_{priv}, P_{pub}), r)$
    1. Sends $r$ to answer challenge

**_This protocol is meant as a proof-of-concept ONLY.  It has NOT been vetted by qualified cryptographers and should NOT be used for any implementation!!_**
