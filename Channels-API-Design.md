**_Constellation is under active development and has not been subjected to rigorous security evaluation.  Any security properties described in this document represent design goals, and not strong security guarantees or claims._**

The channels API provides an abstraction for handling low-level communication details while hiding a decent amount of the difficulty of doing so.  Channels are meant to be configured to connect to a single "endpoint", though the details of how the channel is set up can be complex.  Aggregating multiple channels corresponding to a given counterparty is a task for the streams API.  There are two kinds of channels each of which has a separate section here:

* **Near Channels**: Reliable, connection-based channels intended for "local" communications only.
* **Far Channels**: Unreliable datagram-based channels intended for general communications.

