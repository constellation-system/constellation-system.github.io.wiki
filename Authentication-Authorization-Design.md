**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

An authentication/authorization API can be viewed as an execution environment for some sort of policy language (or definition) that serves as a mechanism for determining identity and accessibility.  Simplistic authentication/authorization frameworks end up defining uninteresting "languages", but in a more sophisticated regime, the policy language ends up approaching or being equivalent to general computation.  Constellation's architecture is based on the view that formal logic serves as a good structure for a policy language, particularly if a decidable logic is chosen.  Therefore, the authentication / authorization language is implemented using the same methods used to implement logical provers.

Additionally, Constellation's logical policy language structure supports a completely decentralized cryptographic access control scheme, allowing access controls to be implemented without recourse to a trusted arbiter.

